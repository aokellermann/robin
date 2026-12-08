# robin

A fast room-booking frontend for [Robin](https://robinpowered.com), replacing the slow
dashboard.robinpowered.com UI.

Sign in with your Robin account and you get a day grid of every bookable room in your
building — rooms × 15-minute slots — that loads in about a second. It works with any Robin
organization: your org and building are discovered from the API after login (with a picker
if you belong to several).

## Features

- **One-click booking** — click a free slot, set title/duration, book. Attendees get the
  Google Calendar invite as usual.
- **Drag to manage** — drag your bookings to another time or room, and drag the right edge
  to extend or shorten them, with live previews and 15-minute snapping.
- **Full editing** — title, description, attendees, time, duration, visibility, and
  recurrence, on single events or series.
- **Real recurrence** — daily/weekly/monthly/yearly, "every N", weekday pickers,
  day-of-month or nth-weekday patterns, ending never / after N / on a date. Rules the
  editor can't represent are preserved untouched.
- **Attendee autocomplete** — type a name or email and pick from the org directory.
- **Office map** — per-floor floorplans with clickable room shapes, colored by
  availability at a chosen time.
- **Room info** — capacity, amenity filters and emoji badges, photos, and room notes
  (e.g. "videoconferencing is broken") surfaced in the grid and booking popover.
- **Private bookings** (the default), date navigation, minimum-capacity filter, light/dark theme.

## How it works

Static single-page app (vanilla JS, no build step, no dependencies) served by a Cloudflare
Worker. The browser talks to Robin's REST API directly — credentials never touch the
server. The Worker has exactly one server route, `/api/users`, which proxies Robin's
GraphQL people directory (browser-inaccessible due to its CORS allowlist) using the
caller's own token; no credentials are stored server-side.

```
public/
  index.html   markup shell
  app.js       all application logic
  token-login.js  paste-a-token sign-in, shared with the MCP consent page
  style.css    styles (light/dark via prefers-color-scheme)
  _headers     CSP + security headers
worker.js      the /api/users directory proxy
wrangler.jsonc Cloudflare Worker config
```

Your Robin password is sent only to `api.robinpowered.com` (HTTP Basic, once, over TLS) to
mint an access token, which lives in your browser's localStorage along with cached room
data. A strict Content-Security-Policy (no inline script/style, allowlisted hosts only)
backstops the whole thing.

### Signing in without a password

If you sign in to Robin with Google or another SSO provider you may have no Robin
password at all, and you might simply prefer not to type one into a third-party site.
Either way, pick **Sign in with an access token instead** on the login card and paste the
token the Robin dashboard already uses:

1. Sign in at [dashboard.robinpowered.com](https://dashboard.robinpowered.com) as usual.
2. Open the browser's developer tools (F12), choose the **Network** tab and reload.
3. Click any request to `api.robinpowered.com`, find the `Authorization` request header
   and copy its value (`Access-Token …`). The prefix is optional; the app strips it.

The token is checked against `GET /me` and then used exactly like one minted from a
password: it lasts about two weeks, goes only to `api.robinpowered.com`, and cannot change
your password. Robin offers no public "sign in with Google" for third-party apps (the
dashboard's Google button goes through its own private backend), so this is the only path
for SSO accounts.

Password users who want to avoid typing it into any website can mint a token from a
terminal and paste that instead:

```bash
curl -u you@example.com https://api.robinpowered.com/v1.0/auth/users \
  -H 'Content-Type: application/json' -d '{"remember_me":true}'
```

The same option exists on the MCP consent page.

### Checking that the site runs this code

There is no build step, so the files served by a deployment are byte-for-byte the files
in `public/`. Anyone can verify that against a checkout (replace the host):

```bash
for f in index.html app.js token-login.js authorize.js style.css; do
  diff <(curl -s "https://<host>/${f/index.html/}") "public/$f" && echo "$f ok"
done
```

and the live `Content-Security-Policy` header (`curl -sI https://<host>/`) shows
that the page can only talk to itself and Robin's two API hosts. This proves what is
served *right now*, not what will be served tomorrow; if that matters to you, clone the
repo and serve `public/` yourself (`wrangler dev`, or any static file server for
everything but the people directory, which needs the Worker's `/api/users` proxy).

## Development

```bash
bun install
wrangler dev --port 8787   # local dev
```

### Deploying your own

The code has no idea where it runs: the Worker takes its origin from each request, so the
OAuth issuer, the MCP resource URL and the consent page all follow whatever domain you put
it on. To host an instance:

1. `wrangler kv namespace create OAUTH_KV` and put the id into `wrangler.jsonc`
   (replace the placeholder), or copy the file to `wrangler.<x>.jsonc` (gitignored) with
   your values and pass it with `-c`.
2. `wrangler deploy` (or `wrangler deploy -c wrangler.<x>.jsonc`). Without `routes` it lands
   on `robin.<your-subdomain>.workers.dev`; add a custom domain via `routes` to use your own.
3. Point MCP clients at `https://<your host>/mcp`.

`CLAUDE.md` documents the reverse-engineered Robin API surface (auth, booking via
`POST /events` with the room's resource-calendar mailbox, recurrence semantics, the atlas
floorplan service, and assorted gotchas) — read it before touching API code, most of it
was hard-won and none of it is in Robin's public docs.

## MCP server (Claude Desktop, claude.ai, any MCP client)

The Worker is also a remote MCP server at `https://<host>/mcp`, so Claude can list
rooms and book, edit and cancel bookings for you. Add it as a custom connector (Claude
Desktop / claude.ai → Settings → Connectors → Add custom connector → that URL). Anyone with a
Robin account can use it; nothing is tied to one org or person.

Connecting opens `/authorize` on the deployment. **Your Robin password never reaches this
server**: the page logs in to `api.robinpowered.com` from your browser (same as the app
itself) and hands the Worker only the resulting Robin access token, which it verifies
against Robin and stores encrypted in Workers KV, bound to the OAuth grant issued to your
Claude. Every tool call runs with your own token, so bookings are yours and nobody can see
or touch anyone else's. Robin tokens last about two weeks and cannot be refreshed; when
yours expires the connector asks you to reconnect.

Tools: `list_rooms`, `find_free_rooms`, `room_schedule`, `my_bookings`, `book_room`,
`edit_booking`, `cancel_booking`, `set_office`, each with an optional `building` when your org
has several (the first is the default). Times are building-local `YYYY-MM-DDTHH:MM`.

Tell Claude where you sit ("my office is 3A1") and it calls `set_office`, which resolves the
desk code on Robin's floorplan and remembers it for your account. From then on free rooms are
ranked nearest-first, and "book me a room at 3" with no room named takes the closest free one.

OAuth 2.1 with PKCE, dynamic client registration and Client ID Metadata Documents, via
[`@cloudflare/workers-oauth-provider`](https://github.com/cloudflare/workers-oauth-provider)
(the Worker's only dependency). Discovery: `/.well-known/oauth-authorization-server` and
`/.well-known/oauth-protected-resource/mcp`.

## License

MIT, see [LICENSE](LICENSE).
