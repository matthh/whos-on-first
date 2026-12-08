# Who's On First — Architecture

**Last reviewed: 2026-12-08**

## Purpose

Who's On First is a single-user-per-coach web app that generates defensive position assignments for youth baseball / softball games. A coach manages a roster of up to 20 players, marks absent players before each game, and clicks Generate to produce a per-inning lineup that satisfies a configurable constraint set (positional restrictions, fairness rules, outfield rotations, etc.). The sheet is exportable as a PDF. An optional Spotify integration auto-builds a walk-on-music playlist in batting order.

---

## The validator reports only enabled rules

`validateGameSheet()` used to hard-code every check, so a sheet generated
under a deliberately loosened config came back covered in violations of rules
the coach had switched off. Each check is now gated on its
`config.positioning` flag, and the restriction check additionally skips
innings outside `restrictionInnings` and skips pinned players.

A violation list must describe the config the sheet was built under. Anything
else trains the coach to ignore it.

## The walk-up sheet is always one page

`lib/walk-up-pdf.ts` does not predict the fit, it measures it: the table is
rendered into a scratch `jsPDF` and `getNumberOfPages()` decides. Candidates
run generous to tight (13mm rows at 11pt down to 3mm at 6pt, padding
shrinking with them) and the first that fits on one page wins, so an ordinary
roster still prints full size and only a large one is squeezed.

The previous arithmetic divided available height by row count but clamped at
a 6mm floor, so a big roster silently overflowed onto a second page. Row
height is also not the only input to a row's real height -- font size and
padding matter too -- which is why predicting it was the wrong approach.

Absent players are filtered out before any of this, so the height they would
have taken goes to the players actually batting.

Verified at 8, 13, 16, 20, 24 and 30 players: one page each.

## Team logos in PDFs must be raster

`jsPDF.addImage()` supports raster formats only. It has no SVG support, and
its format argument is a declaration, not a conversion -- passing a
`data:image/svg+xml` URL with `"PNG"` throws.

`toRasterDataUrl()` in `lib/pdf.ts` rasterises SVG through a canvas at 256px
and passes raster formats through tagged with the format actually present.
Both the game sheet and the walk-up sheet use it.

This failed silently for months: the call sat inside `catch { // skip }`, so a
team with an SVG logo printed the generic pennant with no error anywhere. The
catch now logs.

## Pinned assignments

`pins[inning][playerId] = position` (inning 0-indexed) fixes a player to a
position regardless of what the solver would choose. Restrictions say *who is
allowed* somewhere; they cannot say "Sam R pitches the first inning". Pinning
is that.

Three things make a pin stick:

- `honourPins()` repairs the bench after `buildBench()`. The bench comes from a
  rank-keyed template that knows nothing about pins, so a pinned player can land
  on it. The repair sits someone else who is on the field that inning, is not
  pinned, and whose benching does not create consecutive bench innings.
- Pinned players sort first in `solveInning()`, so they take their position
  before anyone else competes for it.
- A pin is exempt from the `topN` caps -- the coach naming a player has already
  made that judgement.

`pinsByRank[inning][rank] = position` is the same mechanism keyed by roster
slot rather than player id, and is the one to prefer. "My top four start in the
infield" is a statement about the slot, not the child: reorder the roster and
the opening follows, where id-keyed pins would silently go stale. Ranks are
*effective* ranks, so if the number-one player is absent the next one up
inherits the spot. It resolves to `pins` inside `generateGameSheet()`, once
absences are known.

There is no UI for either yet; they are set directly on `constraint_config`.

## Position restrictions widen as the game goes on

`restrictionRamp[inning]` is the topN cap in force that inning, `null`
meaning open. It takes precedence over `restrictionInnings` and is
authoritative -- it can clamp tighter than a position's own `topN` as well as
open wider.

One flat cap cannot say what a coach wants. Tight, and the bottom of the
roster never touches the infield. Loose, and the opening inning is a lottery.
A ramp says both: strongest infield to start, then feed the rest in as the
game settles.

Measured against a 13-present roster, `[5, 8, 11, 13, null, null]` puts every
player in the infield at least once while the top five still take ~57% of
infield innings, against a flat-fair share of 38%.

The `null` tail matters more than it looks. A cap of 13 on a 13-player roster
is not the same as no cap: every player then "qualifies" for a restriction, so
`topPlayerPriority` engages for all of them and keeps handing the top of the
roster first pick. `null` disengages priority entirely, which is what actually
lets the bench mix in.

## Position restrictions: the flat window (legacy)

`restrictions` caps a position to the top `topN` players. `restrictionInnings`
on `ConstraintConfig` says how many opening innings that cap is actually
enforced for; the default for new configs is **2**.

This exists because a cap that runs the whole game cannot say what coaches
actually want. Left on for six innings it locks the same handful of kids into
P/1B/SS/2B/3B all game. Switched off it gives no preference at all -- and
crucially it also disables `topPlayerPriority`, which only engages for players
qualifying for an *enabled* restriction. A team with every restriction
unchecked therefore gets no infield preference whatsoever, which reads as a
bug ("my best players aren't getting the infield") but is the configuration
doing exactly what it says.

Inside the window the caps and top-player priority both apply. Past it
`canPlay()` returns true for everyone and the ordinary variety rules --
`no-consecutive-position`, `max-2-per-position` -- do the mixing.

`restrictionInnings: undefined` means every inning, which is how configs saved
before this setting behaved. Do not coerce it to a default on load: that would
silently re-schedule an existing team.

## Roster size

There is no fixed player cap. `maxRosterFor(innings, fieldSize)` in
`lib/scheduler.ts` is the single source of truth, and both the solver and every
UI control derive their limit from it.

The bound is arithmetic, not preference. "No consecutive bench innings" is a
required rule, so across N innings a player can sit at most `ceil(N/2)` times.
Bench capacity is `n * ceil(N/2)`; demand is `N * (n - fieldSize)`. Solving for
`n` gives the ceiling — **20 players** for the default 6 innings x 10 positions,
rising to 23 at 7 innings or 24 with 12 field positions.

Previously the solver threw at `fieldSize + 3` (13) and the roster editor,
onboarding and the restriction `topN` inputs each hard-coded 13 separately. That
was the coverage of the hand-tuned `BENCH_6INN` tables (10-13) masquerading as a
rule: `chooseBench()` already fell through to `generateDynamicBench()`, which
scales to any count. Rosters of 14-20 were rejected outright despite being
perfectly schedulable.

Past the ceiling the schedule is impossible rather than merely hard, so the
solver says so plainly instead of exhausting its search and reporting a generic
"cannot satisfy all constraints".

## Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15.5.29 App Router (TypeScript) |
| UI | React 19, Tailwind v4, @dnd-kit (drag-and-drop) |
| Database | Neon Postgres (serverless driver) via Drizzle ORM |
| Auth | Custom HMAC session token + Google OAuth |
| AI | Anthropic Claude (Haiku 4.5) for practice station generation |
| PDF | jsPDF + jspdf-autotable, QRCode |
| Email | Resend |
| Deploy | Vercel |

---

## Data ownership

All data lives in Neon Postgres. There is no external blob store.

| Table | Owns |
|---|---|
| `users` | Coach accounts: Google auth identity, Spotify per-coach OAuth tokens (legacy path), role, status |
| `teams` | One user → many teams. Stores constraint config JSON, logo data URL, cached Spotify playlist id, walk-on playlist URL |
| `rosters` | `players` JSON array keyed by `(userId, teamId)` — player names, ranks, absent flags, walk-on songs, avoid-positions |
| `game_history` | Snapshot of players + ranks per game date, keyed by `(userId, teamId)` |
| `app_settings` | App-owner Spotify service account tokens (key-value store, single row per setting) |
| `constraint_overrides` | Per-team per-constraint boolean overrides (currently unused in routing — config is stored in `teams.constraintConfig`) |

**Note:** `users.teamName`, `users.logoDataUrl`, `users.constraintConfig` are legacy columns — all new writes go to `teams`. Old rows read gracefully.

---

## Authentication & Sessions

1. `/api/auth/google-login` → redirects to Google OAuth with HMAC-signed state + nonce cookie.
2. `/api/auth/google-login-callback` → verifies state (HMAC + nonce + expiry), fetches Google profile, finds-or-creates user, sets HMAC session cookie (`wof-session`).
3. Middleware (`src/middleware.ts`) validates the session cookie on every request (except `PUBLIC_PATHS`). On success it sets `x-user-id` request header; all API routes read auth identity from this header via `getUserId()` / `getUser()` in `lib/auth.ts`.
4. Clients can never inject `x-user-id` — middleware strips it before forwarding.
5. New users are created with `status: "pending"`. An admin must approve them before the app is usable (pending users see a gate screen).
6. Session expiry: 30 days. No server-side revocation store — logout just clears the cookie.

**Admin action links** (`/api/admin/users/action?token=…`) are HMAC-signed and publicly accessible so admins can approve/reject from email without being logged in. Tokens expire after 7 days.

---

## Data flow — game sheet generation

All scheduling logic runs **client-side** in the browser:

```
page.tsx (handleGenerate)
  → generateGameSheet(players, config)         [lib/scheduler.ts]
      → buildBench(...)                         picks bench assignments
      → computeOFBlocked(...)                   marks OF-ineligible innings
      → solveAll(inn)                           recursive backtracker per inning
          → solveInning(...)                    generator yielding assignments
  → applyAvoidPositionsPostPass(sheet, ...)    soft prefer-position swaps
  → validateGameSheet(sheet, ...)              returns violation strings
  → POST /api/history                          persists snapshot to DB
  → POST /api/spotify/sync-playlist            fire-and-forget playlist sync
```

The solver uses hardcoded bench schedules for the standard 6-inning / 10-field-size case and a dynamic generator for non-standard configurations. A 10-second wall-clock budget prevents browser hangs on infeasible constraints.

**Playoff mode** (`config.playoffMode`) selects alternate bench schedules (`BENCH_6INN_PLAYOFF`) for 11- and 12-player rosters that: (1) keep all top-6 ranked players off the bench in the final inning, and (2) stagger top-6 sits so no two adjacent ranks sit together. 13-player teams already satisfy both rules with the default schedule.

---

## Key modules

| File | Role |
|---|---|
| `src/lib/scheduler.ts` | Core solver: bench scheduling, backtracking position assignment, constraint enforcement, validation, avoid-position post-pass |
| `src/lib/constraints.ts` | Constraint/config types, defaults, localStorage persistence (config), `migrateRestrictions()` |
| `src/lib/types.ts` | Shared types: `Player`, `WalkOnSong`, `GameSheet`, position constants |
| `src/lib/schema.ts` | Drizzle schema — all tables |
| `src/lib/db.ts` | Drizzle client, reads `POSTGRES_DATABASE_URL` |
| `src/lib/auth.ts` | `getUserId`, `getUser`, `getActiveTeam`, `signOAuthState`, `verifyOAuthState` |
| `src/lib/session.ts` | `createSessionToken`, `validateSessionToken` — HMAC session tokens |
| `src/lib/spotify.ts` | Spotify OAuth helpers, token refresh, playlist/track helpers, service account management. Detects Spotify's 6-month `invalid_grant` expiry, auto-clears stored tokens, and surfaces a re-link prompt. |
| `src/lib/email.ts` | Resend-based transactional emails (signup, approval, invite). Admin email hardcoded to `matthh@gmail.com` |
| `src/lib/pdf.ts` | Game-sheet PDF (`generatePDF`) |
| `src/lib/walk-up-pdf.ts` | Walk-on music printout PDF (`generateWalkUpPDF`) |
| `src/lib/practice-pdf.ts` | Practice plan PDF (`generatePracticePDF`) |
| `src/lib/colors.ts` | Logo color extraction (canvas pixel sampling) for PDF theming |
| `src/lib/storage.ts` | Legacy localStorage roster helpers — still imported for `addHistoryEntry` / `clearAbsences` logic |
| `src/middleware.ts` | Edge middleware: session validation, `x-user-id` injection/stripping |
| `src/app/page.tsx` | Main app shell — loads roster/config from API, orchestrates all UI state |
| `src/app/settings/page.tsx` | Team management, constraint config, Spotify connect |
| `src/app/admin/page.tsx` | User management, Spotify service account linking |

---

## API endpoint reference

### Auth

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/auth/google-login` | Public | Initiate Google OAuth |
| GET | `/api/auth/google-login-callback` | Public | Google OAuth callback |
| POST | `/api/auth/logout` | Public | Clear session cookie |
| GET | `/api/auth/status` | Session | Current user + teams summary |
| GET | `/api/auth/spotify-connect` | Session | Initiate per-coach Spotify OAuth (legacy — see note) |
| GET | `/api/auth/spotify-callback` | Public* | Per-coach Spotify OAuth callback (legacy) |
| GET | `/api/auth/spotify-service-connect` | Admin | Initiate service-account Spotify OAuth |
| GET | `/api/auth/spotify-service-callback` | Session (admin check inside) | Service Spotify callback |
| GET | `/api/auth/spotify-status` | Session | Check Spotify config + service link status |
| POST | `/api/auth/spotify-disconnect` | Session | Clear per-coach Spotify tokens |

*`/api/auth/spotify-callback` is in `PUBLIC_PATHS` even though the callback verifies a signed state that embeds the userId — it must be public because the browser redirect from Spotify won't carry the session cookie.

### Data

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/roster` | Session (approved) | Load players + team config for active team |
| PUT | `/api/roster` | Session (approved) | Save players + config; lazily creates first team on onboarding |
| GET | `/api/teams` | Session (approved) | List teams + activeTeamId |
| POST | `/api/teams` | Session (approved) | Create team |
| POST | `/api/teams/[id]` | Session (approved, owns team) | Switch active team |
| PATCH | `/api/teams/[id]` | Session (approved, owns team) | Rename team / update playlist URL |
| DELETE | `/api/teams/[id]` | Session (approved, owns team) | Delete team (not last) |
| GET | `/api/history` | Session (approved) | Game history for active team |
| POST | `/api/history` | Session (approved) | Save history entry |
| DELETE | `/api/history?id=N` | Session (approved) | Delete history entry |

### Spotify

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/spotify/search?q=…` | Session | Search Spotify tracks via service account |
| POST | `/api/spotify/sync-playlist` | Session | Create/update team walk-on playlist |

### AI

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/practice/generate-station` | Session | Generate practice station via Claude Haiku |

### Admin

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/admin/users` | Admin session | List all users |
| POST | `/api/admin/users` | Admin session | Create / invite user |
| PATCH | `/api/admin/users` | Admin session | Update user (role, status, name, email) |
| DELETE | `/api/admin/users?id=N` | Admin session | Delete user |
| GET | `/api/admin/users/action?token=…` | Public (signed token) | Approve/reject user from email link |

---

## Deprecated paths

- `lib/storage.ts` — `loadRoster` / `saveRoster` (localStorage) are no longer called from production code. `addHistoryEntry` and `clearAbsences` are still used as pure logic helpers in `page.tsx` but do not touch localStorage. Can be refactored to remove the localStorage code paths.
- `lib/constraints.ts` — `loadConstraints()` / `saveConstraints()` are marked `@deprecated` — replaced by `loadConfig()` / `saveConfig()`. These still touch localStorage and are not called from production code.
- `users.teamName`, `users.logoDataUrl`, `users.constraintConfig` — legacy schema columns, kept for row-read compatibility. New writes go to `teams`.
- Per-coach Spotify OAuth (`/api/auth/spotify-connect`, `/api/auth/spotify-callback`) — superseded by the service-account flow. The `users` table still has `spotifyAccessToken` / `spotifyRefreshToken` columns from this era. These columns are written to by the callback but the sync route no longer reads them (uses service account instead).
- `constraint_overrides` table — present in schema, migrated, but not read by any route or UI component.

---

## Tech debt

1. ~~**`logoDataUrl` has no size limit**~~ — **Fixed 2026-10-13**: roster `PUT` now returns HTTP 413 if `logoDataUrl.length > 3_000_000` (≈ 2.25 MB raw), matching the Onboarding UI's 2 MB client-side cap.
2. **`constraint_overrides` table** exists in schema and migrations but is completely unused. Dead code at the DB layer.
3. **`storage.ts` is stale** — `loadRoster` / `saveRoster` check `typeof window` for SSR safety but the module is still imported in lib context. Recommend pruning or converting to pure utility functions.
4. **No rate limiting** on `/api/spotify/sync-playlist` or `/api/practice/generate-station` — both make expensive third-party calls (Spotify API, Anthropic) without any throttling.
5. **No Content-Security-Policy header** — `next.config.ts` sets `X-Frame-Options`, `X-Content-Type-Options`, and `Referrer-Policy`, but no CSP.
6. **No test suite** — the scheduler (`lib/scheduler.ts`) and constraint logic (`lib/constraints.ts`) are pure functions with complex behaviour but have no unit tests.
7. **AI model ID is CRITICAL** — `claude-haiku-4-5-20251001` is hardcoded in `src/app/api/practice/generate-station/route.ts`. There is no `check:models` script in this project; if the model is retired, the endpoint will return 502 errors silently. **This model is now 18 months old (released 2025-10-01) — escalated to Critical in AUDIT-2026-11-03; persists through AUDIT-2026-12-01 (16 weeks open).** Update to `claude-haiku-5-5` (current Haiku) after verifying the API call and JSON-output behaviour are unchanged. `tsc --noEmit` confirmed no type errors; full `npm run build` requires POSTGRES_DATABASE_URL.
8. ~~**`/api/admin/users` GET is unbounded**~~ — **Fixed 2026-09-01**: `.limit(500)` added.
9. ~~**`teams/[id]/route.ts` DELETE fetches all team rows for count check**~~ — **Fixed 2026-09-01**: replaced `.length` check with `COUNT(*)::int`.
10. ~~**`/api/auth/spotify-status` exposes `serviceUserId`**~~ — **Fixed 2026-09-01**: removed from response.
11. **Remaining CVEs** — `cross-spawn` 7.0.6 (CRITICAL, GHSA-ghv9-86vm-4v8m: command injection on Windows via build tools; `npm audit fix` available, dev-only exposure, new as of AUDIT-2026-12-01). `esbuild` (via `drizzle-kit`) has moderate-severity advisories (dev-only tool, no production exposure). `braces`/`micromatch`/`fast-glob` (HIGH, DoS via stack exhaustion) are transitive via `eslint-config-next`; build tooling only. Next.js 15.5.28 bundles `postcss 8.4.31` internally (`node_modules/next/node_modules/postcss`), which remains below the patched threshold for GHSA-qx2v-qp2m-jg93 (XSS) and GHSA-6g55-p6wh-862q / GHSA-fxqj-rqcc-2cmp / GHSA-r28c-9q8g-f849 (path traversal) — these affect CSS build processing only, not the runtime. The October 2026 Next.js RCE advisories (use-cache typed-array handling, SVG image processing, Server Actions DoS) were patched by the post-audit-2026-10-20 upgrade to 15.5.28 (commit 784e6a1).
12. **`getValidAccessToken` is dead code** — `lib/spotify.ts` exports `getValidAccessToken(userId)`, the legacy per-coach OAuth token-refresh helper, but it is never imported by any route. All Spotify calls use `getValidServiceAccessToken()`. The per-coach callback still writes tokens to `users` but nothing reads them for outbound API calls. Can be safely removed alongside the legacy callback/connect routes if per-coach OAuth is being fully retired.
13. ~~**Google OAuth name not HTML-sanitized**~~ — **Fixed 2026-10-13**: `google-login-callback/route.ts` now strips HTML tags and caps at 100 chars on both the insert (new user) and link (existing account) paths, matching every other name-write path.

*Items resolved post-2026-10-20 (commit 784e6a1, 2026-10-21): Next.js upgraded to 15.5.28 and sharp to 0.35.5, patching October 2026 RCE advisories (use-cache typed-array handling, SVG image processing, Server Actions DoS).*

*Items resolved in 2026-10-20 audit: No code changes — docs-only update. Model ID age escalated in TD-7.*

*Items resolved in 2026-10-13 audit: TD-1 (`logoDataUrl` size limit — HTTP 413 guard added to roster PUT), TD-13 (Google OAuth name sanitization — HTML strip + 100-char cap applied on insert/link), AUDIT-2026-10-06 L-5 (spotify/search query length cap — `.slice(0, 200)` applied). `sharp` HIGH CVE-2026-96889 (use-after-free in librsvg, production transitive dep via `next`) patched to 0.35.5 via `npm audit fix`.*

*Items resolved in 2026-10-06 audit: `source-map-js` HIGH (GHSA-68fv-2mgg-jv7q) and `brace-expansion` DoS advisories patched via `npm audit fix`; no production runtime impact.*

*Items resolved in 2026-09-08 audit: fflate 0.8.2 → 0.8.3 via `npm audit fix` (GHSA-px8p-9vwx-vf98 moderate, jsPDF dependency). L-new: admin PATCH email update now catches 23505 constraint violation and returns 409 instead of 500.*

*Items resolved in 2026-09-01 audit: L-7 (admin GET unbounded — `.limit(500)` added), L-8 (spotify-status leaked serviceUserId — removed from response), L-9 (teams DELETE count-check — replaced `.length` with `COUNT(*)::int`), L-10 (middleware HMAC comparison — replaced manual XOR loop with `crypto.subtle.verify`), L-new (admin PATCH/POST name field unsanitized — HTML stripping + 100-char cap applied matching roster PUT). Also applied `npm audit fix`: Next.js 15.5.15 → 15.5.25, postcss, nanoid, js-yaml, brace-expansion bumped.*

*Items resolved in 2026-08-25 audit: H-1 (admin PATCH Spotify token leak — column projection added to `.returning()`), L-5 (coachName validation — HTML stripping and 100-char cap applied).*

*Items resolved in 2026-08-04 audit: M-1 (practice generate-station approval gate), M-5 (role/status enum validation in admin routes), M-6 (Spotify routes skip approval gate — search, sync-playlist, disconnect), L-1 (practice-pdf loadPennant duplication — now imports from pdf.ts), L-5 (history GET unbounded — .limit(200) added), L-6 (db.ts non-null assertion replaced with explicit error).*

*Items resolved in previous audits: H1 (admin Spotify token leak), H2 (history POST validation), H3 (XSS in admin action page), M-prior (scheduler console.log), M-prior (page.tsx UUID), M-prior (Onboarding.tsx UUID), M3 (admin PATCH email validation), L1 (admin email env var), L3 (drizzle-kit devDependencies).*

---

## Gotchas

- **Session cookie vs. OAuth state**: the Spotify per-coach callback is in `PUBLIC_PATHS` (required for redirect flows), but the state token embeds the userId — so the callback can still associate tokens without relying on the session cookie being present.
- **Edge runtime in middleware**: `validateToken` reimplements the HMAC check using `crypto.subtle` (Web Crypto) because `crypto.timingSafeEqual` from Node.js is unavailable in the Vercel Edge runtime. The two implementations must stay in sync.
- **`getActiveTeam` has a side effect**: if a user has teams but no `activeTeamId`, it picks the oldest team and writes `activeTeamId` back to the DB. Callers should be aware this is not a pure read.
- **Solver runs client-side**: the backtracking scheduler runs in the browser, not on the server. This keeps the API surface simple but means mobile browsers may time out on edge-case constraint configurations.
- **Admin email env var**: `lib/email.ts` reads `ADMIN_NOTIFICATION_EMAIL`, falling back to `matthh@gmail.com`. The env var is optional but recommended to avoid leaking a personal address in source.
- **Spotify sync mutates the roster**: `/api/spotify/sync-playlist` may write default walk-on songs back to the roster if players are missing song assignments. This is a side effect callers should be aware of — it is fire-and-forget from the Generate handler.
