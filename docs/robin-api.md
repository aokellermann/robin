# Robin API notes (hard-won, verify before "fixing")

Base: `https://api.robinpowered.com/v1.0`. Discovered by watching the dashboard's requests plus
probing; Robin's public docs don't cover most of this.

- **Auth**: `POST /auth/users` with HTTP Basic (email/password) and JSON body
  `{"remember_me":true}` (the `organization` field is optional) → `data.access_token`
  (+ `account_id`, `expire_at`). `remember_me:false` gives a ~2h token; `true` gives ~14 days.
  Scopes are always just `basic_read, basic_write`. Send as `Authorization: Access-Token <token>`.
- **Org/location discovery**: `GET /me/organizations` → the user's orgs (filter `disabled_at`);
  `GET /organizations/{id}/locations?per_page=100` → locations with `time_zone`. Most requests
  also want a `Tenant-Id: <org id>` header (`/me/organizations` works without it).
- **Spaces**: `GET /locations/{locId}/spaces?per_page=200&include=calendar` — one request returns
  all spaces with their calendars. Bookable rooms have `behaviors` containing `"scheduling"` and a
  non-null `calendar`. A few scheduling spaces have no calendar and
  cannot be booked via `POST /events`; since 2026-10-08 the app drops every calendar-less space
  so they never appear in the grid or map.
  Spaces also carry `description` (room notes, e.g. broken-equipment warnings) and `image` (photo
  on static.robinpowered.com — that host must stay in the CSP img-src). Gotcha: `type: "other"`
  spaces with no calendar are tenant office areas drawn on the floorplan,
  not rooms — Robin's own UI hides them. Some bookable non-meeting rooms (wellness rooms etc.) are also `type: "other"` but WITH
  calendars, so the filter must key on the calendar, never on `type`.
- **Events for a day**: `GET /spaces/{id}/events?after=...&before=...&per_page=100`, one request
  per space, fanned out in parallel from the browser.
- **Timestamp format gotcha**: Robin 400s on `Date.toISOString()` output — it rejects the `.000`
  milliseconds. Use `YYYY-MM-DDTHH:MM:SS±HH:MM` (no millis). Responses use `-0700` (no colon)
  offsets, which `new Date()` parses fine.
- **Booking — the important part**: `POST /spaces/{id}/events` returns
  `403 "Booking this space is restricted to admins"` for normal members regardless of time of day.
  The path that works (what the dashboard effectively does) is `POST /events` with body:
  `{title, space_id, calendar_type, calendar_mailbox_address, start:{date_time,time_zone},
  end:{date_time,time_zone}}` where `calendar_type` = the space calendar's `remote_type`
  (`"google"`) and `calendar_mailbox_address` = its `space_resource_email`
  (`...@resource.calendar.google.com`). Returns 201 with the caller as `creator_id`. Rooms are
  Google resource calendars synced by Robin's scheduler account.
  **You must also pass `invitees: [{email: <your email>}]`** — without it the event exists only on
  the room's calendar: it never appears in the user's Robin schedule (`/me/events`), and no
  calendar invite/email is sent. With the invitee it shows in `/me/events` (which is what the
  dashboard's schedule/user view reflects) and Google emails the invite. `is_organizer: true` in
  the invitee is ignored (the resource calendar stays organizer).
- **Edit**: `PATCH /events/{id}` with any subset of `{title, description, invitees, visibility,
  start, end, recurrence}` (send `start` and `end` together when changing times). No PUT (405).
  `space_id`/`calendar_mailbox_address` in a PATCH are silently ignored (200, unchanged) — moving
  an event to another room requires POST new + DELETE old.
  `recurrence` PATCHes only on the series master id — an instance id 400s; `recurrence: null`
  removes the rule, and adding a rule to a plain event turns it into a series. `description`
  works on POST/PATCH and comes back in both GET and the events list.
- **Cancel**: `DELETE /events/{id}` (works for own events). For recurring series, instance ids
  look like `{masterId}_{YYYYMMDDTHHMMSSZ}`; DELETE on an instance id cancels just that
  occurrence, DELETE on the master id cancels the whole series.
- **Recurring**: pass `recurrence: ["RRULE:..."]` (standard RRULE) in the `POST /events` body;
  instances materialize on the room calendar within a couple seconds. Verified accepted:
  FREQ=DAILY/WEEKLY/MONTHLY/YEARLY, INTERVAL, BYDAY (multi-day and ordinal like `1FR`/`-1MO`),
  BYMONTHDAY, COUNT, UNTIL, and never-ending rules (no COUNT/UNTIL). Google reorders params on
  storage (e.g. COUNT before INTERVAL) — parse by key, not position.
- **Private**: `visibility: "private"` in the `POST /events` body (Robin's default is `"default"`; the app and `book_room` send `"private"` unless the user unchecks it / passes `private: false`).
- **Extra attendees**: more entries in `invitees`. Only org-member emails are retained by Robin
  (an external gmail was silently dropped from the invitee list); `is_organizer: true` is ignored.
- **Amenities**: `GET /spaces/{id}/amenities` per space (one request each; the app caches them in
  the spaces localStorage blob). Gotcha: `include=amenities` on the spaces *list* returns `[]`
  for every space even though the per-space endpoint has data — don't "simplify" to it.
- **Free/busy is `POST /free-busy/spaces`** (documented at docs.robinpowered.com since 2025; the
  `GET` form is deprecated and 500s for everything). Body: `scope` (`space_ids`/`location_ids`),
  `view_options.bounds` `{from,to}` and **`view_options.prioritization_type`, required** although the
  docs call it optional (400 without it); `paging_info.per_page` defaults to 10. Works with a member's
  token; a whole building for a day is one ~0.4 s request. Its default type filter keeps untyped
  rooms and `breakout`/`call`/`conference`/`meeting`/`office`/`study_room` only; a `filters.types`
  list drops untyped rooms, and an unknown type in it gave a 500, so other types go in a second
  request naming only types Robin returned. Busy blocks carry events without title, creator or description, so it can
  answer "is it free" (`find_free_rooms`, with per-space fetches as the fallback) but not the grid or
  "mine", which still fan out over `GET /spaces/{id}/events`.
- **CORS**: `access-control-allow-origin: *` on api.robinpowered.com, so no proxy is needed.
- **Levels (floors)**: `GET /locations/{locId}/levels`. Spaces carry `level_id`.
- **Floorplans / map geometry** live on a separate service, `atlas.services.robinpowered.com`
  (CORS `*` too; same `Access-Token` auth + `Tenant-Id` header):
  - `GET /floorplans/levels?ids=<levelIds>` → per level a public `svg` URL
    (storage.googleapis.com, no auth) and `bounds` (always the full `[-180..180]×[-90..90]`).
  - `GET /layers/spaces?ids=<spaceIds>` → GeoJSON Polygon features, `properties.ownerId` = space
    id, coords in that same world space with **y up** (map to pixels via
    `xpx=(x+180)/360*W`, `ypx=(90-y)/180*H` where W×H is the floorplan SVG's intrinsic size).
  - `GET /layers/levels?ids=...` returns `[]` and `GET /organizations/{org}/layers/all` returns
    markers (restrooms etc.) — the per-space query above is the useful one.
- **Dark Reader gotcha**: the user's browser runs Dark Reader, whose fallback stylesheet sets
  `background-color` on *every* element with `!important`. The floorplan is therefore rendered as
  one self-contained inline `<svg>` (white `<rect>` + `<image>` + polygons) — SVG shapes use
  `fill`, which background overrides can't touch. A plain `<img>`/`<canvas>` with a transparent
  overlay SVG gets its background repainted dark and the floorplan becomes invisible.
- GraphQL (`federation-gateway.robinpowered.com/graphql`) exists (persisted queries, used by the
  people directory) but has introspection disabled and its CORS allowlist covers
  only Robin's own origins, so the browser can't call it — hence the Worker proxy. REST's
  `/organizations/{id}/users` is 403 for non-admin members; the GraphQL persisted query is the
  only member-accessible directory. Event descriptions synced from Google Calendar are HTML —
  render via DOMParser textContent, never innerHTML.
