<p align="center">
  <img src="docs/images/logo.svg" alt="PickTick, a ticket with a check mark" width="128" height="128">
</p>

<h1 align="center">PickTick</h1>

<p align="center">
  A ticket site where the seat map is live.<br>
  Watch seats get taken as it happens. Hold yours for two minutes. Exactly one person gets it.
</p>

<p align="center">
  <a href="https://picktick.pmbodj49.workers.dev"><b>Open the live site</b></a>
  &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a>
  &nbsp;·&nbsp;
  <a href="PRODUCT.md">Product</a>
  &nbsp;·&nbsp;
  <a href="SPEC.md">Spec</a>
</p>

---

Open an event and you see every seat as it is right now: available, held, yours or sold. When someone else
taps a seat, it changes on your screen at once. Tap up to four of your own and they are yours for two
minutes while you decide. If a hundred people go for the same seat in the same instant, one gets it and
the other ninety-nine are told, politely, that someone got there first.

PickTick was built to show a classroom how a ticketing system handles contention, then let the whole room
try to break it from their phones. Reservations are free, no real ticket is issued, and there are no card
fields anywhere.

## Try it

1. Open the [live site](https://picktick.pmbodj49.workers.dev) on your phone and pick an event. The `hot`
   event is the one made to be fought over.
2. Open the same event on a second device, or ask a friend to. Hold a seat on one and watch it change on
   the other.
3. Pay with the fake button. Your ticket prints in place and sits under **My tickets** until you cancel it,
   which frees the seats.

Or fire the stampede yourself: `npm run contention -- https://picktick.pmbodj49.workers.dev hot Front-1-1 50`
sends 50 simultaneous holds at one seat. You get one `200` and forty-nine `409`s.

## What it does

- **Live seat map.** Changes by anyone are pushed to everyone viewing the event over a WebSocket. Each
  state differs by shape and mark as well as colour, so a washed-out projector can still tell them apart.
- **Holds that expire.** Up to 4 seats for 2 minutes. If you don't pay in time they return to the map on
  their own, and a visible countdown tells you how long you have.
- **No seat sold twice.** Simultaneous taps resolve to one winner, every time. See
  [why](#why-no-seat-is-sold-twice).
- **Live counters.** Each event shows holds granted, conflicts rejected, holds expired, seats sold, and how
  many people have it open right now.
- **Search and browse.** Search by performer, team, venue or city, filter by type and date, and see all of
  a performer's dates on one page. The landing page lists events near you (from Cloudflare's city-level
  location) or trending ones when there is none.
- **Book from the landing page.** Search, pick seats and pay without leaving the hero.
- **Tickets without accounts.** An anonymous cookie is your identity. Nothing to sign up for, nothing to
  forget.
- **Real events, optional.** With a Ticketmaster API key, real concerts, games and shows are mixed in with
  PickTick's own nine events. See [Real events](#real-events-from-ticketmaster).

## Quick start

Needs Node 22.18 or later (the scripts in `scripts/` run TypeScript directly).

```sh
npm install
echo "RESET_SECRET=dev-secret" > .dev.vars
npx wrangler d1 migrations apply picktick --local
npm run dev
```

Open the URL Vite prints (http://localhost:5173 unless that port is taken).

| Do this | Command |
|---|---|
| Run locally | `npm run dev` |
| Run the tests (79, in the Workers runtime) | `npm test` |
| Type-check | `npm run typecheck` |
| Build and deploy | `npm run deploy` |
| Fire 50 simultaneous holds at one seat | `npm run contention -- <url> hot Front-1-1 50` |
| Reset every seat, hold and booking | `curl -X POST <url>/api/admin/reset -H "x-reset-secret: <secret>"` |
| Regenerate seed data after editing `scripts/make-seed.ts` | `npm run seed` |

`<url>` is `http://localhost:5173` locally or the live URL. The contention script defaults to the `hot`
event, seat `Front-1-1` and 50 requests, then prints a count per HTTP status.

## How it works

```mermaid
flowchart LR
  client["Client<br/>React SPA"]
  api["Worker: Hono API<br/>routing, Zod checks,<br/>anonymous uid cookie"]
  catalog["Catalog and search<br/>catalog.ts"]
  tm["Ticketmaster<br/>Discovery API"]
  room["EventRoom<br/>Durable Object<br/>one per event"]
  pay["Pay<br/>fake button, no Stripe"]
  d1[("D1 (SQLite)<br/>catalog")]
  roomdb[("SQLite inside<br/>each EventRoom")]

  client -->|"GET /api/events/search<br/>GET /api/events/:id<br/>GET /api/performers/:id"| api
  client -->|"POST /holds<br/>POST /bookings"| api
  client <-.->|"WebSocket /live<br/>seat changes, viewers"| room
  api --> catalog
  catalog -->|"FTS5 search"| d1
  catalog -->|"real events, when a key is set"| tm
  api -->|"hold, book, cancel<br/>one request at a time"| room
  room --- roomdb
  room --- pay
  api -->|"My tickets index"| d1

  d1 ~~~ d1tables["<b>event</b><br/>id, venue_id, performer_id,<br/>name, description, type, starts_at<br/><br/><b>venue</b><br/>id, name, city, seat_map_json<br/><br/><b>performer</b><br/>id, name, blurb<br/><br/><b>user_booking</b><br/>booking_id, user_id, event_id, seats, total<br/><br/><b>event_fts</b> full-text index"]
  roomdb ~~~ roomtables["<b>seat</b><br/>id, price_cents, booking_id<br/><br/><b>hold</b><br/>seat_id, user_id, nickname, expires_at<br/><br/><b>booking</b><br/>id, user_id, nickname, total_cents, created_at<br/><br/><b>stats</b><br/>granted, rejected, expired, sold"]
```

| Piece | Built with | Holds |
|---|---|---|
| API | One Worker running Hono, every input checked with Zod | Routes, the anonymous identity cookie |
| Catalog and search | D1 (SQLite) with Drizzle and an FTS5 index | Events, venues, performers, the My tickets index |
| Seats | One `EventRoom` Durable Object per event, with its own SQLite storage | Seats, holds, bookings, counters, WebSocket viewers |
| Front end | React, React Router, TanStack Query, Tailwind CSS, built with Vite | The pages and the SVG seat map |

### Why no seat is sold twice

Every hold, payment and cancellation for an event goes to that event's Durable Object, which handles one
request at a time. Checking that a seat is free and marking it held happen in the same step, so there is
nothing to race and no lock to manage. Holds, sales and bookings live in the same storage, so there is no
cross-database transaction either.

### Why holds expire without a cleanup job

A hold is a row with an `expires_at` time, and any hold past that time is treated as absent. An alarm wakes
the room at the next expiry only to push the freed seats to viewers; correctness never depends on it.

The design follows Hello Interview's
[Ticketmaster breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/ticketmaster),
mapped onto Cloudflare.

### API

| Method and path | Does |
|---|---|
| `GET /api/events/search` | Search and filter events (`q`, `type`, `from`, `to`, `page`, `nearby=1`) |
| `GET /api/events/:id` | One event with its venue and seat layout |
| `GET /api/events/:id/live` | WebSocket: seat changes, counters and viewer count |
| `POST /api/events/:id/holds` | Hold a seat (409 if taken, 422 past 4 seats) |
| `DELETE /api/events/:id/holds/:seatId` | Release a held seat |
| `POST /api/events/:id/bookings` | Pay for your holds (410 if they ran out) |
| `GET /api/events/:id/bookings/:bookingId` | One booking |
| `DELETE /api/events/:id/bookings/:bookingId` | Cancel a booking and free its seats |
| `GET /api/performers/:id` | A performer and all their dates |
| `GET /api/me/bookings` | Your tickets |
| `POST /api/admin/reset` | Reset everything (needs `x-reset-secret`) |
| `GET /api/health` | Health check |

### Layout

- `src/worker/` the Worker: `index.ts` routes, `event-room.ts` (the Durable Object: seats, holds, bookings,
  live updates), `catalog.ts` (events, search, My tickets index on D1), `ticketmaster.ts`, `identity.ts`.
- `src/client/` the React app: `pages/` (Landing, Events, Event, Artist, Booking, Tickets, Privacy),
  `components/` (SeatMap, HeroBooking, CheckoutPanel, TicketCard, Stats, ...), `lib/` (API client, live
  room state, the booking hook).
- `shared/` types, limits (`HOLD_MS`, `MAX_HOLDS`) and seat layouts used by both sides.
- `migrations/` D1 schema and seed data.
- `scripts/` seed generator and the contention test.
- `test/` Vitest tests, run in the Workers runtime.
- `docs/` plans. See [`PRODUCT.md`](PRODUCT.md) for the brand and design principles.

## Configuration

| Name | Where | Needed for |
|---|---|---|
| `RESET_SECRET` | `.dev.vars` locally, `npx wrangler secret put RESET_SECRET` live | The reset endpoint |
| `TICKETMASTER_API_KEY` | `.dev.vars` locally, `npx wrangler secret put TICKETMASTER_API_KEY` live | Real events (optional) |

`.dev.vars` and `.reset-secret` (the live site's reset secret, kept locally) are gitignored. To reset the
live site:

```sh
curl -X POST https://picktick.pmbodj49.workers.dev/api/admin/reset -H "x-reset-secret: $(cat .reset-secret)"
```

### Real events from Ticketmaster

Without a key the site shows only its own nine events. To add real ones, create a free account at
https://developer.ticketmaster.com, copy your app's Consumer Key, and set it as `TICKETMASTER_API_KEY`
(above). Restart `npm run dev` after editing `.dev.vars`.

The API has no seat data, so each real event gets a generated house sized to its type (90 to 184 seats),
and the site says the seat map and prices are PickTick's own. Ticketmaster allows 5 requests per second and
5,000 per day; responses are cached for 5 to 10 minutes.

## Deploy your own

1. `npx wrangler login`
2. `npx wrangler d1 create picktick`, then put the printed `database_id` into `wrangler.jsonc`
3. `npx wrangler d1 migrations apply picktick --remote`
4. `npx wrangler secret put RESET_SECRET` (and `TICKETMASTER_API_KEY` if you want real events)
5. `npm run deploy`

It fits Cloudflare's free plan.

## Design

Dark by choice: obsidian ink, velvet curfew and almond hearth, with Archivo's wide display weights for
headlines. The site is flat everywhere except the landing hero's soft gradient. Seat states never rely on
colour alone. Motion only marks a change of state and is removed for anyone who prefers reduced motion.
Every seat is a labelled, keyboard-reachable control, and countdown and conflict messages are announced to
screen readers (WCAG 2.2 AA). [`PRODUCT.md`](PRODUCT.md) has the audience and design principles.

## Left out on purpose

Real payments, accounts, an admin UI for events, a virtual waiting queue, rate limiting and edge caching.
Each is a non-goal for a classroom demo.

---

<p align="center"><sub>Made by Abdoulaye Mbodj</sub></p>
