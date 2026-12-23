# PYCSON 3.3 · What a wider search buys, and what it cannot buy

23 December 2026 · [Previous milestone](../2026-12-22-pycson-3.2/README.md)

## Research question

Can a search over many collections find combinations beyond the reach of a strong two- or three-collection strategy on precisely the same data? If it can, how much of that advantage survives material loss, a further bid cancellation and an attempt to repeat the trade?

This is an offline, read-only study. All monetary figures below are **US cents of modeled net expected value per ten inputs** unless explicitly specified. Zero purchases, contracts or sales were placed. The public entry contains aggregate results and methods only.

## 1. Isolating the algorithmic contribution

We used two order-level observations of six ordinary Mil-Spec collections and 14 specific output variants. All policies in a row see the same inputs, costs, output price ladders and wear constraints. Each outcome is marked to the second eligible order. The search respects individual material identity and normalized wear.

| China time | Inputs | Single | At most two | All ratios, cheapest per collection | Optimized over all six | Optimize for one further adverse cancellation |
|---|---:|---:|---:|---:|---:|---:|
| Dec 22, 14:53 | 267 | −0.293 | +1.046 | +2.235 | +2.615 | +1.187 |
| Dec 23, 08:26 | 546 | −8.552 | −7.086 | −12.207 | −5.186 | −6.590 |

The final column optimizes a different objective. For the first observation, the maximum-EV recipe itself retained +0.779 cents after the adverse cancellation. A change of objective raised that stressed value to +1.187 cents. Under the first policy the modeled chance of a profitable individual outcome was only 41.67%.

Opening the search to more collections added 1.569 cents over an optimized two-collection policy on the earlier panel. The increment over an already flexible cheapest-per-ratio policy was only 0.379 cents. The next observation had **no positive second-order solution** in this universe. A better loss-minimizing recipe still gives a skip decision.

We independently reoptimized at the third eligible order for every outcome. The optimum fell to −0.288 cents on the earlier panel. A 6% sale-fee sensitivity, retaining the second order, also turned the optimum negative at −1.499 cents.

## 2. Smallest material shocks that break the result

For the 267-input panel, remove an arbitrary set of listings first, then let the strategy rebuild from scratch. Hold remaining quotes fixed. A witness family and an explicit counterexample give both sides of the threshold.

| Target | All removal sets survived | Sets checked at that size | First failing set size | Best possible value for one such failure |
|---|---:|---:|---:|---:|
| Positive second-order EV | 3 | 3,136,805 | 4 | −0.274 |
| More than 1 cent of EV | 2 | 35,511 | 3 | +0.119 |
| Positive after a further adverse cancellation | 2 | 35,511 | 3 | −0.738 |

A small hitting-set search generates unresolved dropout sets. Each successful reoptimization supplies another feasible ten-item witness. For the first row, 206 recorded witnesses sufficed. A separate verifier rescored the witnesses, enumerated every size-three deletion with bitsets, and checked the size-four counterexample against a fresh upper bound. This robustness holds for substitutions before assembly. It does not model correlated price moves.

## 3. Capacity is a different question

On the same favorable panel, deleting the best recipe's ten inputs leaves a best remaining EV of −2.287 cents. Joint assignment can produce two positive, input-disjoint recipes with a combined +0.327 cents. **Any two independently positive recipes together earn at most +0.631 cents in this model.** Three positive disjoint recipes are impossible. Requiring each of two recipes to survive one additional adverse cancellation is also infeasible.

The certificate first excludes all positive recipes using only collections with the looser wear ceiling. Every positive recipe must then have mean normalized wear at most 899/1500. Relax the individual budgets into a combined constraint. With item contribution g, wear w, ceiling H, and nonnegative multiplier λ, summing the largest 10k values of g + λ(H − w) bounds the value of k disjoint positive recipes. Exact rational recomputation with λ = 17.833 and 21.634 in thousandths of a dollar yields the two- and three-recipe bounds. Stressing one output in just one collection already makes the two-recipe aggregate bound negative. These caps even permit a fully replenished order book per recipe.

## 4. Wider historical search

Four paired public windows in roughly 64 minutes contained 496,899 input observations and 129,366 distinct listing identifiers across 88 collections. Use the higher input ask from each pair. Cap output references by the lower observed public bid maximum and ask minimum, then apply an additional 10% proceeds haircut. Exclude recipes with any Tec-9 output or missing reference. Public marks are a discovery proxy. They do not establish executable second bids.

| Window | Inputs | Upper bound for ≤2 collections | Upper bound for ≤3 | Attained full search | Collections used | Largest outcome contribution removed |
|---|---:|---:|---:|---:|---:|---:|
| OP | 125,019 | 2.1101 | 8.2388 | 14.7024 | 8 | −35.290 |
| QR | 124,293 | 1.8186 | 7.9055 | 14.7276 | 8 | −35.265 |
| RU | 121,852 | 0.8901 | 7.0306 | 11.1218 | 7 | −38.870 |
| UX | 125,735 | 10.8667 | 18.4665 | 29.0681 | 8 | −70.916 |

Values above are rounded for display. For each wear interval we tightened the integer Lagrangian upper bound with a dynamic program tracking both the number of inputs and distinct collections. A fixed multiplier reduces a collection's contribution to sorted prefix sums. Every attained wide-search result exceeds the upper bound for **any** strategy restricted to at most three collections in the same proxy model.

Every winner also goes negative if its most valuable outcome contributes zero. The modeled chance of a profitable outcome ranged from 16% to 20%. Two sequential disjoint candidates per window occupied 80 input slots but only 32 unique listings. The first two windows shared all 20 selected listings. RU shares endpoints with its neighbors, and all windows are temporally close. They do not represent four independent trading successes.

## 5. Reproducibility and next test

- A price/normalized-wear frontier covers 3,003 count allocations on the legacy six-collection panel. Relaxing lower wear bounds gives optimistic bounds. A two-sided witness check is required before claiming attainment. A separate interval branch-and-bound solver agrees on both panel maxima.
- The search implementation allows a cheap high-wear input in one collection to offset a more expensive low-wear input in another. A development-time pruning rule that independently capped each collection was rejected after it failed the earlier 267-input regression.
- Cost multiplier 1.03, proceeds multiplier 0.936341, output wear guard 0.0005. The study assumes collection weights proportional to input counts and equiprobable outputs within each collection. The two historical panel sizes differ. Buyer identity is unavailable for 78 of 80 and 72 of 74 eligible order rows, so separate orders may share a buyer.
- The local scanner targets 17 collections, 26 input searches, 1,456 historical candidate identifiers and 60 output variants. It verifies current availability twice, intersects public books and excludes the account's own orders. Legacy 3.2.1 military run files are supported offline.
- Require a positive second-order value and positive one-more-cancellation result again on the same ten inputs within 30 minutes. Freeze the second observation's cost, avoid material reuse within the file, record censored depth events and reprice at the first supplied observation at least 168 hours later. This is a forward observation protocol. There is no completed seven-day cohort yet.

The supported claim is an advantage against specified baselines in archived data. Sustained profitability, exclusivity relative to other market participants, execution, and a reliable cadence remain open.
