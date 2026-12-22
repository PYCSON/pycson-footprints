# PYCSON 3.0 · Bounded mixture search and depth risk

22 December 2026 · [Earlier depth experiment](../2026-12-22-pycson-2.9/DEPTH.md)

**Research finding.** A search over collection counts, followed by a check against distinct listings, found the same stress ceiling in two recent windows. The principal open question is whether eligible deeper orders exist for low-priced outputs. All amounts below are hypothetical USD per ten-input contract. No trades were made.

## Keep the two sources of evidence separate

The historical two-pass book covered 50 market names. Re-optimizing the ordinary Mil-Spec subset of 267 inputs and an expanded pool of 14,920 with the same book preserved the previous expected profit of 0.016828 when three distinct additional order losses had to leave at least 0.003438. One output falling two further places produced −0.010701 in the worst case. All ten original materials remained observable in a later pair, but a cost increase of 0.03399 alone would have changed the original expectation to −0.017162 with the book held fixed.

The new panel covers 34 different output names. A [public quote snapshot](https://docs.waxpeer.com/api/buy-order/buy-orders-snapshot) supplies a top quote. The deeper prices below are scenario inputs. We use the minimum observed top bid and minimum ask across each pair as the anchor. Reserve the best eligible order. Model rank two at 95% of the anchor, ranks three and four at 80% and 50% of rank two respectively, and rank five at zero. Only 38 of 50 older unfiltered ladders met all three ratios. For the leading candidate, 18 of 19 anchors fall below the lowest first plain bid in that historical panel. Transferring the ratios is a substantial uncertainty.

## Bounded search

Two initial paired pools covered eight quality and tracking groups. The detailed experiment restricts ordinary consumer grade inputs to 16 collections, a total raw cost of at most 0.140 and complete public anchor coverage. Charge the higher of the two input prices, plus 3%. Apply a 0.936341 proceeds factor. The model draws a collection in proportion to its input count and an output uniformly inside it. Reject output wear within 0.0005 of a grade boundary.

For each mixture compute baseline expected profit, then take the smaller result after either the three most damaging distinct declines from rank two to three or one decline from rank two to four. A stricter test allows any three losses including repeats.

| Paired observations (UTC+8) | Count vectors | Vectors reaching 0.020 under both stresses | Best stressed value | Baseline at this witness |
| --- | ---: | ---: | ---: | ---: |
| 14:52–15:48 | 1,138,130 | 1 | 0.020057 | 0.027165 |
| 15:48–15:51 | 1,138,163 | 8 | 0.023222 | 0.030329 |
| 15:59–16:11 | 1,114,098 | 5 | 0.023222 | 0.030329 |

A separate count DP checks the number of budget-feasible collection vectors. For each cost and quantity, keep a minimum normalized wear witness. Merge these frontiers, then relax the lower endpoint of each of 210 wear intervals. This supplies a cost lower bound and a payoff upper bound. Recheck both endpoints with rational wear, verify ten distinct materials and enumerate order losses. The stress maxima match their numerical bounds to within 1e-9 USD. In each of the two most recent windows, retaining 0.0232222032525 of stressed expectation capped baseline at 0.030329499613. The same witness retained 0.016115 with any three losses. These bounds apply only to the stated model and eligible input universe. Windows overlap in time or inventory.

## What breaks the result

- A different mixture reached 0.039123 baseline, falling to 0.003586 under a concentrated shock and −0.000638 when the selling fee was increased from 2% to 6%.
- With depth ratios of 75%, 60% and 20% and a 6% selling fee, even the leading robust witness fell to −0.001418.
- Repricing a common input from 0.011 to 0.022 pushed three fixed four-collection candidates below 0.020. The input remained listed.
- Independent allocation across three contracts with no order recovery raised the weakest stressed marginal expectation from −0.002263 to +0.006707 in one fixed profile. The time-limited joint solution is feasible. Marginals average over previous draws.

Next evidence needed is a two-pass [eligible order book](https://docs.waxpeer.com/api/buy-order/buy-orders-v2), own-order exclusion, wear matching, buyer concentration and later observations after delivery. No stable trading frequency or realized return follows from this study. No private identifiers, order records or executable trading instructions are published.
