# MCP server (`/mcp`) and OAuth

Added 2026-10-08 so Claude Desktop / claude.ai (custom connector, URL `https://<host>/mcp`)
and any other MCP client can book rooms. Multi-user by design: each person connects with their
own Robin account.

- `worker.js` wraps everything in `OAuthProvider` from `@cloudflare/workers-oauth-provider`
  (the repo's only dependency; `bun install`, wrangler bundles it). Provider-owned routes:
  `/oauth/token`, `/oauth/register` (DCR), `/.well-known/oauth-authorization-server`,
  `/.well-known/oauth-protected-resource/mcp`. KV binding `OAUTH_KV` (its namespace id lives only in the
  untracked `wrangler.prod.jsonc`) holds clients, grants and tokens;
  `props` are encrypted with key material wrapped by the token, so KV never holds a usable
  Robin token in the clear. `compatibility_flags: ["global_fetch_strictly_public"]` is required
  for CIMD client lookups.
- **`/authorize` is the consent page, rendered by the Worker** (`consentPage()` in worker.js,
  script `public/authorize.js`, styles at the end of `style.css`). The browser logs in to
  Robin directly (`POST /auth/users`, `remember_me: true`), picks the org if there are several
  (no building picker: every location of the org is stored and tools take an optional
  `building`, defaulting to the first), then POSTs JSON `{handle, decision, token, account_id,
  email, expire_at, org_id, org_name, locations: [{id, name, tz}]}` to `/authorize`. The Worker verifies the token with
  `GET /me/organizations` (and that `org_id` is one of them) before `approveConsent` +
  `completeAuthorization`, so a caller can only bind their own Robin session. **The password
  never reaches the Worker** — keep it that way; it is the whole trust argument for other users.
  The page sets its own CSP (`_headers` only covers static assets).
- Robin tokens last ~14 days and cannot be refreshed, so `tokenExchangeCallback` caps
  `accessTokenTTL` to the time left and throws `invalid_grant` (which revokes the grant) once
  `expire_at` has passed; `refreshTokenTTL` is 15 days. `/mcp` answers 401 `invalid_token` when
  the stored token is expired or Robin returns 401, which makes the client re-run the flow.
- `mcp.js` is a hand-rolled **stateless** Streamable HTTP server (POST JSON-RPC → JSON; GET 405,
  notifications 202, no batching, no sessions). Tools: `list_rooms`, `find_free_rooms`,
  `room_schedule`, `my_bookings`, `book_room` (conflict-checks first, always invites the user),
  `edit_booking`, `cancel_booking`, all with an optional `building`. "Mine" = `creator_id` match, same as the app (there is no
  verified `/me/events` usage; `my_bookings` fans out over all rooms). Spaces are cached in
  module memory for 10 min per org/location. Time parsing: `YYYY-MM-DDTHH:MM` is building-local
  (the chosen location's `tz`, via Intl offset math), anything with an offset/Z is taken as-is; output is always
  Robin's millisecond-free `±HH:MM` format. Robin API rules above apply unchanged.
- Local testing: `wrangler dev --port 8799 --local-protocol https`. A Playwright script
  driving both logins and the whole OAuth flow (register → consent with a pasted token → code
  exchange → `/mcp` call) takes ~1 min to write; import Playwright from the bun global install
  (`~/.cache/.bun/install/global/node_modules/playwright/index.mjs`, browsers in
  `~/.cache/ms-playwright`), since a bare `import "playwright"` under `bun run` resolves a newer
  cached copy with no browser. Port 8787 is often taken by
  another repo's dev server; **https is required** or the metadata is published as `http://`
  and the resource lookup 404s). Register a client with `POST /oauth/register`, GET
  `/authorize?...` with PKCE and a cookie jar, POST the approve JSON with the same jar, exchange
  the code at `/oauth/token`, then call `/mcp` with `Authorization: Bearer`. A real Robin token
  for the approve step can be minted from the `dashboard.robinpowered.com` rbw entry with
  `remember_me: false` (2 h). Verified end to end on 2026-10-08.
- **Office / nearest room** (2026-10-08): `set_office "3A1"` resolves a desk code against Robin
  **seats** — private offices are not spaces; they are seat groups (`3A1_1..3`) inside the
  per-floor desk spaces (`behaviors: ["seats"]`, `GET /spaces/{id}/seats?per_page=200`), which
  the app never shows. Geometry comes from atlas `GET /layers/seats?ids=…` (same world space as
  `/layers/spaces`; polygon centroids, chunked 100 ids per request). The office record
  `{building_id, level_id, floor, seat, x, y}` lives in `OAUTH_KV` under `prefs:robin-<account_id>`
  (plain JSON, keyed by Robin account so it survives reconnects; `env.OAUTH_KV` is passed into
  `handleMcp`). `find_free_rooms`/`list_rooms` then sort by centroid distance with a penalty of
  one floorplan-width per floor apart (`distance_rank`, `same_floor`), and `book_room` without a
  `room` books the nearest free non-`break_room` with capacity ≥ 2 (or `min_capacity`). Robin
  exposes no seat assignment for a user (`/me/seats`, `/users/{id}/assigned-seats`,
  `/reservations/seats?user_ids=` are 404/empty), so the office is always user-supplied. The
  floorplan SVG has no text, so labels can't be read from it.
