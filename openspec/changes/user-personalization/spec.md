# Spec: personalization

**Change**: user-personalization
**Date**: 2026-07-12
**Status**: draft
**Depends on**: proposal.md

New capability — no prior personalization spec exists. Full spec, not a delta.

---

## Requirements

### REQ-01 — Persona-seeded affinity profile

The system MUST maintain an in-memory affinity profile keyed by facet:
`audienceType`, `amenities` (`amenity:*`), `lodgingType` (`@type`), `priceRange`.
Weights are in `[-1, +1]`.

- Selecting a persona MUST seed the profile from a fixture (`personas.js`).
- `audienceType` weights MUST be set only by the persona and MUST NOT change from clicks (pinned axis).
- The `baseline` persona MUST have all four facets at weight `0`.

### REQ-02 — Click-based weight learning

Clicking a result card MUST update, for that item's `amenities`, `lodgingType`, and
`priceRange` values only (never `audienceType`): `w ← clamp(w + LEARNING_RATE, -1, +1)`,
`LEARNING_RATE = 0.15`.

- No time decay. No negative learning from non-clicks.
- Weights MUST persist only for the current in-memory session (see REQ-07).

### REQ-03 — Bounded, additive personalized score

The system MUST compute, for every result item:

```
affinity(item)      = clamp(Σ_facet W_facet · mean(profile[facet][item's values]), -1, +1)
personalizedScore    = item.score + BOOST_MAX · affinity(item)
```

`BOOST_MAX` MUST be exported as a single named constant (default `8`), easily changed to
observe sensitivity without a re-query.

- **Invariant**: `personalizedScore` MUST NOT differ from `item.score` by more than `BOOST_MAX`
  in either direction, for any persona and any accumulated click history.
- **Corollary (safety property)**: if two items' raw scores differ by more than `2 · BOOST_MAX`,
  the lower-scored item MUST NEVER outrank the higher-scored one, regardless of persona or
  click history.

### REQ-04 — Persona switch re-ranks without re-querying

The personalized order MUST be a derived value computed client-side over the existing result
set. Switching the active persona MUST re-sort the current results with **zero** additional
network requests.

### REQ-05 — Baseline is a control group

With the `baseline` persona active and no clicks recorded, the personalized order MUST be
byte-identical to NLWeb's raw score order for the same result set.

### REQ-06 — Persona switcher UI and explainability

The UI MUST provide a single panel containing:
- A persona switcher.
- Animated reordering of result cards on persona switch or click-driven re-rank.
- A per-card displacement badge (`↑N`, `↓N`, `=`) computed against the `baseline` order.
- A "why" chip on any displaced card naming the boost magnitude and top contributing
  facet value(s) (e.g. `+6 · familias · minibar`).

### REQ-07 — No persistence; explicit reset

The profile (active persona + learned weights) MUST exist only in memory. It MUST NOT be
written to `localStorage`, `sessionStorage`, or cookies, and MUST NOT survive a page reload.
The UI MUST provide a control that resets learned (clicked) weights to the seeded persona
values without a reload.

---

## Scenarios

Fixture: Cancún result set (`travels.jsonl`, verified).

| Lodging | `@type` | `priceRange` | `audienceType` | minibar |
|---|---|---|---|---|
| Hostal Mayan Roots | Hostel | € | viajeros solos, grupos de amigos | no |
| Motel Aeropuerto | Motel | € | pernocta en carretera, negocios | no |
| Grand Reef Hotel | Hotel | €€€ | parejas, familias | yes |
| Cancún Family Suites Resort | Resort | €€€ | familias | yes |
| Riviera Adults-Only Resort | Resort | €€€€ | parejas | yes |

### SC-01 — Baseline reproduces raw order (REQ-05)
**Given** the `baseline` persona is active and no clicks have been made
**When** the Cancún result set is displayed
**Then** the rendered order is byte-identical to NLWeb's raw score order

### SC-02 — young+single (REQ-01, REQ-03)
**Given** the `young-solo` persona is active
**When** the Cancún result set is displayed
**Then** Hostal Mayan Roots rises relative to baseline
**And** Cancún Family Suites Resort sinks relative to baseline

### SC-03 — young+couple (REQ-01, REQ-03)
**Given** the `young-couple` persona is active
**When** the Cancún result set is displayed
**Then** Riviera Adults-Only Resort rises relative to baseline
**And** Motel Aeropuerto sinks relative to baseline

### SC-04 — adult+kids (REQ-01, REQ-03)
**Given** the `adult-with-kids` persona is active
**When** the Cancún result set is displayed
**Then** Cancún Family Suites Resort rises relative to baseline
**And** Riviera Adults-Only Resort sinks relative to baseline

### SC-05 — business (REQ-01, REQ-03)
**Given** the `business` persona is active
**When** the Cancún result set is displayed
**Then** Motel Aeropuerto rises relative to baseline
**And** Riviera Adults-Only Resort sinks relative to baseline

### SC-06 — Click learning generalizes to a non-clicked item (REQ-02)
**Given** any persona is active and no `amenity:minibar` weight has been seeded
**When** the user clicks Grand Reef Hotel, then clicks Cancún Family Suites Resort
(both carry `amenity:minibar`)
**Then** Riviera Adults-Only Resort (carries `amenity:minibar`, never clicked) rises
**And** Hostal Mayan Roots (no minibar) sinks

### SC-07 — Bounded-boost guarantee (REQ-03)
**Given** an item A with base score 85 and an item B with base score 62
**When** any persona is active with any accumulated click history
**Then** item B's `personalizedScore` never exceeds item A's `personalizedScore`

### SC-08 — Instant, re-query-free persona switch (REQ-04)
**Given** a result set is already rendered on screen
**When** the user switches the active persona
**Then** the card order re-sorts within the same render pass
**And** zero network requests are issued

---

## Non-requirements (out of scope)

- Qdrant retrieval-time personalization — the re-rank only reorders items the server already
  returned; it can never surface an item retrieval or ranking dropped. NLWeb returns at most
  ~10 items above `min_score: 51` (`baseHandler.py:106,109`) and early-sends items scoring
  above 59 (`ranking.py:247`). If persona differences look subtle on a query, that is evidence
  for a future retrieval-time follow-up, not a defect in this slice.
- Fixing the ranking-timeout debt (`ranking.py:227`, inherits the 8s default from `llm.py:161`).
- Real authentication, user database, OAuth, cross-device or server-side profile.
- Persisted or time-decaying weights.
- Any change to `backend/scripts/ingest.sh` — it hardcodes a stale furniture catalog and
  overwrites the live lodging index if run. Do not run it.

**Experimental-design note**: acceptance test queries MUST be persona-neutral
(e.g. "alojamiento en Cancún", "dónde dormir en Cancún"). Do NOT use "hoteles en Cancún" —
the word "hoteles" causes the semantic ranker to penalize the Hostel and Motel before
personalization applies, confounding the ranker's behavior with the personalization's.
