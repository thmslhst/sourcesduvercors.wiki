# Contributing

Ideas, field reports, bug reports and pull requests are all welcome. This page
is about the kind of change that gets merged easily.

## The most valuable contribution is not code

The data model lives or dies on fresh observations. A summer afternoon spent
walking to four springs and reporting what you find — **especially the dry
ones** — does more for the product than most patches. Dry readings are the ones
that change a hiker's plan.

## Before you build something

Two questions kill most feature ideas, and it is much cheaper to ask them
before the branch than during review:

**Does it serve the one question?** The app answers *"Can I trust this water
source?"* and nothing else. Routing, GPX, navigation, weather, messaging,
achievements, profiles and feeds are explicit non-goals. The test from
[PRODUCT_PRINCIPLES.md](https://github.com/thmslhst/sourcesduvercors/blob/main/PRODUCT_PRINCIPLES.md):
*if a feature would also make sense in Komoot or AllTrails, it probably doesn't
belong here.*

**What does it do with zero connectivity?** Offline is the primary scenario,
not a degraded mode. "It shows a spinner until the network comes back" is not
an answer — the plateau has no network for two days. Every feature proposal
should state its offline behaviour explicitly, and a feature that cannot have
one is usually a feature that doesn't fit.

For anything non-trivial, open an issue first. A rejected idea with a written
reason is worth more than a rejected pull request.

## The rules that get changes sent back

### One derivation

Status and confidence come from exactly one rule, expressed in two places that
tests hold identical: the `source_current_status` SQL view, and
`deriveConfidence` in
[`lib/domain/confidence.ts`](https://github.com/thmslhst/sourcesduvercors/blob/main/lib/domain/confidence.ts).
The client re-runs the same function against its own clock so that cached
confidence decays offline.

If you need a status or a confidence level, import it. Do not inline
"`age < 7`" anywhere, however obvious it looks in context. The tunable
constants live in `lib/domain/constants.ts`.

### Observations are append-only

No updates. No hard deletes. A retraction is a soft-delete, and because the
derived status reads the latest non-deleted observation, retracting the newest
one revives the previous answer — that is the mechanism, and it only works if
nothing else mutates rows.

Confirmations are the one editable record: the server upserts on
(observation, user), so only the last tap can apply.

A related trap the codebase has already hit: an `observed_at` older than the
7-day window is **refused, not clamped**. A queued observation can sit on a
phone for days, and silently redating it to the floor would publish a stale
reading as a fresh one. When in doubt, refuse and say why.

### Exact vocabulary

`flowing`, `low_flow`, `dripping`, `dry`. `unknown` is derived and never
stored as an observation status. Same words in the database, the API, the code
and the UI — see the [Domain Cheat Sheet](Domain-Cheat-Sheet).

### No free text from users

Observation tags are a **closed vocabulary**: `hard_to_find`, `hard_to_fill`,
`out_of_order`, `cloudy_water`. Free-text comments existed and were removed.

The admission test for a new tag is strict: **a tag exists only if a reader
would act differently for it.** Tags are exception reports — no tag means an
ordinary source, which is what keeps the happy path at zero extra taps. Tags
are also descriptive only: they never affect status or confidence.

A closed list means nothing needs moderating and nothing needs editing, and
every label lives in the message catalog like any other string.

### Honesty about uncertainty

Never present stale or unconfirmed data as fresh truth. Always show *when* a
source was last observed alongside *what* it said. `unknown` is a first-class,
honest answer, not an empty state to be papered over. Copy should help assess
risk and must never guarantee water — and the app never certifies potability.

### Tap budgets

A tired hiker with cold fingers and 8% battery is the design target. Reading a
source's status: ≤ 2 taps. Filing an observation: ≤ 3 taps for the happy path.
Confirming the latest one: ≤ 2. A change that adds a tap to the report flow
needs to buy something substantial.

## Code conventions

**All user-facing strings live in the catalog.** French-first, in
[`lib/i18n/fr.ts`](https://github.com/thmslhst/sourcesduvercors/blob/main/lib/i18n/fr.ts).
No literal user-visible text in components, ever — including `aria-label`s and
error messages. There is no i18n library yet and that is deliberate; the
library question gets revisited when English is actually added.

**Raw SQL is confined.** PostGIS queries live in the dedicated query module
under `lib/db`, not scattered through route handlers.

**Test the algorithm, not the framework.** Unit tests cover the derivation
logic — the one thing that genuinely matters — plus integration tests for API
routes and the offline Playwright scenario. New domain rules arrive with tests
that pin them.

**Comments explain why.** The existing ones are unusually good at recording
the reasoning and the rejected alternative; match that. A comment restating
what the line does is noise.

## Commit messages

The convention here is distinctive and worth matching. Messages are
**imperative, sentence case, no prefix, and describe the change in behaviour
rather than the mechanics**:

```
Let an author retract their own observation
Refuse an observation older than the window instead of redating it
Stop deleting the contributions a failed sync could not send
Replace observation comments with a closed tag vocabulary
```

Not `feat:`, not `fix(sheet):`, not "Updated ObservationForm.tsx". A good
message says what the app now does differently, and the best ones name the
alternative they rejected. When a change alters a documented rule, update the
relevant root document **in the same commit** — the docs are treated as part
of the code.

## Pull requests

CI runs `typecheck`, `lint` and `test` on every push and pull request. Run
them locally first; they are fast and there is no reason to discover a lint
error from a CI badge.

Mention in the description what the change does offline, and which document
you updated if you changed a rule. If a change touches the confidence
derivation, say explicitly how you kept the view and the TypeScript function
in agreement.

## Before you propose reversing something

A lot of the obvious ideas here have been tried, argued and written down —
free-text comments, a dispute reaction, a sixth status colour, gating the
report form behind sign-in. They were removed or refused for stated reasons.
Read [Settled Decisions](Settled-Decisions) first. Reopening one is entirely
fair, but the argument has to engage with why it was closed.
