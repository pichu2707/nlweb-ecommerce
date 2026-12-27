# Design — user-personalization

A pure, dependency-free scoring module (`frontend/src/personalization/`) computes a bounded additive boost per result. A single existing Solid memo (`ResultsGrid.jsx:6`) becomes the re-rank, so switching persona re-sorts the *same* result set with zero network calls. `search.js` gains exactly one new line of extraction (`audienceTypes`) and one repurposed line (freeze the baseline order). Everything else is new files.

**The architecture is settled** (proposal D1–D6). This document specifies the implementation: module boundaries, data shapes, the weight numbers and their arithmetic proof against the Cancún fixture, the Solid wiring, and the two implementation traps that will silently break the demo if missed.

---

## Quick path

1. `personalization/` — pure module: constants, personas, affinity, rerank. No Solid import. Node-testable with zero dependencies.
2. `stores/profile.js` — the only reactive file: `activePersonaId` signal + `learned` signal + `activeProfile()` memo.
3. `stores/search.js` — extract `audienceTypes` in `normalizeItem`; freeze `baselineOrder` at stream end; `filteredAndSorted()` decorates via the pure module and keeps ONE sort path.
4. `ResultsGrid.jsx:6` — the existing `createMemo` now reads `activeProfile()`. That *is* the derived re-rank. No new memo.
5. `PersonaPanel.jsx` + `TravelCard.jsx` — switcher, live `BOOST_MAX` slider, displacement badge, why chip, interest button.

---

## 1. Module boundaries

### The problem

`search.js` is 176 lines and already owns five concerns: network, SSE parsing, schema normalization, conversation history, and filter/sort. Adding scoring policy would make it six, and would make the boost arithmetic untestable without booting Solid and faking an SSE stream. An invariant you cannot execute is a comment.

### The split

```
frontend/src/
  personalization/            ← PURE. Zero framework imports. Zero DOM.
    constants.js               BOOST_MAX, FACET_WEIGHTS, CLICK_LEARNING_RATE
    personas.js                PERSONAS (baseline + 6 seeds)
    affinity.js                affinity(item, profile) -> {score, contributions}
    rerank.js                  scoreAll / sortItems / withDisplacement / applyClick
    flip.js                    FLIP animation helper (DOM-only, no state)
  stores/
    profile.js                 ← the ONLY reactive personalization file
    search.js                  ← edited: +audienceTypes, +baselineOrder, sort composition
  components/
    PersonaPanel.jsx           ← new
    ComparePanel.jsx           ← new
    ResultsGrid.jsx            ← edited: mount panel, pass decorations
    TravelCard.jsx             ← edited: interest button, delta badge, why chip
```

### Dependency direction (a DAG, enforced by review)

```
search.js ──▶ profile.js ──▶ personalization/*
                                  │
                                  └──▶ (nothing)
```

`personalization/*` imports **nothing** from the app. `profile.js` never imports `search.js` — `recordClick(item)` takes the item as an argument, so there is no back-edge and no cycle.

### Why the boundary is exactly here

| Concern | Owner | Why |
|---|---|---|
| Transport, SSE, schema shape | `search.js` | Already there. Not our business. |
| Scoring policy (weights, boost, learning) | `personalization/` | Pure input→output. The invariant lives here, so the test lives here. |
| Reactive state (which persona, what was clicked) | `stores/profile.js` | Solid signals belong in exactly one place. |
| Rendering, animation | `components/` | DOM side-effects only. |

They meet at **one contract**: the normalized item shape produced by `normalizeItem`. That is the entire coupling surface.

### Test runner — recommendation: **yes, add `node --test`. Zero dependencies.**

The frontend has no test runner today (`package.json`: `dev`/`build`/`preview`; runtime deps: `solid-js` only). This change is the case where that stops being acceptable, for one reason:

> The whole architecture rests on a mathematical claim — *"no item moves more than ±8 points; a raw 62 can never overtake a raw 85."* That claim is either executed on every commit or it is decoration.

And the acceptance matrix (5 personas × 5 Cancún items) is **literally a parameterized test table**. It is already written; it just needs a runner.

The purity boundary is what makes this free. `affinity.js`, `rerank.js`, `personas.js`, `constants.js` are plain ESM — no JSX, no Solid, no DOM. Node ≥18 runs them directly:

```json
"scripts": { "test": "node --test src/personalization/" }
```

**Zero new dependencies.** If the boundary had been drawn anywhere else, this would have cost a JSDOM + a Solid test transform + a config file. That is the test for whether a boundary is in the right place.

Upgrade path if component tests are ever wanted: swap in `vitest` (one devDep, reuses the existing Vite config). Not now.

**Four tests, mapped to the four claims:**

| Test | Claim it defends |
|---|---|
| `baseline` persona ⇒ every boost is exactly `0` ⇒ order is byte-identical to raw-score-desc | D3 control / SC-3 determinism |
| Acceptance matrix: 4 personas × Cancún fixture ⇒ asserted rise/sink | SC-1 personas differ |
| Property test: 1000 random profiles ⇒ `abs(boost) <= BOOST_MAX` and no raw gap `>= 2*BOOST_MAX` ever inverts | SC-2 semantics never overturned |
| Two clicks on minibar items ⇒ unclicked Riviera boost `>` Hostal boost | SC-4 learning works |

---

## 2. Profile data structure

### Shapes

```js
/** A weight is a number in [-1, +1]. 0 means NO OPINION (see §3, abstention rule). */
// type Weight = number

/** Sparse map from a controlled-vocabulary value to a Weight. Absent key === 0. */
// type Facet = Record<string, Weight>

/** The scoring input. Four facets. Nothing else. */
// type Profile = {
//   audienceType: Facet,   // 7 values.  PINNED — seeded by persona, never mutated by clicks.
//   amenities:    Facet,   // 29 propertyIDs (`amenity:*`). LEARNED ONLY — never seeded.
//   lodgingType:  Facet,   // 6 @type subtypes. Seeded AND learned.
//   priceRange:   Facet,   // 4 buckets (€ … €€€€). Seeded AND learned.
// }

/** A persona is a frozen seed. It has no amenities key — that is the point. */
// type Persona = {
//   id: string, label: string, emoji: string,
//   seed: { audienceType: Facet, lodgingType: Facet, priceRange: Facet }
// }

/** What clicks write. Only the three learnable facets exist here. */
// type Learned = { amenities: Facet, lodgingType: Facet, priceRange: Facet }
```

### Composition

```js
activeProfile() = {
  audienceType: persona.seed.audienceType,                      // PINNED — learned never touches it
  amenities:    learned.amenities,                              // seed is structurally absent
  lodgingType:  merge(persona.seed.lodgingType, learned.lodgingType),
  priceRange:   merge(persona.seed.priceRange,  learned.priceRange),
}
// merge(a, b) = clamp(a[k] + b[k], -1, +1) over the union of keys
```

### Two decisions encoded in the shape itself

**`audienceType` is pinned by construction, not by convention.** `applyClick()` physically cannot write to it because `Learned` has no `audienceType` key. The persona identity is the experiment's independent variable; if a click could drift it, the A/B has no control. Make the type system (such as it is in plain JS) refuse the mistake rather than trusting a reviewer to catch it.

**Personas seed no amenities.** Every persona starts with `amenities: {}`. Therefore, before the first click, the amenity term contributes **exactly 0 for every item, under every persona**. Click learning is the *only* thing that can move that axis. That is what makes the minibar demo unambiguous: nothing else could have caused it.

---

## 3. The boost function

### Formula

```js
personalizedScore(item) = item.score + BOOST_MAX * clamp(affinity(item, profile), -1, +1)

affinity(item, profile) = Σ_f  W_f * mean_f(item, profile)

mean_f = mean of profile[f][v] over the item's values v in facet f
         WHERE profile[f][v] !== 0        ← abstention rule
         0 if the item has no opinionated value in facet f
```

### The abstention rule (`0` means *no opinion*, not *dislike*)

A zero weight is averaged **out**, not averaged **in**. Averaging an unknown amenity in as a literal `0` conflates ignorance with indifference and punishes items for having *more* tags.

Concretely: Riviera Adults-Only has 4 amenities, of which the profile has learned about 2 (`pool`, `minibar`). Naive mean divides by 4 and halves the signal. Abstention divides by 2 and preserves it. This is not a tweak — it is what makes the click demo work at all (see §3.4: `+1.84` vs `+1.12` on the same click history).

The rule is applied uniformly to all four facets. On `audienceType`/`lodgingType`/`priceRange` it collapses to the plain mean, because a persona seeds *every* value of those dense vocabularies. It only bites on `amenities` — a 29-key axis with a sparse learned profile. One rule, no special cases.

`mean` and not `sum`: with `sum`, a lodging with ten weakly-liked tags beats one with a single strongly-liked tag. That is "most tags wins", which is not personalization.

### Facet weights `W`

| Facet | `W` | Point budget (`W × BOOST_MAX`) |
|---|---|---|
| `audienceType` | **0.40** | ±3.2 |
| `amenities` | **0.35** | ±2.8 |
| `lodgingType` | **0.15** | ±1.2 |
| `priceRange` | **0.10** | ±0.8 |
| **Σ** | **1.00** | **±8.0 = BOOST_MAX** |

`Σ W = 1` is load-bearing, not cosmetic. Because each `mean_f ∈ [-1,1]` and the weights are a convex combination, `affinity ∈ [-1,1]` **by construction**. The `clamp` is a second, independent guarantee that survives someone editing the weights badly. Belt and braces.

It also means **the weights ARE the point budget** — you can read the maximum influence of each axis straight off the table. Tuning stays legible.

#### Defending each number

**`audienceType = 0.40` (highest).** It is the only axis that is a *direct, curated statement of who this lodging is for*. Seven values, hand-authored in commit `9d14503`, no leakage. It is also the experiment's independent variable: the persona seeds it and it is pinned. If it does not dominate, the experiment has no statistical power and the whole change answers nothing.

**`amenities = 0.35` (a close second — deliberately).** Twenty-nine keys, the highest-cardinality axis, and the **only** one populated by behavior. It is set *just below* audience so that a saturated learned signal can very nearly cancel a persona prior. That is the "your clicks contradict your stated persona" case, and it must be *expressible* — a personalization system where behavior can never argue with the profile is a filter, not a model. It is also only a *valid* signal because of commit `65f1f61`: before it, `amenity:minibar` was a perfect function of `@type ∈ (Hotel,Resort) AND priceRange ∈ (€€€,€€€€)` — target leakage. "Boost minibar" would have meant "boost expensive hotels".

**`lodgingType = 0.15` (coarse prior, not evidence).** Six values, and heavily correlated with *both* other seeded axes (Resort ⇒ expensive ⇒ parejas/familias). Weighting it higher double-counts what audience and price already say. Its coarseness is visible in the arithmetic below: for `family-kids`, `Resort +0.7` pulls the adults-only Riviera **up** by `+0.84` points, because the axis cannot tell a kids resort from an adults-only one. At `W=0.15` that error is capped at ±1.2 and is comfortably overruled by the audience term. At `W=0.30` it would start winning arguments it has no business winning.

**`priceRange = 0.10` (lowest).** Four ordinal buckets, the most confounded axis in the catalog (price proxies type, which proxies audience), and the axis the user *already controls explicitly* — both via the query ("económico") and via the existing `sortBy` dropdown (`SearchBar.jsx:98-103`). Overweighting it collapses personalization into "cheap vs expensive", which is a filter that already exists. `±0.8` points is the right size of voice for a signal that is mostly redundant.

### Constants — one module, all tunable

```js
// personalization/constants.js
export const BOOST_MAX = 8            // ← the owner's live-tunable knob. Also bound to a UI slider.
export const CLICK_LEARNING_RATE = 0.34
export const FACET_WEIGHTS = { audienceType: 0.40, amenities: 0.35, lodgingType: 0.15, priceRange: 0.10 }
export const WEIGHT_MIN = -1
export const WEIGHT_MAX = 1
```

`BOOST_MAX` is read once at scoring time and is also exposed as a signal (`boostMax()` in `profile.js`, default `BOOST_MAX`) bound to a slider in `PersonaPanel`. Dragging it re-sorts instantly with **no re-query** — that is a direct consequence of the derived architecture and the single most persuasive thing to do on stage.

`CLICK_LEARNING_RATE` gets the same treatment (slider). Reason in §3.4.

### The safety invariant — proved, not asserted

`affinity ∈ [-1, 1]` ⇒ `boost ∈ [-BOOST_MAX, +BOOST_MAX]` ⇒ the maximum possible displacement between any two items is `2 × BOOST_MAX = 16`.

> Item **X** overtakes item **Y** **iff** `score_Y − score_X < BOOST_MAX × (affinity_X − affinity_Y) ≤ 16`.
>
> **Therefore any raw score gap ≥ 16 is unbreakable, for every persona and every click history.**

Required case: `85 − 62 = 23 ≥ 16`. ✅ **A raw 62 can never overtake a raw 85.** Not by tuning, not by clicking, not by combining.

This is what makes the whole thing defensible: the persona decides *which of several relevant lodgings you see first*. It never makes an irrelevant lodging relevant.

---

### 3.1 Persona seeds

**`audienceType`** (pinned; catalog values are Spanish data literals, quoted verbatim):

| persona | `parejas` | `familias` | `viajeros solos` | `grupos de amigos` | `aventura` | `negocios` | `pernocta en carretera` |
|---|---|---|---|---|---|---|---|
| `baseline` | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| `young-single` | -0.5 | **-1.0** | **+1.0** | +0.7 | +0.5 | -0.6 | -0.3 |
| `young-couple` | **+1.0** | -0.9 | -0.2 | +0.1 | +0.4 | -0.5 | -0.8 |
| `family-kids` | -0.5 | **+1.0** | -0.5 | -0.7 | -0.3 | -0.8 | -1.0 |
| `business` | -0.6 | -1.0 | +0.2 | -0.9 | -0.8 | **+1.0** | +0.5 |
| `road-trip` | -0.2 | 0.0 | +0.4 | +0.2 | +0.5 | +0.3 | **+1.0** |
| `adventure-group` | -0.3 | -0.6 | +0.5 | **+1.0** | **+1.0** | -0.7 | +0.2 |

**`lodgingType`** (seeded and learned):

| persona | `Hotel` | `Motel` | `Hostel` | `Resort` | `Campground` | `BedAndBreakfast` |
|---|---|---|---|---|---|---|
| `baseline` | 0 | 0 | 0 | 0 | 0 | 0 |
| `young-single` | -0.3 | 0.0 | +0.8 | -0.7 | +0.5 | 0.0 |
| `young-couple` | +0.3 | -1.0 | -0.3 | +0.6 | -0.2 | +0.5 |
| `family-kids` | +0.5 | -1.0 | -1.0 | +0.7 | -0.3 | +0.1 |
| `business` | +0.7 | +0.3 | -0.9 | -0.6 | -1.0 | -0.2 |
| `road-trip` | +0.1 | +1.0 | +0.2 | -0.6 | +0.3 | 0.0 |
| `adventure-group` | -0.2 | +0.1 | +0.9 | -0.4 | +0.8 | 0.0 |

**`priceRange`** (seeded and learned):

| persona | `€` | `€€` | `€€€` | `€€€€` |
|---|---|---|---|---|
| `baseline` | 0 | 0 | 0 | 0 |
| `young-single` | +1.0 | +0.5 | -0.6 | -1.0 |
| `young-couple` | -0.5 | +0.2 | +0.6 | +0.6 |
| `family-kids` | -0.3 | +0.7 | +0.5 | -0.6 |
| `business` | 0.0 | +0.5 | +0.6 | -0.4 |
| `road-trip` | +1.0 | +0.3 | -0.6 | -1.0 |
| `adventure-group` | +1.0 | +0.4 | -0.5 | -1.0 |

Note `business` prices `€` at **0.0**, not negative: a business traveller does not punish *cheap*, they punish *expensive* (policy caps). This is exactly why the Motel Aeropuerto can win for them.

---

### 3.2 The Cancún fixture (verified against `backend/data/catalog/travels.jsonl`)

| # | Item | line | `@type` | `priceRange` | `audienceType` | `amenity:*` propertyIDs |
|---|---|---|---|---|---|---|
| **A** | Hostal Mayan Roots Cancún | 2 | Hostel | € | `viajeros solos`, `grupos de amigos` | breakfast, activities |
| **B** | Motel Aeropuerto Cancún | 68 | Motel | € | `pernocta en carretera`, `negocios` | parking, 24h-reception, services |
| **C** | Grand Reef Hotel Cancún | 1 | Hotel | €€€ | `parejas`, `familias` | outdoor-space, pool, dining-extras, **minibar** |
| **D** | Cancún Family Suites Resort | 34 | Resort | €€€ | `familias` | kids-pool, kids-club, restaurant, **minibar** |
| **E** | Riviera Adults-Only Resort Cancún | 67 | Resort | €€€€ | `parejas` | adults-only, pool, romantic-dinner, **minibar** |

Amenity profile is empty for every persona ⇒ the amenity term is **0** in all of §3.3. Only clicks (§3.4) move it.

---

### 3.3 Arithmetic — the four persona acceptance rows

`affinity = 0.40·mean(audience) + 0.35·mean(amenities) + 0.15·w(type) + 0.10·w(price)` · `boost = 8 × affinity`

#### `family-kids` — *Family Suites must rise; Riviera must sink*

| Item | audience mean | ×0.40 | type | ×0.15 | price | ×0.10 | **affinity** | **boost** |
|---|---|---|---|---|---|---|---|---|
| A Hostal | `(-0.5 + -0.7)/2 = -0.60` | -0.240 | Hostel -1.0 | -0.150 | € -0.3 | -0.030 | **-0.420** | **-3.36** |
| B Motel | `(-1.0 + -0.8)/2 = -0.90` | -0.360 | Motel -1.0 | -0.150 | € -0.3 | -0.030 | **-0.540** | **-4.32** |
| C Grand Reef | `(-0.5 + +1.0)/2 = +0.25` | +0.100 | Hotel +0.5 | +0.075 | €€€ +0.5 | +0.050 | **+0.225** | **+1.80** |
| **D Family Suites** | `(+1.0)/1 = +1.00` | +0.400 | Resort +0.7 | +0.105 | €€€ +0.5 | +0.050 | **+0.555** | **🔼 +4.44** |
| **E Riviera** | `(-0.5)/1 = -0.50` | -0.200 | Resort +0.7 | +0.105 | €€€€ -0.6 | -0.060 | **-0.155** | **🔽 -1.24** |

✅ D highest, E negative. **Swing D−E = 5.68 points.**
Note E's `+0.105` from the Resort axis — the coarse-prior error, correctly bounded and correctly overruled.

#### `young-single` — *Hostal must rise; Family Suites must sink*

| Item | audience mean | ×0.40 | type | ×0.15 | price | ×0.10 | **affinity** | **boost** |
|---|---|---|---|---|---|---|---|---|
| **A Hostal** | `(+1.0 + +0.7)/2 = +0.85` | +0.340 | Hostel +0.8 | +0.120 | € +1.0 | +0.100 | **+0.560** | **🔼 +4.48** |
| B Motel | `(-0.3 + -0.6)/2 = -0.45` | -0.180 | Motel 0.0 | 0.000 | € +1.0 | +0.100 | **-0.080** | **-0.64** |
| C Grand Reef | `(-0.5 + -1.0)/2 = -0.75` | -0.300 | Hotel -0.3 | -0.045 | €€€ -0.6 | -0.060 | **-0.405** | **-3.24** |
| **D Family Suites** | `(-1.0)/1 = -1.00` | -0.400 | Resort -0.7 | -0.105 | €€€ -0.6 | -0.060 | **-0.565** | **🔽 -4.52** |
| E Riviera | `(-0.5)/1 = -0.50` | -0.200 | Resort -0.7 | -0.105 | €€€€ -1.0 | -0.100 | **-0.405** | **-3.24** |

✅ A highest, D lowest. **Swing A−D = 9.00 points** — the widest of the four. The demo's money shot.

#### `young-couple` — *Riviera must rise; Motel must sink*

| Item | audience mean | ×0.40 | type | ×0.15 | price | ×0.10 | **affinity** | **boost** |
|---|---|---|---|---|---|---|---|---|
| A Hostal | `(-0.2 + +0.1)/2 = -0.05` | -0.020 | Hostel -0.3 | -0.045 | € -0.5 | -0.050 | **-0.115** | **-0.92** |
| **B Motel** | `(-0.8 + -0.5)/2 = -0.65` | -0.260 | Motel -1.0 | -0.150 | € -0.5 | -0.050 | **-0.460** | **🔽 -3.68** |
| C Grand Reef | `(+1.0 + -0.9)/2 = +0.05` | +0.020 | Hotel +0.3 | +0.045 | €€€ +0.6 | +0.060 | **+0.125** | **+1.00** |
| D Family Suites | `(-0.9)/1 = -0.90` | -0.360 | Resort +0.6 | +0.090 | €€€ +0.6 | +0.060 | **-0.210** | **-1.68** |
| **E Riviera** | `(+1.0)/1 = +1.00` | +0.400 | Resort +0.6 | +0.090 | €€€€ +0.6 | +0.060 | **+0.550** | **🔼 +4.40** |

✅ E highest, B lowest. **Swing E−B = 8.08 points.**

The best detail on the whole page: **Grand Reef only gets `+1.00` despite literally being tagged `parejas`** — because it is *also* tagged `familias`, and the `mean` rule averages that in. A lodging that targets everyone is a weaker match than one that targets exactly you. That is the `mean`-not-`sum` decision paying rent.

#### `business` — *Motel Aeropuerto must rise; Riviera must sink*

| Item | audience mean | ×0.40 | type | ×0.15 | price | ×0.10 | **affinity** | **boost** |
|---|---|---|---|---|---|---|---|---|
| A Hostal | `(+0.2 + -0.9)/2 = -0.35` | -0.140 | Hostel -0.9 | -0.135 | € 0.0 | 0.000 | **-0.275** | **-2.20** |
| **B Motel** | `(+0.5 + +1.0)/2 = +0.75` | +0.300 | Motel +0.3 | +0.045 | € 0.0 | 0.000 | **+0.345** | **🔼 +2.76** |
| C Grand Reef | `(-0.6 + -1.0)/2 = -0.80` | -0.320 | Hotel +0.7 | +0.105 | €€€ +0.6 | +0.060 | **-0.155** | **-1.24** |
| D Family Suites | `(-1.0)/1 = -1.00` | -0.400 | Resort -0.6 | -0.090 | €€€ +0.6 | +0.060 | **-0.430** | **-3.44** |
| **E Riviera** | `(-0.6)/1 = -0.60` | -0.240 | Resort -0.6 | -0.090 | €€€€ -0.4 | -0.040 | **-0.370** | **🔽 -2.96** |

✅ B highest, E negative. **Swing B−E = 5.72 points.**

**`business` is the adversarial case and must be named as such.** It is the only row where the item that *must* rise (a `€` Motel) is also the item the semantic ranker most plausibly scores *lowest* for "alojamiento en Cancún". A 5.72-point swing clears a raw gap of 5.72; it does not clear a gap of 12. See §7.

---

### 3.4 Arithmetic — click learning (the minibar test)

**Rule:** `applyClick(learned, item)` → for every `amenity:*` propertyID on the item, plus its `lodgingType` and its `priceRange`:
`w ← clamp(w + CLICK_LEARNING_RATE, -1, +1)`. `audienceType` is untouched — it is structurally absent from `Learned`.

Persona = **`baseline`** (all-zero seeds). This is the cleanest possible experiment: audience/type/price seeds are 0, so **every point of movement is attributable to clicks and nothing else**.

**Click 1 — Grand Reef Hotel** (Hotel, €€€, {outdoor-space, pool, dining-extras, minibar}):
`amenities = {outdoor-space: .34, pool: .34, dining-extras: .34, minibar: .34}` · `lodgingType = {Hotel: .34}` · `priceRange = {€€€: .34}`

**Click 2 — Cancún Family Suites** (Resort, €€€, {kids-pool, kids-club, restaurant, minibar}):
`amenities = {outdoor-space: .34, pool: .34, dining-extras: .34, minibar: .68, kids-pool: .34, kids-club: .34, restaurant: .34}`
`lodgingType = {Hotel: .34, Resort: .34}` · `priceRange = {€€€: .68}`

**Resulting affinity** (abstention rule: amenities with weight 0 are excluded from the mean):

| Item | opinionated amenities | amenity mean | ×0.35 | type | ×0.15 | price | ×0.10 | **affinity** | **boost** |
|---|---|---|---|---|---|---|---|---|---|
| A Hostal | *none* (breakfast 0, activities 0) | — → 0 | 0.000 | Hostel 0 | 0.000 | € 0 | 0.000 | **0.000** | **🔽 0.00** |
| B Motel | *none* (parking, 24h-reception, services all 0) | — → 0 | 0.000 | Motel 0 | 0.000 | € 0 | 0.000 | **0.000** | **0.00** |
| C Grand Reef *(clicked)* | .34, .34, .34, **.68** | `1.70/4 = 0.425` | +0.14875 | Hotel .34 | +0.051 | €€€ .68 | +0.068 | **+0.26775** | **+2.14** |
| D Family Suites *(clicked)* | .34, .34, .34, **.68** | `1.70/4 = 0.425` | +0.14875 | Resort .34 | +0.051 | €€€ .68 | +0.068 | **+0.26775** | **+2.14** |
| **E Riviera** *(never clicked)* | pool .34, **minibar .68** *(adults-only, romantic-dinner → abstain)* | `1.02/2 = 0.510` | +0.17850 | Resort .34 | +0.051 | €€€€ 0 | 0.000 | **+0.22950** | **🔼 +1.84** |

✅ **Riviera rises `+1.84` having never been clicked.** ✅ **Hostal gains `0.00`** and therefore loses 1.84–2.14 points of ground to all three minibar lodgings — it sinks relative to every one of them.

The Riviera lands within `0.30` points of the two items actually clicked. The story tells itself: *"you clicked two places with a minibar; a third one you never touched is now level with them, and the hostel without one fell behind."*

**Why the abstention rule is load-bearing here:** with a naive mean (dividing by 4 and counting `adults-only`/`romantic-dinner` as literal zeros), Riviera's boost would be **+1.12** instead of **+1.84** — a 39% haircut applied purely for the crime of having tags the profile has never seen. Ignorance is not dislike.

#### Honest note on `CLICK_LEARNING_RATE = 0.34` (a deliberate deviation from the proposal's `0.15`)

The proposal (D5) set `0.15` — "~3-4 clicks to matter". The acceptance matrix demands a visible effect after **two** clicks, and the Cancún fixture only *offers* two clickable minibar items (the third, Riviera, must stay unclicked or the test proves nothing). Those two constraints are incompatible at `0.15`, which yields Riviera `+0.81` — directionally right, practically invisible.

`0.34` saturates a facet in exactly **3** clicks (`.34 → .68 → 1.00`), which keeps the proposal's *intent* ("3 clicks to matter") while satisfying the acceptance matrix's *arithmetic* (2 clicks to move). It is exported and slider-bound alongside `BOOST_MAX`; a live demo that needs more punch can push it to `0.5` (Riviera → **+2.70**) without a code change.

**The acceptance matrix is the ground truth. The proposal's constant was a guess. The constant moved.**

---

## 4. The one plumbing gap — confirmed by reading the code

`normalizeItem` (`search.js:134-170`) receives the full `item.schema_object` at `:135` and already extracts:

| Facet | Status | Line |
|---|---|---|
| `lodgingType` | ✅ already extracted | `search.js:141` |
| `priceRange` | ✅ already extracted | `search.js:161` |
| `amenities` (as `[{id: propertyID, ...}]`) | ✅ already extracted | `search.js:166-168` |
| `audienceType` | ❌ **discarded** | — |

**Confirmed: `audienceType` is the only gap.** The catalog shape is `"audience": [{"@type": "Audience", "audienceType": "parejas"}, ...]`.

The entire backend-facing change is these four lines:

```js
// search.js — inside normalizeItem's return object
audienceTypes: (s.audience ?? [])
  .map(a => a.audienceType)
  .filter(Boolean),
```

Zero changes to the gateway, NLWeb, backend config, or the catalog. The schema.org `audience` field is already being sent — it is already crossing the wire today and being thrown away on arrival.

---

## 5. Derived re-rank wiring in SolidJS

### The existing sort paths (read the code first)

- `search.js:105` — on stream end, re-sorts `results` by raw `score` DESC.
- `search.js:49-58` — `filteredAndSorted()`: filters by `filterType`, then switches on `sortBy`; the `relevance` default branch (`:58`) **also** sorts by raw `score` DESC.
- `ResultsGrid.jsx:6` — `createMemo(() => filteredAndSorted())`.

**Discovery:** `:105` and `:58` are already redundant for rendering. `filteredAndSorted()` re-sorts on every read, so `:105` has no effect on what the user sees. It is dead weight — which means it can be *repurposed* rather than fought.

### The composition — ONE sort path, decoration orthogonal to ordering

```js
// search.js
import { activeProfile, boostMax } from './profile.js'
import { scoreAll, sortItems, withDisplacement } from '../personalization/rerank.js'

export const [baselineOrder, setBaselineOrder] = createSignal([])   // NEW: frozen control order

export function filteredAndSorted() {
  let items = results()
  if (filterType() !== 'all') items = items.filter(r => r.lodgingType === filterType())

  const decorated = scoreAll(items, activeProfile(), boostMax())  // pure: DECORATE, do not sort
  const ordered   = sortItems(decorated, sortBy())                // pure: the ONE sort switch
  return withDisplacement(ordered, baselineOrder())               // pure: attach ↑n / ↓n / =
}
```

```js
// search.js:105 — REPURPOSED from "sort for display" to "freeze the baseline"
const finalOrder = [...results()].sort((a, b) => (b.score ?? 0) - (a.score ?? 0))
setResults(finalOrder)
setBaselineOrder(finalOrder.map(r => r.id))   // the control order. Never depends on the profile.
```

`sortItems` keeps the four existing branches; only `relevance` changes, and it now sorts by `score + boost`. `price_asc`, `price_desc`, `rating` are untouched — they never consulted `score` and still don't.

### Three properties this buys, for free

**1. The `baseline` persona is a control by construction, not by test.** All seeds are `0`, no clicks ⇒ every `affinity = 0` ⇒ every `boost = 0` ⇒ `relevance` sorts by `score + 0`. **Byte-identical to today.** The control cannot drift, because there is no code path in which it could.

**2. The re-rank memo costs ZERO new reactive plumbing.** `ResultsGrid.jsx:6` already wraps `filteredAndSorted()` in a `createMemo`. Once `filteredAndSorted()` reads `activeProfile()` and `boostMax()`, Solid's automatic dependency tracking adds them to *that existing memo's* dependency set. Switching persona invalidates the memo → cards re-sort → **no `fetch`, no SSE, no re-query, no LLM round-trip.** That is the architectural claim of D1, and it is delivered by adding two signal reads inside a function that was already reactive. Nothing more.

**3. Badges work under every sort mode.** Because decoration is separated from ordering, a card sorted by `price_asc` still carries its `boost`, `why`, and displacement-vs-baseline. You can sort by price and *still* see what the persona thought.

### The trap that will silently kill the animation

`<For>` in Solid is **reference-keyed**. It moves existing DOM nodes when the same object references appear in a new order — and recreates every node when they don't.

Therefore `scoreAll` **must not** return `{...item, boost, why}`. Spreading produces fresh object identities on every recompute, `<For>` tears down and rebuilds all 5–10 cards, images reflow, and FLIP has nothing to animate.

```js
// personalization/rerank.js
// scoreAll returns the ORIGINAL item references + a side-table of decorations.
export function scoreAll(items, profile, boostMax) {
  const decor = new Map()   // id -> { affinity, boost, personalizedScore, contributions, why }
  for (const item of items) decor.set(item.id, decorate(item, profile, boostMax))
  return { items, decor }   // ← `items` holds the SAME references that came in
}
```

`TravelCard` reads its decoration by `id`. Referential identity is preserved ⇒ `<For>` **moves** nodes ⇒ FLIP has something to animate. **This is the single highest-risk implementation detail in the change.**

### No `createEffect` in the state layer — the feedback-loop kill switch

> **Rule: the personalization state layer contains zero `createEffect`. All reactivity is derived (`createMemo`). The only writes are from DOM event handlers.**

Data flow is a strict one-way DAG:

```
[user event] ──▶ learned / activePersonaId / boostMax   (signals — the ONLY writes)
                            │
                            ▼
                     activeProfile()                    (memo)
                            │
                            ▼
              ResultsGrid memo → scoreAll → sortItems   (memo, pure)
                            │
                            ▼
                          DOM
```

No effect writes to a signal that is read upstream, so no cycle can form. Clicks are user-initiated, never reactive — a card moving cannot cause another click.

**Carve-out:** `flip.js` necessarily uses a DOM side-effect. It is allowed to write `element.style.transform` and **nothing else**. It never touches a signal. The invariant survives.

---

## 6. Live-demo UI

### PersonaPanel — one panel, top of the results section

```
┌──────────────────────────────────────────────────────────────────────┐
│  PERSONA   [ baseline ]  🎒 young-single   💑 young-couple           │
│            👨‍👩‍👧 family-kids   💼 business   🚗 road-trip   ⛺ adventure  │
├──────────────────────────────────────────────────────────────────────┤
│  BOOST_MAX  ├────────●──────────┤  8      (drag → instant re-sort)   │
│  LEARN RATE ├──────●────────────┤  0.34                              │
│  clicks recorded: 2   [ reset learned signals ]   [ compare ▾ ]      │
└──────────────────────────────────────────────────────────────────────┘
```

Both sliders re-sort live with no re-query. Dragging `BOOST_MAX` from 0 → 16 and watching the cards slide is the demo — it proves the derived architecture in one gesture.

`[ reset learned signals ]` clears `learned` (D2). The persona seed is untouched. This is what makes the demo repeatable in front of an audience.

### Baseline order retention

`baselineOrder` is a `string[]` of item `id`s, captured **once** at `search.js:105` when the stream ends, from the raw-score-desc order. It **never** reads the profile, so it is stable across every persona switch, every slider drag, and every click. It is invalidated only by a new query.

```js
// personalization/rerank.js — pure
export function withDisplacement(ordered, baselineOrder) {
  const base = new Map(baselineOrder.map((id, i) => [id, i]))
  return ordered.map((item, i) => ({
    item,
    delta: base.has(item.id) ? base.get(item.id) - i : null,   // + = moved up
  }))
}
```

Badge: `delta > 0` → `↑{delta}` · `delta < 0` → `↓{-delta}` · `delta === 0` → `=` · `null` → nothing.

**Suppress badges while `status() === 'streaming'`.** The baseline is not frozen until the stream ends, and items arrive progressively (NLWeb early-sends anything scoring >59, `ranking.py:247`). Showing a delta against a half-built baseline would be a lie, and it would flicker.

### The "why" chip — an exact decomposition, not a heuristic

Because `affinity = Σ_f W_f · mean_f` and `mean_f` is itself a mean, the boost decomposes **exactly** into per-value contributions:

```
contribution(facet f, value v) = BOOST_MAX × W_f × profile[f][v] / n_f
```
where `n_f` = the count of *opinionated* values the item has in facet `f`. These contributions sum exactly to the boost. The explanation is arithmetic, not a post-hoc story — which is the entire point of choosing a deterministic model over an LLM.

The chip renders `+{boost} · {top-1 value} · {top-2 value}` by `|contribution|`:

| Scenario | Contributions | Chip |
|---|---|---|
| `family-kids` on **Family Suites** | `familias` **+3.20** · `Resort` +0.84 · `€€€` +0.40 | **`+4.4 · familias · Resort`** |
| `baseline` + 2 clicks on **Riviera** | `minibar` **+0.95** · `pool` +0.48 · `Resort` +0.41 | **`+1.8 · minibar · pool`** |
| `young-single` on **Family Suites** | `familias` **-3.20** · `Resort` -0.84 · `€€€` -0.48 | **`-4.5 · familias · Resort`** |

Facet value labels are the raw catalog literals (`familias`, `minibar`) — they are data, quoted verbatim, not UI copy to be translated.

### Animation — FLIP, hand-rolled, **no new dependency**

**Verdict: no dependency.** `package.json` has exactly one runtime dependency (`solid-js ^1.9.0`). `solid-transition-group` handles *enter/exit*, not *reorder*, and would still require the same `getBoundingClientRect` math. CSS alone cannot animate a DOM reorder — there is no `transition` property for "changed position in the document". So the choice is 40 lines of `flip.js` or a dependency that does not solve the problem. Write the 40 lines.

```js
// personalization/flip.js — DOM side-effects only. Never touches a signal.
export function captureRects(gridEl) {
  const rects = new Map()
  for (const el of gridEl.querySelectorAll('[data-item-id]'))
    rects.set(el.dataset.itemId, el.getBoundingClientRect())
  return rects
}

export function playFlip(gridEl, rects, ms = 420) {
  for (const el of gridEl.querySelectorAll('[data-item-id]')) {
    const first = rects.get(el.dataset.itemId)
    if (!first) continue
    const last = el.getBoundingClientRect()
    const dx = first.left - last.left
    const dy = first.top  - last.top
    if (!dx && !dy) continue
    el.animate(
      [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: 'translate(0, 0)' }],
      { duration: ms, easing: 'cubic-bezier(.22,1,.36,1)' },
    )
  }
}
```

Driven from the event handler, **not** from an effect:

```js
// PersonaPanel.jsx
const switchPersona = (id) => {
  const rects = captureRects(gridRef)   // FIRST  — read the DOM before the change
  setActivePersonaId(id)                //         Solid updates the DOM synchronously here
  playFlip(gridRef, rects)              // LAST + INVERT + PLAY
}
```

This works **because Solid's default update is synchronous** — by the time `setActivePersonaId` returns, the memo has recomputed and `<For>` has already moved the nodes. That is a genuine Solid advantage over React here (no `useLayoutEffect` dance).

*Verify empirically during apply.* If the DOM is not yet updated on the next line, wrap `playFlip` in `queueMicrotask`. The `data-item-id` attribute on `<article class="travel-card">` is required either way.

*Fallback if FLIP proves flaky:* absolutely-positioned rows with animated `translateY`. Rejected as the default because the grid is a responsive CSS grid (`.results-grid`) and absolute positioning would destroy the layout. FLIP is the correct tool.

---

## 7. Click capture

### The handler — and the bug that would have eaten the demo

`TravelCard.jsx:65` and `:95` are `<a href={result.url}>`, and `result.url` is `localhost:5173/destino/…`. **Those are page navigations.** The app is a single page with no router — clicking either link unloads the SPA. The profile is in-memory only (D2), so a click would **destroy the very state it was supposed to record**.

**Fix: the interest signal must live on a control that does not navigate.** Add an explicit per-card button:

```jsx
// TravelCard.jsx
<button
  type="button"
  class="signal-btn"
  onClick={() => recordClick(result)}     // no navigation, no preventDefault gymnastics
  aria-pressed={clickCount(result.id) > 0}
>
  ★ Me interesa
</button>
```

This is also the *correct product semantics*, not just a workaround: "I opened the detail page" and "I like this" are different signals, and conflating them is how implicit-feedback systems learn garbage. The button says exactly one thing.

*(Alternative if the owner wants zero new UI: `onClick={e => { e.preventDefault(); recordClick(result) }}` on the existing CTA. Rejected — it silently breaks a button labelled "Ver disponibilidad", which is worse than adding one.)*

### What it records

```js
// stores/profile.js
export function recordClick(item) {
  setLearned(prev => applyClick(prev, item))    // pure fn from personalization/rerank.js
  setClickLog(log => [...log, item.id])         // demo telemetry only; never scored
}
```

`applyClick` (pure) reinforces, by `CLICK_LEARNING_RATE`, exactly:
- every `amenity:*` propertyID in `item.amenities`
- `item.lodgingType`
- `item.priceRange`

and **nothing else**. `audienceType` is untouched — structurally, because `Learned` has no such key.

### No re-render storm, no feedback loop

| Risk | Why it cannot happen |
|---|---|
| **Re-render storm** | One click = one signal write = one batched Solid update cycle. `activeProfile()` invalidates → the `ResultsGrid` memo recomputes → `<For>` reorders ≤10 nodes. Cost: ~10 items × 4 facets ≈ 40 map lookups. Negligible. |
| **Feedback loop** | There is no `createEffect` writing to any signal (§5). The graph is a DAG: events → signals → memos → DOM. A card *moving* cannot cause a *click*. Only a human can. |
| **Card identity churn** | `applyClick` replaces the `learned` object immutably; it never touches `results`. Item references are stable, so `<For>` moves nodes instead of rebuilding them. |
| **Double counting** | Clicking the same card twice *does* apply `η` twice — that is intentional (it is how you drive a signal up on stage). Reproducibility is guaranteed by `[ reset learned signals ]`, not by idempotency. The panel shows a live click count so the operator always knows the state. |

**State primitive: `createSignal` holding a frozen object, replaced immutably — not `createStore`.** The profile is ≤39 keys total; fine-grained reactivity buys nothing measurable, and immutable replacement makes the `activeProfile()` memo's dependency unambiguous. Simplicity wins where performance is not at stake.

---

## 8. Honest constraints — name them before the demo, not after

### C1 — The re-rank reorders survivors. It can never rescue a dropped item.

NLWeb returns **≤10 items** above `min_score: 51` (`baseHandler.py:106,109`) and early-sends anything scoring >59 (`ranking.py:247`). The client re-ranks whatever arrives. If retrieval or ranking dropped an item, no persona and no click history will bring it back.

If persona differences look subtle in the demo, **that is evidence for the Qdrant retrieval-time follow-up, not a failure of this slice.** Say it out loud on stage before someone else does.

### C2 — The demo query MUST be persona-neutral.

Use **`alojamiento en Cancún`** or `dónde dormir en Cancún`. **Never `hoteles en Cancún`.**

The word *hoteles* makes the semantic ranker penalise the Hostel and the Motel *before personalization touches anything* — you would be measuring the ranker, not the persona. The persona must be the only variable that moves. The five Cancún items must all come back, or `young-single` (needs the Hostal) and `business` (needs the Motel) have nothing to demonstrate.

**Pre-flight check, every time:** run `alojamiento en Cancún` on `baseline` and confirm all 5 items are present. If fewer than 5 return, the demo is degraded — fix the query, do not fix the weights.

### C3 — `business` is the case that can fail, and it will fail *correctly*.

`business` must lift a `€` Motel — plausibly the item the ranker scores *lowest*. The boost swing is **5.72 points**. If the Motel's raw score sits more than 5.72 below the Riviera's, it will not overtake it, and the slider is the lever.

But if you need `BOOST_MAX > 12` to move it, **stop and read what the system is telling you**: the raw gap exceeds `2 × BOOST_MAX = 16`, the safety property is *correctly refusing* to let a semantically weak result win, and the honest conclusion is that **a post-result re-rank cannot fix a retrieval problem.** That is exactly the finding that justifies the next slice. Do not "fix" it by uncapping the boost — uncapping it is how you get a system that confidently recommends a motel to someone who asked for a beach resort.

### C4 — SC-1 and SC-2 pull against each other on purpose.

"Personas must visibly differ" (SC-1) and "semantics must never be overturned" (SC-2) are in direct tension. `BOOST_MAX` is the dial between them, and there is no value that maximises both. Making it a live slider is not laziness — it is the admission that this is a *product judgement*, and the owner should be the one making it, with the cards moving in front of them.

### C5 — Reload = clean slate.

In-memory only (D2). Reloading the page resets `learned` and returns to the seeded persona. That is a *feature* — a reproducible baseline beats a profile that silently drifted from clicks made last Tuesday. It is also a footgun on stage: do not reload mid-demo.

---

## 9. ADR summary

| # | Decision | Rejected alternative | Why |
|---|---|---|---|
| **DD-1** | Scoring lives in a pure `personalization/` module; zero Solid imports | Extend `search.js` | `search.js` already owns 5 concerns. Purity is what makes the safety invariant testable with **zero dependencies**. If the boundary needed JSDOM to test, the boundary would be wrong. |
| **DD-2** | Add `node --test` for the pure module only | Keep zero tests / add Vitest | The architecture *rests* on an invariant. An unexecuted invariant is a comment. `node --test` costs 0 deps precisely because of DD-1. Vitest is the upgrade path if component tests are ever wanted. |
| **DD-3** | `audienceType` is pinned *structurally* — `Learned` has no such key | Pin by convention + a code comment | The persona is the experiment's independent variable. A drifting control invalidates the A/B. Make the mistake impossible, don't ask a reviewer to catch it. |
| **DD-4** | Personas seed **no** amenities. The amenity axis starts at exactly zero. | Seed plausible amenities per persona | Makes click-learning the *only* possible cause of amenity movement. Unambiguous experiment beats a nicer cold start. |
| **DD-5** | **Abstention rule** — a `0` weight is excluded from the mean, not averaged in as a zero | Naive mean over all the item's values | Ignorance ≠ indifference. The naive mean punishes an item for having tags the profile has never seen (Riviera: **+1.12** vs **+1.84** on the same clicks). Applied uniformly; only bites on the sparse amenities axis. |
| **DD-6** | `W = {audience .40, amenities .35, type .15, price .10}`, `Σ = 1` | Ad-hoc weights | `Σ W = 1` makes `affinity ∈ [-1,1]` true *by construction*, so the ±8 cap is a theorem, not a hope. The weights are also literally the point budget — tuning stays legible. Each number defended in §3. |
| **DD-7** | `CLICK_LEARNING_RATE = 0.34`, **not the proposal's 0.15** | Keep 0.15 | The acceptance matrix requires a visible effect after **2** clicks and the fixture only offers 2 clickable minibar items. `0.15` yields `+0.81` — invisible. `0.34` yields `+1.84` and still saturates in 3 clicks, honouring the proposal's intent. **The fixture is ground truth; the constant was a guess.** |
| **DD-8** | `scoreAll` returns **original item references** + a decoration `Map`; it never spreads | `items.map(i => ({...i, boost}))` | `<For>` is reference-keyed. Spreading recreates every DOM node on every persona switch — no move animation, images reflow, FLIP has nothing to animate. **Highest-risk detail in the change.** |
| **DD-9** | ONE sort path. `scoreAll` decorates, `sortItems` orders. `search.js:105` repurposed to freeze `baselineOrder`. | A second, parallel personalized sort | `:105` and `:58` were already redundant. Two sort paths would be two sources of truth. Separating decoration from ordering also makes badges work under *every* sort mode. |
| **DD-10** | Zero `createEffect` in the state layer. Effects only for DOM (FLIP). | Effect syncing profile → results | This single rule makes a feedback loop structurally impossible. Events → signals → memos → DOM. A DAG has no cycles. |
| **DD-11** | Hand-rolled 40-line FLIP (Web Animations API), **no new dependency** | `solid-transition-group` | It solves enter/exit, not reorder, and would still need the same rect math. CSS cannot animate a DOM reorder at all. One runtime dep in this project; do not make it two for 40 lines. |
| **DD-12** | Click signal on a **new non-navigating button** ("Me interesa") | `preventDefault()` on the existing `<a class="cta-btn">` | The existing links navigate away, unloading the SPA and **destroying the in-memory profile they just wrote**. Also correct product semantics: "opened" ≠ "liked". |
| **DD-13** | `createSignal` + immutable object replacement for `learned` | `createStore` | ≤39 keys. Fine-grained reactivity buys nothing measurable and makes the memo's dependency ambiguous. Simplicity where performance is not at stake. |
| **DD-14** | `BOOST_MAX` **and** `CLICK_LEARNING_RATE` are exported constants bound to live UI sliders | Hardcode both | SC-1 and SC-2 are in genuine tension (C4). The dial between them is a product judgement. Give it to the owner, live, with the cards moving. |

---

## 10. Files

| File | Change | Est. lines |
|---|---|---|
| `frontend/src/personalization/constants.js` | new | ~12 |
| `frontend/src/personalization/personas.js` | new | ~70 |
| `frontend/src/personalization/affinity.js` | new | ~45 |
| `frontend/src/personalization/rerank.js` | new | ~55 |
| `frontend/src/personalization/flip.js` | new | ~30 |
| `frontend/src/personalization/*.test.js` | new | ~110 |
| `frontend/src/stores/profile.js` | new | ~50 |
| `frontend/src/components/PersonaPanel.jsx` | new | ~65 |
| `frontend/src/components/ComparePanel.jsx` | new | ~45 |
| `frontend/src/stores/search.js` | edit — `audienceTypes`, `baselineOrder`, sort composition | ~+15 / -4 |
| `frontend/src/components/ResultsGrid.jsx` | edit — mount panel, pass decorations, `data-item-id` | ~+12 |
| `frontend/src/components/TravelCard.jsx` | edit — interest button, delta badge, why chip | ~+30 |
| `frontend/src/styles/global.css` | edit — panel, badges, chips | ~+70 |
| `frontend/package.json` | edit — `"test": "node --test src/personalization/"` | +1 |
| **Total** | **zero backend/gateway/NLWeb/catalog changes** | **~600** |

> **Review-workload note for `sdd-tasks`:** ~600 changed lines is over the 400-line PR budget. Natural split: **PR 1** = pure module + tests + `search.js` plumbing (no UI, provably inert — `baseline` reproduces today's order byte-for-byte). **PR 2** = the demo UI (panel, badges, chips, FLIP). PR 1 is safely mergeable on its own and is where all the arithmetic risk lives.

---

## Checklist

- [ ] `audienceTypes` extracted in `normalizeItem` — the only new schema field
- [ ] `personalization/` imports nothing from `solid-js` (grep it)
- [ ] `Σ FACET_WEIGHTS === 1.0` — asserted in a test
- [ ] `baseline` persona reproduces raw-score order byte-for-byte
- [ ] Property test: no raw gap ≥ `2 × BOOST_MAX` is ever inverted (the 62-vs-85 guarantee)
- [ ] `scoreAll` returns original item references — verified by identity assertion in a test
- [ ] Zero `createEffect` in `stores/profile.js` and `personalization/*` (grep it)
- [ ] Click signal fires from a button that does **not** navigate
- [ ] Delta badges suppressed while `status() === 'streaming'`
- [ ] Pre-flight: `alojamiento en Cancún` returns all 5 fixture items on `baseline`

## Next step

`sdd-tasks` — break this into work units. Feed it the PR-split note in §10.
