# Domain Cheat Sheet

A quick reference for the vocabulary and the rules.
[DOMAIN.md](https://github.com/thmslhst/sourcesduvercors/blob/main/DOMAIN.md)
is the source of truth and explains the reasoning behind every line below.

## Status scale

Exactly these five values, everywhere — database, API, code, UI.

| Status | Meaning for a hiker | Map colour |
|---|---|---|
| `flowing` | Flowing well — refill with confidence | Blue |
| `low_flow` | Weak but usable — refill possible, allow time | Teal/green |
| `dripping` | Barely dripping — emergency only, very slow | Orange |
| `dry` | No water | Red |
| `unknown` | No recent observation | Gray |

`unknown` is **derived, never stored**. It is the state of a source with no
usable observation — either nobody ever reported it, or the last reading has
aged out.

## Confidence

Answers *"how much should I trust the displayed status?"* Derived from two
inputs and nothing else: `age` (days since the latest observation) and
`confirmations` (count on that observation).

| Confidence | Rule |
|---|---|
| **High** | age ≤ 7 days **and** confirmations ≥ 1 |
| **Medium** | age ≤ 7 days |
| **Low** | age ≤ 60 days |
| **Unknown** | nothing in the last 60 days |

Read aloud: **high** = seen this week and corroborated, **medium** = seen this
week, **low** = older than a week, **unknown** = nothing in two months.

Three properties worth holding onto:

- Rules evaluate **top to bottom, first match wins**. An unconfirmed
  observation is therefore Medium at best, from the moment it is posted.
- Confidence is **monotonic in age** — for fixed inputs it only ever falls.
  That is precisely what lets the offline client re-run the rule against its
  own clock without a source ever appearing to *regain* trust.
- The UI always shows the underlying facts next to the label: *"flowing well —
  observed 3 days ago, confirmed by 2 hikers."*

Known limitation, documented rather than solved: **seasonality is ignored.** A
March "flowing" says little about August. The windows may become season-aware
later.

## Source types

Mapped from OSM tags on import.

| Type | Meaning | Typical OSM tagging |
|---|---|---|
| `spring` | Natural spring | `natural=spring` |
| `fountain` | Village fountain or trough | `amenity=fountain`, `man_made=water_tap` |
| `drinking_water` | Tap or maintained potable point | `amenity=drinking_water` |
| `cistern` | Rainwater cistern / *citerne* | `man_made=water_tank` |
| `stream` | Reliable stream crossing worth mapping | curated, never bulk-imported |
| `other` | Anything else worth knowing about | — |

A source carries a location, a name when known, and an elevation. **It carries
no free text.** Everything about the water comes from observations.

**Potability is not a status.** Whether water is treated is a property of the
source; *flow* is what observations track. The app never certifies potability.

## Observation tags

A closed vocabulary, listed in the order a hiker meets the source — find it,
fill it, then judge it.

| Tag | FR label | What the reader does about it |
|---|---|---|
| `hard_to_find` | Difficile à trouver | Budget time, look around |
| `hard_to_fill` | Difficile à remplir | Bring a cup; don't plan a 3 L refill |
| `out_of_order` | Hors service | Don't count on it at all |
| `cloudy_water` | Eau trouble | Filter, treat, or skip |

`hard_to_fill` means **geometry, not slowness** — no spout, no clearance, a
seep with nothing to hold a bottle under. Slowness is what `low_flow` and
`dripping` already say.

Tags never affect status or confidence. Trust comes from age and confirmations
and nothing else.

## Reactions

**Confirmation is the only reaction.** A lightweight "+1" on a recent
observation: *"I was there, it's still like this."* It is the cheapest useful
contribution and the only thing that can lift a source to high confidence, so
it gets the promoted slot in the sheet — offered while it could still change
the derived confidence.

**Re-observing.** Past the freshness window, the same prompt switches to asking
for the reading again: *"C'est toujours le cas"* files a **new observation**
carrying the old status, dated now. Never an edit, never a redating. It lands
at `medium` (no confirmations yet), so it can only raise trust from `low` —
which is why it is offered only past the window. Tags are not carried over.
Past 60 days the prompt disappears entirely.

## Users and trust

- **Reading requires no account.**
- **Contributing requires an account for the write to be *recorded*, not to be
  *captured*.** Magic-link sign-in needs a network and a mail round-trip, so it
  is impossible in the field. Capture is unauthenticated and local; the outbox
  holds the observation until a sign-in claims it, and the API's 401 enforces
  attribution exactly as before. Nothing reaches the database unattributed.
- **A queued contribution must be claimed within 7 days** — the `observed_at`
  window. Past that the server refuses it rather than redating it. An
  unclaimed observation is lost, which is the honest outcome: nobody can vouch
  for when it was taken.
- **No public identity at all.** An account is an email address and nothing
  else. Observations are attributed internally but never published under a
  name; corroboration is credited in aggregate ("confirmé par 2 randonneurs").
  A stable pseudonym on timestamped, geolocated observations is a movement
  trace.
- **Account deletion means anonymisation.** The email is overwritten and
  sessions dropped; observations stay on the map under an opaque id. Hard
  deletion is not offered — append-only data and other people's reactions
  depend on those rows.
- No reputation, badges or levels. Moderation is an admin soft-delete flag and
  nothing fancier.

## FR ⇄ EN glossary

| French | English | Code identifier |
|---|---|---|
| source | spring / water source | `spring` / `water_source` |
| fontaine | fountain | `fountain` |
| citerne | cistern | `cistern` |
| captage | water catchment | — |
| débit | flow | `flow` |
| en eau / coule bien | flowing well | `flowing` |
| faible débit | low flow | `low_flow` |
| goutte-à-goutte | dripping | `dripping` |
| à sec / tarie | dry | `dry` |
| observation / relevé | observation | `observation` |
| confirmation | confirmation | `confirmation` |
