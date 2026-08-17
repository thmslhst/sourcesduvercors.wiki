# Sources du Vercors

**Live:** [sourcesduvercors.fr](https://sourcesduvercors.fr) · **Code:** [MIT](https://github.com/thmslhst/sourcesduvercors/blob/main/LICENSE) · **Catalog:** ODbL (© OpenStreetMap contributors)

An offline-first PWA that helps hikers judge whether a natural water source in
the Vercors is actually flowing. It answers one question and no others:
**"Can I trust this water source?"**

In a limestone massif, a mapped spring can be bone dry in August while another
a few kilometres away still runs. OpenStreetMap and paper maps say *where*
springs are; nothing says *whether they are flowing right now*. For a
multi-day hiker that gap decides how much water to carry, which variants are
safe, and sometimes whether the trek works at all.

So the app shows every mapped source in the massif with a **status** (flowing →
dry) and a **confidence level** derived from how recent and how corroborated
the reading is — and it lets you file an observation in a few taps, with no
network, on a plateau.

---

## This wiki vs. the repo docs

The repository root carries eight long-form documents that are the **source of
truth**. They are current, they are opinionated, and they explain *why* far
better than a wiki summary could.

**This wiki does not duplicate them.** It is the orientation layer: how to get
running, how to work in a way that will survive review, and which questions
have already been settled. When the two disagree, the repo docs win — and
that's a wiki bug worth fixing.

| Repo document | What it answers |
|---|---|
| [PROJECT.md](https://github.com/thmslhst/sourcesduvercors/blob/main/PROJECT.md) | The original founding brief, kept verbatim |
| [VISION.md](https://github.com/thmslhst/sourcesduvercors/blob/main/VISION.md) | Why this exists, success criteria, long-term direction |
| [PRODUCT_PRINCIPLES.md](https://github.com/thmslhst/sourcesduvercors/blob/main/PRODUCT_PRINCIPLES.md) | Decision rules: scope, offline-first, honesty, tap budgets |
| [DOMAIN.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DOMAIN.md) | Vocabulary, status scale, confidence rules, FR/EN glossary |
| [ARCHITECTURE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ARCHITECTURE.md) | Stack, offline strategy, API sketch, revisit triggers |
| [DATABASE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DATABASE.md) | Schema, derived-status view, migrations |
| [DATA_SOURCES.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DATA_SOURCES.md) | OSM import, tag mapping, ODbL obligations |
| [ROADMAP.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ROADMAP.md) | Phases 0–4 with exit criteria; post-MVP backlog |

Wiki pages: **[Getting Started](Getting-Started)** ·
**[Contributing](Contributing)** · **[Domain Cheat Sheet](Domain-Cheat-Sheet)** ·
**[Settled Decisions](Settled-Decisions)**

---

## Where the project is

Phases 0–3 are complete, and Phase 3 was the MVP: an installable PWA with a
hand-rolled service worker, an IndexedDB snapshot and outbox, offline
confidence decay, a downloadable PMTiles basemap, and an end-to-end offline
test that kills a real server to simulate airplane mode.

Phase 4 (polish & launch) is in progress. What is left is in
[ROADMAP.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ROADMAP.md#phase-4--polish--launch)
— a performance pass, magic-link delivery from a verified sending domain,
seeding real observations from actual outings, and outreach. The most useful
contribution right now is probably **walking to a spring and reporting what you
see**, not code.

---

## The shape of the thing, in one minute

One Next.js app on Vercel serves both the UI and a small versioned API.
PostgreSQL/PostGIS on Neon holds the catalog and the observations. The client
is a PWA that keeps working with zero bars.

Three ideas carry most of the design:

**One snapshot.** The whole Vercors catalog with its derived statuses is a few
hundred rows — well under a megabyte of JSON. The client fetches all of it and
stores it in IndexedDB. Offline reads hit IndexedDB, never the network. There
is no pagination and no bbox querying, because at this scale there doesn't need
to be.

**One outbox.** Observations and confirmations made offline are appended to an
IndexedDB queue with a client-generated UUID and replayed when connectivity
returns. The UUID makes replay idempotent. A flush never deletes a
contribution: a refused item is kept, stamped with why it bounced, and only the
hiker removes it.

**One derivation.** `(status, confidence, last_observed_at, confirmations)` is
computed by exactly one rule, written twice and held identical by tests — the
`source_current_status` SQL view on the server, and `deriveConfidence` in
[`lib/domain/confidence.ts`](https://github.com/thmslhst/sourcesduvercors/blob/main/lib/domain/confidence.ts)
which the offline client re-runs against its own clock so trust decays with no
network. If you find yourself writing a third copy, stop.

---

## The five hard rules

These are not style preferences. A change that breaks one of them will be sent
back regardless of how well it is written — see [Contributing](Contributing)
for what each means in practice.

1. **Scope.** No navigation, routing, GPX, weather, or social features. If a
   feature would also make sense in Komoot or AllTrails, it probably doesn't
   belong here.
2. **Vocabulary.** Use the exact identifiers from
   [DOMAIN.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DOMAIN.md)
   — `flowing`, `low_flow`, `dripping`, `dry`. `unknown` is derived and never
   stored.
3. **One derivation.** Status and confidence rules live in one place. Never
   re-implement them ad hoc.
4. **Offline is primary, not tolerated.** Any new feature must state how it
   behaves with zero connectivity.
5. **Observations are append-only.** No updates, no hard deletes. Soft-delete
   only; reactions are the one editable record.

And one licensing obligation that is not negotiable: the catalog is derived
from OpenStreetMap under ODbL. Attribution stays on the map and on the about
card.
