# App architecture

- Two logins: email+password (`POST /auth/users`) and **paste-a-token** (`public/token-login.js`,
  shared by `app.js` and the consent page's `authorize.js`): the user copies the dashboard's
  own `Access-Token` from the DevTools Network tab (added 2026-10-09 for Google/SSO users who
  have no Robin password). `parseRobinToken` accepts a bare token, `Access-Token x`, a whole
  `Authorization:` header line, or the dashboard's `{"access_token","expire_at"}` JSON;
  `robinTokenLogin` validates it with `GET /me` (`data.id` = account_id, `data.primary_email.email`).
  `/me` does not report expiry, so `expire_at` is assumed 14 days out and the usual 401 → logout
  handles earlier expiry. Robin has no third-party Google sign-in: the dashboard's Google button
  is a Google OAuth redirect to `dashboard.robinpowered.com/api/oauth/google`, exchanged for a
  Robin token by the dashboard's private `/api/sso/google` backend, not by the public API.
- Auth token + account_id stored in `localStorage["robin.auth"]`; the chosen org/building in
  `localStorage["robin.site"]` (`{org_id, org_name, loc_id, loc_name, tz}` — auto-picked when the
  account has exactly one, otherwise a picker card is shown; the building button in the header's
  hamburger menu switches).
  Spaces/map/floor caches are keyed per location: `robin.spaces.v2:<locId>`, `robin.map:<locId>`,
  `robin.level:<locId>`; spaces refresh in the background. On 401 the app logs out.
- Grid: rooms × 15-min slots (8:00–19:00). Click a free slot → book popover; click one of your own
  bookings (green) → cancel. "Mine" = `creator_id` matches the logged-in `account_id`.
- The header's "Free at" select (`#freeat`, state `filterMin`: `null` / `"now"` / minute-of-day) is
  the one time filter for both views: it hides rooms busy in that 30-min window in the grid (and
  tints the two columns) and picks the time the map colours by. With no filter the map colours by
  the current time (today) or 9:00. There is no separate map-only time picker.
- The wrangler `compatibility_date` tracks the date of the last wrangler upgrade (2026-10-09,
  wrangler 4.149.0): wrangler's bundled runtime rejects dates newer than itself, so bump both together.
