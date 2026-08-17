# Getting Started

The canonical setup lives in the
[README](https://github.com/thmslhst/sourcesduvercors/blob/main/README.md) and
is not repeated here. This page covers what the README doesn't: how far you can
get without a database, the traps that have actually cost people an afternoon,
and how to run the offline test suite.

## Prerequisites

Node 22 (what CI runs) and npm. Nothing else is required to start.

```bash
npm install
npm run dev
```

`npm install` runs `prisma generate` via `postinstall`, which needs
`DATABASE_URL` to be *parseable* but does not connect to anything. Copy
[`.env.example`](https://github.com/thmslhst/sourcesduvercors/blob/main/.env.example)
to `.env` before installing and you will not think about it again.

## How much you can do without a database

More than you'd expect. The parts of this codebase that are hardest to get
right — the confidence derivation, the display logic, the outbox state machine,
the observation input rules — are pure functions with unit tests and no
database anywhere near them.

```bash
npm test          # Vitest, no database, no network
npm run typecheck
npm run lint
```

If your change lives in `lib/domain/`, that loop is your whole development
cycle. CI runs exactly these three commands plus `prisma generate`, so a green
local run is a green CI run.

You need a real database once you touch API routes, the Prisma schema, or
anything that reads sources.

## Database

Follow the README's Neon section: create **your own** Neon project, put its
connection string in `.env`, and run `npm run db:migrate`. The initial
migration enables PostGIS itself, so there is no manual extension step.

> **There is no shared development database.** Point `DATABASE_URL` at a
> project you created and control. The production database holds real hikers'
> observations, and observations are append-only — a mistake against it cannot
> be tidied up afterwards.

Then populate the catalog from the committed OSM snapshot, which is the fastest
path and does not depend on Overpass being in a good mood:

```bash
npm run import:osm -- --from-file=data/overpass-vercors.json
```

Re-imports are idempotent — they upsert on `osm_type` + `osm_id` and never
overwrite curated fields.

## Auth in development

Sign-in is passwordless: the app emails a magic link. Without a `RESEND_API_KEY`
the link is **printed to the server console** instead of being sent, which is
the normal local setup. Copy it out of your terminal and paste it into the
browser.

Note that you do not need a session to *make* an observation — capture is
unauthenticated by design and the write lands in the outbox. You need one for
the write to reach the database.

## Running the offline end-to-end suite

```bash
npm run test:e2e
```

This one is unusual and worth understanding before it confuses you. Browser
network emulation does not reliably apply to service-worker fetches, so the
Playwright spec **owns a real server and kills it** to simulate airplane mode.
It builds into a separate `.next-e2e` directory on port 3210 and reads the
magic link from the server's stdout. Test data hangs off one dedicated
`.test`-domain user that is hard-deleted before and after each run.

Consequences: it is slower than you expect, it needs a working `DATABASE_URL`,
and a stray process on port 3210 will make it fail in a way that looks like a
product bug.

## Traps

**MapLibre is pinned to `^5` on purpose.** Version 6.0.0 silently fails to load
any style in this setup — the style stays unparsed and *no error is emitted*,
so the map is simply blank with a clean console. Do not "helpfully" upgrade it.
See
[ARCHITECTURE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ARCHITECTURE.md)
§ Cross-cutting decisions.

**The service worker is hand-rolled** and lives at
[`public/sw.js`](https://github.com/thmslhst/sourcesduvercors/blob/main/public/sw.js)
— plain JavaScript, no Workbox, no next-pwa. Because Next hashes chunk URLs,
the install step discovers app-shell assets by *parsing the served HTML*. If
you change how the shell is delivered, check the SW still finds it.

**The downloaded basemap cache is deliberately unversioned** (`sdv-basemap-v1`).
A service-worker update must never discard a 40 MB download a hiker made before
leaving. Think twice before touching cache names.

**`/api/*` is never cached by the service worker.** Offline data comes from
IndexedDB and nowhere else, so there is exactly one staleness model. Adding an
API response to the SW cache would quietly create a second one.

**Importing from Overpass directly can hang** behind restrictive network
setups. Prefer `--from-file` with the committed snapshot; reach for a live
fetch only when you actually intend to refresh the catalog.

## Deploying

Every push to `main` deploys to Vercel automatically. There is no staging
environment.
