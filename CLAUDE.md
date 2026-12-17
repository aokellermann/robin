# CLAUDE.md

Fast generic room-booking frontend for Robin (robinpowered.com), replacing the slow
dashboard.robinpowered.com UI. Works with any Robin org/building — the user's organization and
location are discovered from the API after login. Static single-page app served by a Cloudflare
Worker — the browser talks to Robin's REST API directly (CORS is `*`). The
Worker has one server route, `GET /api/users` (`worker.js`): a proxy for the GraphQL people
directory, which is CORS-allowlisted to Robin's own dashboards and so unreachable from the
browser. It forwards the caller's own `Authorization`/`Tenant-Id` headers upstream (persisted
query `getPagedUsers`, hash in worker.js, captured from the dashboard's own requests) — no
credentials live in the Worker.

## Public repo: no account specifics

This repo is going to be public. Never put anything about the author's own Robin account,
org, buildings, floors, rooms or desks in tracked files (README, CLAUDE.md, code comments,
tool descriptions, tests): no real desk codes, room names, building names, floor numbers,
org ids, account ids or email addresses. Use obviously generic examples (desk `3A1`, "Room
A") and describe room types by Robin's `type` values, not by what the author's building has.
The author's deployment (domain, Cloudflare account, KV namespace id) is not tracked either: it
lives in the gitignored `wrangler.prod.jsonc`. Tracked files must never mention the domain or
the account name; `wrangler.jsonc` is the generic template with a KV id placeholder.

## Commands

```bash
wrangler dev --port 8787                # local dev (origin = http://localhost:8787)
wrangler deploy                         # generic deploy to <name>.<subdomain>.workers.dev
wrangler deploy -c wrangler.prod.jsonc  # the author's deployment (untracked config)
```

No build step. One dependency, `@cloudflare/workers-oauth-provider` (`bun install`; wrangler bundles it);
Dependabot (`.github/dependabot.yml`) watches bun and github-actions on the 1st and 15th (github-actions is a no-op
until workflows exist). `public/`: `index.html` (markup shell), `app.js` (all logic),
`style.css`, `_headers` (CSP + security headers — script/style must stay in external files; the
CSP has no `unsafe-inline`, so inline `style=` attributes in JS-generated HTML are blocked too;
use classes or the `hidden` attribute).

Search engines never index it: `X-Robots-Tag: noindex, nofollow, noarchive` comes from
`_headers` for the static files and from the `fetch` wrapper in `worker.js` for everything else.

## Detail in `docs/`

Read the file for the area you touch before changing it; the rules below are what every change needs.

| File | Read before touching |
| --- | --- |
| `docs/robin-api.md` | any Robin API call: auth, spaces, events, booking, edit/cancel, recurrence, free/busy, floorplans (hard-won, verify before "fixing") |
| `docs/app.md` | the single-page app: logins, localStorage keys, the grid, "Free at", the wrangler compatibility date |
| `docs/mcp.md` | `/mcp`, OAuth and the consent page, token lifetimes, the tools, office / nearest room, local testing |
| `docs/deploy.md` | the per-request origin, the untracked prod config, custom domains, taking the site offline |

## Rules

- **Robin's API is undocumented in places**: the notes in `docs/robin-api.md` were found by watching the dashboard and
  probing. Verify against the live API before "fixing" one. In particular: timestamps carry no milliseconds
  (`YYYY-MM-DDTHH:MM:SS±HH:MM`); a booking is `POST /events` with the room's calendar fields and the user in
  `invitees`, never `POST /spaces/{id}/events`; a room is bookable by its calendar, never by its `type`; amenities
  are fetched per space, never with `include=amenities`.
- **The password never reaches the Worker**: the browser logs in to Robin itself and the consent page posts only the
  token, which the Worker verifies before binding it (`docs/mcp.md`).
- Event descriptions synced from Google Calendar are HTML: render via DOMParser `textContent`, never `innerHTML`.
- The floorplan is one self-contained inline `<svg>` because Dark Reader repaints element backgrounds
  (`docs/robin-api.md`); don't move it back to an `<img>` or `<canvas>`.
- "Mine" = `creator_id` matches the logged-in `account_id`, in the app and the MCP tools alike.
- Bump the wrangler `compatibility_date` together with wrangler itself (`docs/app.md`).
