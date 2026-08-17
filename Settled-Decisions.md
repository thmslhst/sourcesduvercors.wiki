# Settled Decisions

Things that look like obvious improvements and have already been argued,
tried, or deliberately refused. None of these is closed forever — but
reopening one means engaging with the reason it was closed.

Each entry links to where the full reasoning lives.

---

## "Add a free-text comment to observations"

**Removed in July 2026, replaced by a closed tag vocabulary.**

A four-value status can't say *why*: for a fountain or a cistern, a dry reading
may mean a broken tap rather than a dry spring, and a source can flow perfectly
while being impossible to fill a bottle from. That is real, and it is what the
tags answer.

Free text answered it too, but it brought moderation, editing, translation and
an unbounded reading cost for a hiker with 8% battery. The closed list needs
none of those, and every label lives in the message catalog like any other
string. New tags are possible — the admission test is that **a reader must act
differently for it**.

Two omissions follow from that test and are deliberate: *terrain difficulty*
(a routing statement, which belongs to the navigation app the hiker already
carries) and *pin accuracy* (a maintenance report filed into a product with no
maintenance path — the app can't move a pin, and whoever reports it has already
found the source). Both are absorbed by `hard_to_find`.

→ [DOMAIN.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DOMAIN.md) § Observation

---

## "Let people flag a source as out of date"

**The `dispute` reaction shipped in Phase 2 and was retired in August 2026.**

Three reasons, in order of weight:

1. **It was a weaker version of an act the app already asks for.** Whoever can
   tell that a source has changed is standing at it — a fresh observation says
   what is actually there, instead of only that the old answer is wrong.
2. **It was the one trust signal that did not survive offline.** The map
   snapshot never carried dispute counts, so a disputed source kept showing its
   cached, higher confidence to a hiker with no network — exactly when the
   warning mattered most.
3. **It was the only reason "one derivation" was not literally true.** Because
   the client couldn't see disputes, it approximated the rule with an age cap.
   Age and confirmations are both in the snapshot, so server and offline client
   now run the same function.

Knowingly given up: a dispute was the only *remote* negative signal. Existing
dispute rows stay in the database as historical record but count toward
nothing.

→ [DOMAIN.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DOMAIN.md) § Confirmation

---

## "Give decayed sources their own colour"

**Considered and deferred in August 2026. Brown was the candidate.**

A source reads `unknown` for two different reasons — nobody ever reported it,
or somebody did and the reading aged out — and those are genuinely worth
telling apart. A new colour is still the wrong instrument:

- **Hue is the status axis.** What the water is doing and how much we know are
  two axes this project keeps apart, and only the first is a colour. "Decayed"
  describes the record, not the spring, and is already carried by `confidence`.
- **Brown reads as bad water.** It sits perceptually between `dripping` orange
  and `dry` red, so a source that may well be flowing gets filed at a glance
  under "don't count on it" — the one misreading direction the honesty
  principle can't tolerate, because it sends hikers *past usable water*.

If the distinction is wanted on the map later it belongs on a channel other
than hue — fill vs. outline on the same gray — so it composes with the status
scale instead of competing with it. In the detail sheet the distinction is
already made in words.

→ [DOMAIN.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DOMAIN.md) § No sixth color for decay

---

## "Require sign-in before showing the report form"

**Reversed in August 2026: auth gates the flush, not the capture.**

Magic-link sign-in needs a network and an inbox, so it cannot happen in the
field. Gating capture on a session bought nothing — the API's 401 is the entire
defence and does not move — while leaving a signed-out hiker offline with no
path to contribute at all. The report form is now the default view of the sheet
for everyone, and connectivity deliberately does not change what the sheet
offers.

Also rejected along the way: **Better Auth's `anonymous` plugin** for
provisioning a device identity. `POST /sign-in/anonymous` has no
proof-of-human whatsoever, so it would remove the one anti-abuse property the
app has — and it still wouldn't close the hole, since sign-out, session expiry
and iOS PWA storage eviction all survive it.

→ [ARCHITECTURE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ARCHITECTURE.md) § Write path offline

---

## "Drop contributions the server refuses"

**Changed in August 2026: a flush never deletes a contribution.**

A terminal 4xx used to remove the item and report the loss in a banner whose
only control was "Ignorer" — the hiker was told about a loss after the fact,
with no way to inspect or act on it, and a queue built over a whole hike could
go in one tap.

Refused items are now kept, stamped with why they bounced, skipped by later
flushes (so they neither wedge the queue nor re-hammer the server), and listed
with what they said, where, when and why. Only the hiker removes one. Retry is
offered exactly where retrying could honestly change the answer, and withheld
where the refusal is settled fact.

→ [ARCHITECTURE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ARCHITECTURE.md) § Write path offline

---

## "Use Background Sync for the outbox"

**Rejected: replay is client-side only.**

Triggered on `online`, on window focus/visibility, and on a slow interval.
iOS has no Background Sync at all, so the focus path had to exist anyway — and
one code path beats two.

→ [ARCHITECTURE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ARCHITECTURE.md) § Write path offline

---

## "Use Workbox / next-pwa instead of a hand-rolled service worker"

**Rejected.** The service worker is plain JavaScript in `public/sw.js`.

Next hashes chunk URLs, so the install step discovers app-shell assets by
parsing the served HTML rather than a build-time manifest. The downloaded
PMTiles archive lives whole in Cache Storage under an intentionally
**unversioned** name, because a service-worker update must never discard a
40 MB download — and the SW answers MapLibre's Range requests by slicing it.
That is a specific set of requirements, not a generic caching problem.

→ [ARCHITECTURE.md](https://github.com/thmslhst/sourcesduvercors/blob/main/ARCHITECTURE.md) § Cross-cutting decisions

---

## "Import OSM's water-quality tags"

**Rejected. Nothing OSM says about the water itself is imported** — not
`description`, `note`, `seasonal`, `intermittent`, nor the `drinking_water=*`
family.

OSM tells us *where* a source is; whether it can be trusted today is answered
by hikers' observations and by nothing else. Mixing in undated, unattributed
claims would leave a reader unable to tell which part of the card the app
stands behind. Those tags remain available upstream for anyone who wants them.

→ [DATA_SOURCES.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DATA_SOURCES.md)

---

## "Build a native app"

**Rejected: PWA, one codebase, no app-store friction.**

Accepted trade-offs, openly: iOS PWA storage-eviction quirks, and no reliable
Background Sync on iOS. Mitigation is syncing on app focus and warning users
not to delete the installed app.

---

## "Support other massifs"

**Post-MVP, and the blocker is not code.** The schema is already
region-agnostic. Depth in one massif beats breadth across many, and what
another range actually needs is a community of observers — product and
community effort stay on the Vercors until the MVP proves itself.

→ [PRODUCT_PRINCIPLES.md](https://github.com/thmslhst/sourcesduvercors/blob/main/PRODUCT_PRINCIPLES.md) § 9

---

## "Add routing / GPX / weather"

**Explicit non-goals.** Hikers keep their navigation app; this one answers the
question that app can't. Route analysis ("14 km without confirmed water") sits
in the post-MVP backlog precisely because it brushes against this line, and is
flagged there as needing care.

→ [PROJECT.md](https://github.com/thmslhst/sourcesduvercors/blob/main/PROJECT.md) § Non Goals
