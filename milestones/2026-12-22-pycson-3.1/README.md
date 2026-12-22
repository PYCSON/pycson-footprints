# PYCSON 3.1 · Order persistence, mixed inputs and joint cost bounds

22 December 2026 · [Previous experiment](../2026-12-22-pycson-3.0/README.md)

## Recovery measurement

Seven two-pass observations of two outputs spanned 3,718 seconds. All 19 eligible orders retained their local order labels, prices and remaining quantities at all seven observations. Each second and third order had one remaining unit. No disappearance followed by a replacement was observed, so the data do not identify time to recovery. A simulated deletion at each start, followed by exclusion of the same label, yielded no positive continuation value in 21 overlapping start/end comparisons per product at the updated second-contract cost. The comparisons are dependent. Orders can appear and disappear between samples.

## A ceiling on immediate repetition

Seven separate public material snapshots had 1,950 eligible listings in common for the two-output study. Holding the two output grades fixed, use an equal draw probability, reserve the top order on each book and charge the next rank for a repeated outcome. The working model multiplies materials by 1.03 and gross proceeds by 0.97 × 0.98 × 0.985. All dollar figures below are hypothetical USD.

Reallocating the inputs yielded a single-contract expected margin of +1.03440. The next independent set of inputs yielded an incremental −0.42954 with no order replacement. Full recovery gave +0.34739, which became −0.19422 after a further 1% proceeds haircut. A 6% sale fee also reversed the single-contract margin.

For any two predetermined sets of ten distinct inputs in this pool, the total raw cost is at least 103.788. To bound it, add a nonnegative multiple of normalized wear to each price, sum the 20 smallest adjusted prices and subtract the same multiple of the combined wear limit. Rational recomputation and rounding up to whole mills give the reported lower bound. The expected margin ceiling after subtracting buffered costs is **+0.64298 for both contracts combined**, below the feasible single-contract result. This bound is conditional on the specified output grades and static book.

## Low-price search

The second study uses [public maximum quotes](https://docs.waxpeer.com/api/buy-order/buy-orders-snapshot) and modeled lower ranks. The two observed order books above do not validate these assumptions. Across seven public snapshots, 231,602 common listings represented 16 ordinary consumer-grade collections. The input cap of 0.140 admitted 1,114,097 collection-count profiles before checking wear. Lower wear endpoints were relaxed to bound returns. Distinct ten-item witnesses matched the numerical objective bounds for 15 objectives in each of seven overlapping windows.

Anchor each output to the smaller of the lowest observed ask and top bid across snapshots. Missing anchors keep their outcome probability and receive zero proceeds. Set the second order to 95% of the anchor and the next two to 80% and 50% of that second order. With the largest two expected revenue contributions deleted entirely, the leading four-collection mix retained +0.0062005. Four of its 25 outputs lacked anchors, carrying 17% of probability. Requiring complete initial coverage gave a best value of −0.0099364 after removing two contributions. With three contributions deleted, the unrestricted ceiling was −0.0001585.

A total of 236 profiles passed the optimistic two-deletion screen, generating 27,966 unordered pairs with repetition. Relaxing to a combined material cost and wear budget left 26 pairs. Integer programming found 16 disjoint witnesses. Charging repeated outputs for using the next modeled rank left five positive orderings under separate two-output deletions per contract. All five failed both independent sensitivity tests, a 6% sale fee and rounding each net receipt down to a whole mill. The rounding test is hypothetical.

These results support conditioning further evaluation on actual eligible bids and distinct replacement inputs. They establish neither a production cadence nor realized profit. No trading actions were taken. Private inputs and account data are excluded.
