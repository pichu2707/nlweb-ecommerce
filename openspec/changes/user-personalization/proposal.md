# Proposal: user-personalization

**Change**: user-personalization
**Date**: 2026-07-12
**Status**: proposed

## Intent

Turn NLTravel into a **persona testbed**: run the same natural-language query under
different hardcoded user personas and observe how the ranking changes. The persona is the
independent variable; everything else (query, retrieval, semantic scores) stays fixed.

This is **not** production authentication. No OAuth, no user database, no login.

## Problem

Today every search is anonymous and identical for everyone. There is no way to answer the
question the product owner actually wants answered:

> *"Would a young couple and a family with kids see a different top-5 for the same query?
> And if the ranking changes, can I prove it was the persona and not model variance?"*

Two gaps block that:

1. **No notion of "who is asking."** The gateway (`gateway/src/main.rs:21-28`) forwards only
   `query`, `site`, `prev`. Nothing downstream knows anything about the user.
2. **No notion of "what the user did."** Clicks are not captured, so behavioral preference
   cannot accumulate.

Meanwhile the catalog already carries the exact vocabulary a persona model would need — it
is simply thrown away in the browser.

## Solution

**One deterministic affinity model over controlled vocabularies that already exist in the
catalog, applied as a post-result re-rank in the frontend.**

Persona and behavioral actions are not two features. They are **two input sources to one
affinity vector**:

| Facet | Vocabulary | Source in catalog | Seeded by | Learned from |
|-------|-----------|-------------------|-----------|--------------|
| `audienceType` | 7 values (`parejas`, `familias`, `negocios`, …) | `audience[].audienceType` | **Persona** | — (pinned, see D5) |
| `amenities` | 29 keys (`amenity:minibar`, …) | `amenityFeature[].propertyID` | Persona | **Clicks** |
| `lodgingType` | 6 subtypes (`Hotel`, `Hostel`, …) | `@type` | Persona | Clicks |
| `priceRange` | `€` … `€€€€` | `priceRange` | Persona | Clicks |

Profile shape:

```js
{
  audienceType: { 'parejas': 0.8, 'familias': -0.3, ... },
  amenities:    { 'amenity:minibar': 0.45, ... },
  lodgingType:  { 'Hotel': 0.4, ... },
  priceRange:   { '€€€': 0.3, ... },
}
```

The persona **seeds** the weights. Clicks **update** them. One boost function, two input
sources.

### Why this is even a valid signal

`amenity:minibar` used to be a perfect function of `@type in (Hotel, Resort) AND priceRange
in (€€€, €€€€)` — textbook target leakage. Commit `65f1f61` fixed it. Verified: minibar now
appears in 31 items spread across Hotel / Resort / BedAndBreakfast and €€ / €€€ / €€€€.

Had that not been fixed, "boost minibar" would be mathematically identical to "boost
expensive hotels" and the whole model would be degenerate. The controlled vocabularies built
for ranking quality two sessions ago turn out to be exactly the feature space personalization
needs.

## Design decisions

### D1 — The re-rank runs in the frontend store, not in the gateway

**Decision**: compute the personalized order in `frontend/src/stores/search.js` as a
**derived value**, not by mutating `results()`.

| Option | Verdict |
|--------|---------|
| **Frontend store** | ✅ Chosen. `filteredAndSorted()` (`search.js:49-58`) and the final score sort (`:105`) already exist. The profile lives in the browser anyway. |
| Rust gateway | ❌ The gateway is deliberately **byte-transparent** (`main.rs:115-119`) — it never parses SSE. Re-ranking there forces it to buffer the full stream (killing progressive render), to understand NLWeb's SSE schema *and* schema.org payloads, and to receive the profile on every request. That is a real architectural cost paid for zero benefit in a testbed. |

The decisive property: because the personalized order is **derived**, switching persona
**re-sorts the existing result set without re-running the query**. Same candidates, same
semantic scores, only the boost changes. That is a true A/B comparison rather than two
different searches — which is the entire point of the testbed.

The "a user could see it's client-side" objection does not apply: this is an experiment
instrument, not an anti-fraud or pricing mechanism.

### D2 — The profile lives in memory. No localStorage.

**Decision**: in-memory Solid signals only. Nothing persists across reload.

The frontend uses **zero** localStorage / sessionStorage / cookies today
(`conversationHistory` at `search.js:11-23` is the existing precedent for client-held state,
and it too is in-memory with a 5-minute inactivity reset).

Persistence sounds like a feature but it is actively harmful here: the requirement is
**reproducible comparison**. Persisted learned weights mean you reload the page and your
rankings silently differ because of clicks from last week. Hidden state is the enemy of a
controlled experiment.

Instead: **reload = clean slate = reproducible baseline**, plus an explicit
*"Reset learned signals"* control so weights can be cleared mid-session without a reload.

Opt-in persistence behind an explicit toggle is a possible follow-up. Out of scope here.

### D3 — Personas are code fixtures; selection is a UI switcher

Both, not either/or:

- **Definitions** live in a fixture module (`frontend/src/data/personas.js`) — reviewable,
  diffable, version-controlled. Six personas: `young-couple`, `young-solo`, `adult-couple`,
  `adult-with-kids`, `adult-no-kids`, `business`, plus a `baseline` persona with **all
  weights zero** (the control group — it must reproduce NLWeb's raw order exactly).
- **Selection** is a visible switcher in the UI. The owner's whole workflow is *switch
  persona, watch the grid reorder*. A config file alone cannot deliver that.

### D4 — The boost function: bounded and additive

```
affinity(item, profile) = clamp( Σ_facet  W_facet · facetScore(item, profile, facet),  -1, +1 )

facetScore(item, profile, facet) = mean over item's values v of  profile[facet][v]   (default 0)

personalizedScore(item) = item.score + BOOST_MAX · affinity(item, profile)
```

| Facet | `W_facet` |
|-------|-----------|
| `audienceType` | 0.40 |
| `amenities` | 0.35 |
| `lodgingType` | 0.15 |
| `priceRange` | 0.10 |

**`BOOST_MAX = 8`** points on NLWeb's 0-100 scale. Individual profile weights are in
`[-1, +1]`, so a persona can express **aversion**, not just preference.

**Why additive-with-a-hard-cap, and not multiplicative:** a multiplicative boost scales with
the base score, so high scorers receive bigger absolute lifts. That *amplifies the ranker's
existing preference* instead of expressing the persona's, and the maximum displacement becomes
score-dependent and therefore unbounded — you cannot state what it does. Additive with a cap
gives one number you can put in a spec and assert in a test:

> **No item can move more than ±8 points. An item the ranker scored 62 can never overtake
> one it scored 85.**

**Why 8 is the right bound:** NLWeb only returns items scoring ≥ `min_score: 51` and caps at
`max_results: 10` (`baseHandler.py:106,109`). The surviving band is compressed and intra-band
gaps are typically a few points. An 8-point envelope is wide enough to reorder lodgings the
ranker considered near-equivalent, and far too narrow to overturn a 23-point semantic gap.

That is exactly the intended behavior: **the persona decides which of several relevant
lodgings you see first. It never makes an irrelevant lodging relevant.** Semantic judgment
remains the ordering authority.

**`mean`, not `sum`, over the item's facet values** — otherwise a lodging tagged with 5
audiences automatically outranks one tagged with 1, and the model degenerates into "boost
whatever has the most tags."

### D5 — Click learning: bounded, no decay, persona axis pinned

| Question | Decision | Rationale |
|----------|----------|-----------|
| What is the signal? | A **click** on a result card (link or CTA). Only that. | `normalizeItem` (`search.js:166-168`) already extracts `amenity:*` propertyIDs. **Zero new data plumbing.** |
| How much per click? | `w ← clamp(w + 0.15, -1, +1)` for each `amenity:*`, the `@type`, and the `priceRange` of the clicked item. | ~3-4 clicks takes an unseeded amenity from `0` → `~0.5`, where it starts materially moving results. Matches the "click 3 minibar lodgings → boost minibar" target behavior. |
| Does `audienceType` learn? | **No — pinned to the persona.** | `audienceType` is the persona's identity axis. If clicks could rewrite it, the persona stops being a stable control and the experiment loses its independent variable. Deliberate constraint; revisit later. |
| Time decay? | **None.** | A half-life adds a hidden time-dependent variable and breaks reproducibility. Bounding is done by the `±1` clamp and the explicit reset control instead. |
| Unbounded growth? | Impossible. | Weights clamp at `±1`; the key space is the fixed 29-key + 6-type + 4-range controlled vocabulary. |
| Negative learning from non-clicks? | **No.** | Requires impression tracking and introduces position bias (top item gets clicked *because* it is top → gets boosted → stays top). See Risks. |

### D6 — The re-rank must be explainable

Two levels, because the owner needs to see **why** a lodging moved:

1. **Per-card "why" chip** — on any card whose rank changed:
   `▲3 · parejas + · minibar +` (rank delta + the top-2 contributing facet keys).
2. **Compare panel** (toggleable, off by default) — a table over the current result set:
   `base score | affinity | boost | personalized score | base rank → new rank`.

The compare panel is the actual instrument for the experiment, and it is what makes the
acceptance test below observable rather than a matter of opinion.

## Scope

**The entire change is frontend-only.** Zero changes to the gateway, to NLWeb, to backend
config, or to the catalog.

| Layer | File | Change |
|-------|------|--------|
| Frontend | `frontend/src/data/personas.js` | **new** — 6 personas + `baseline` control, as seed-weight fixtures |
| Frontend | `frontend/src/stores/profile.js` | **new** — active persona signal, learned-weights signal, affinity + boost fn, click handler, reset |
| Frontend | `frontend/src/stores/search.js` | `normalizeItem`: extract `audienceTypes` from `schema_object.audience` (**the one data-plumbing gap** — `audience` already reaches the browser at `:135` and is discarded). `filteredAndSorted()`: sort by personalized score. |
| Frontend | `frontend/src/components/PersonaSwitcher.jsx` | **new** — persona selector, "reset learned signals", compare-panel toggle |
| Frontend | `frontend/src/components/ComparePanel.jsx` | **new** — the explainability table (D6) |
| Frontend | `frontend/src/components/TravelCard.jsx` | Emit click signal; render the "why" chip |
| Frontend | `frontend/src/components/ResultsGrid.jsx` | Mount switcher + panel |

Estimated **~200-280 changed lines**. Within the 400-line budget.

## Out of scope

| Item | Why it is out, and what it means |
|------|----------------------------------|
| **Qdrant retrieval-time personalization** | The natural follow-up. Today the payload only indexes `url/schema_json/name/site` — amenity/audience are not separately indexed, so filtering would require re-ingest + a fork of `retrieval_providers/qdrant.py`. Deferred deliberately. |
| **Fixing the ranking-timeout bug** | Known debt, see Risks. This change is structurally immune to it. |
| Real authentication / user database / OAuth | Explicitly not the goal. NLWeb's OAuth subsystem exists upstream but is entirely unconfigured here — dead code for this deployment. |
| Cross-device / server-side profile | Follows from D2. |
| Persisted or time-decaying weights | Follows from D2 and D5. |
| Fixing `backend/scripts/ingest.sh` | **Landmine — see Risks. Do not run it.** |

## Risks

| Risk | Severity | Notes / mitigation |
|------|----------|--------------------|
| **`backend/scripts/ingest.sh` overwrites the live index** | 🔴 **High — do not run** | `:6-34` hardcodes `CATALOG_FILE=products.jsonl` and `SITE="furnova.com"` — a stale **furniture** catalog from an earlier prototype. Running it as-is destroys the live lodging index. Not fixed here; flagged as repo debt requiring its own change. |
| **The candidate pool is only ~10 items** | 🟠 Structural ceiling | `min_score: 51` + `max_results: 10` (`baseHandler.py:106,109`), with early-send above 59 (`ranking.py:247`). The re-rank can change **which of the ~10 survivors you see first**; it can **never** surface an item retrieval or the ranker dropped. If persona differences turn out too subtle, that is **evidence for doing the Qdrant follow-up**, not a failure of this slice. |
| **Position-bias feedback loop** | 🟠 Medium | Clicks feed a ranking the user then clicks on. Contained in slice 1 by positive-only learning, the `±1` clamp, and the reset control. Becomes serious the moment weights persist — a reason D2 holds. |
| **A badly authored persona is degenerate** | 🟠 Medium | If a persona's weights merely re-encode "cheap vs expensive," the experiment proves nothing. Mitigation: audit persona fixtures against the catalog's actual facet distribution before accepting results. The minibar leakage (`65f1f61`) is the precedent for exactly this failure mode. |
| **Ranking-timeout debt (upstream)** | 🟡 Known, out of scope | `core/ranking.py:227` calls `ask_llm()` with **no `timeout` kwarg**, inheriting the 8s default from `core/llm.py:161`, while one `asyncio.create_task` is spawned per item over ~50 candidates (`ranking.py:447-449`) against a single local Ollama `qwen2.5-7b-rank`. Adding user-context tokens to that prompt would compound an already-fragile latency budget — **which is precisely why the re-rank is deterministic and post-result.** |
| Personalization is client-side and inspectable | 🟢 Accepted | Correct for a testbed. Blocking for production. |

## Success criteria

The change succeeds if the personas provably produce **different, bounded, reproducible**
rankings. Four assertable criteria:

| # | Criterion | How it is checked |
|---|-----------|-------------------|
| **SC-1** | **Personas actually differ.** Over a fixed set of 5 benchmark queries, for at least 3 of them, some pair of personas has a **top-5 Jaccard overlap ≤ 0.6** (≥ 2 of 5 items differ). And **every** persona changes *something* vs. `baseline` on **every** benchmark query (Kendall tau < 1.0). | Compare panel + a fixture-driven test over a captured result set |
| **SC-2** | **Semantics are never overturned.** No item whose base score is more than `BOOST_MAX` below another's appears above it. | Unit test — this is a mathematical invariant of D4, not an observation |
| **SC-3** | **Determinism.** The same `(result set, persona, learned weights)` yields a **byte-identical** order every run. | Unit test. This is why the boost is deterministic and why greedy decoding was pinned on the ranker (`df845c1`). |
| **SC-4** | **Learning works.** After 3 simulated clicks on items carrying `amenity:minibar`, at least one **non-clicked** minibar-carrying item in the set rises in rank. | Unit test |

**SC-1 is the product criterion. SC-2 is the guardrail against overfitting.** They pull in
opposite directions on purpose — a change that passes one and fails the other is not shippable.

## Tunable parameters

Exported constants so the owner can dial the experiment and observe sensitivity. Tuning these
*is* a testbed feature.

| Constant | Default | Effect |
|----------|---------|--------|
| `BOOST_MAX` | `8` | Maximum points any item can move. Raise it and personas dominate; lower it and semantics dominate. |
| `LEARNING_RATE` | `0.15` | How fast a click moves a weight. `≈3-4` clicks to matter. |
| `FACET_WEIGHTS` | `0.40 / 0.35 / 0.15 / 0.10` | Relative pull of audience vs. amenities vs. type vs. price. |

## Next

`sdd-spec` and `sdd-design` (can run in parallel).
