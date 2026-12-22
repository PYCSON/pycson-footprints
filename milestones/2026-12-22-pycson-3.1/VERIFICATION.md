# PYCSON 3.1 · Checking eligibility against observed bids

22 December 2026 · Follow-up to the [modeled search](README.md)

The earlier low-price study used a public price anchor and assigned 95% of that anchor to the second bid. The new observation provides order-level wear restrictions. It covers a smaller candidate universe than the original search, so its results test the shortlisted recipes and the covered subset only.

## What changed

Of 30 preselected fixed recipes, 20 still had all ten inputs and none of those 20 had positive modeled value at the second eligible order. Substitution yielded 23 distinct allocations from 30 templates. One template had positive value, with 31.33% of its outcome probability lacking a second eligible order.

For the prior four-collection example, the estimated margin per contract changed from +1.9573 US cents under the earlier proxy to −3.4321 cents. In the new observation, ranking quotes before evaluating wear would have produced +2.5761 cents. Of the 72 percentage points of outcome probability with no second eligible bid, 50 came from the wear test and 22 from shallow or absent quotes beforehand. The other 28 points retained at least two eligible orders.

## Re-optimization on the covered set

The offline search considered 848 inputs, nine collections, 51 observed product and exterior combinations, and 43,758 ways to allocate ten inputs across collections. It kept 0.0005 distance from wear boundaries, reserved the highest matching order per outcome, counted each order once, and retained the probability of an outcome with no usable bid at zero proceeds. Unobserved product exteriors were excluded. Inputs were charged at 1.03 times listed cost. The modeled proceeds factor was 0.97 × 0.98 × 0.985.

The search split normalized input wear at exterior and eligibility changes. Minimum and maximum attainable wear at each exact cost gave a relaxed feasibility test. Each positive count profile was then checked with ten distinct inputs and rational wear arithmetic. Distinct profiles can share materials.

| Positive modeled value under each stress | Profiles | Also fully covered at rank two |
| --- | ---: | ---: |
| Second eligible order | 3,795 | 200 |
| Third on every outcome | 644 | 56 |
| Worst three additional individual cancellations in total | 1,057 | 84 |
| Same cancellations, 6% sale fee | 344 | 35 |
| Fourth on every outcome | 0 | 0 |
| Loss of the common dominant product | 0 | 0 |

The original raw cost cap excluded the leading candidate by 0.2 cents. After widening the cap, its modeled rank-two value was +3.8352 cents. Over 969 allocations of three more order losses among 17 possible outcomes, the minimum was +1.7078 cents. Its modeled loss probability was 80.67%. One product contributed 63.62% of expected proceeds. Losing that entire outlet brought the margin to −7.9103 cents.

## Capacity and persistence

Within the same pool, consider two individually positive contracts, each drawing ten distinct inputs, with no input reused between contracts. Even allowing complete bid recovery, their combined expected margin is bounded above by 3.316 cents. For the observed positive region, each input has an additive expected contribution v in USD mills and normalized wear w. All such contracts require average w below 139/1200. Summing the top twenty values of v − 307 × (w − 139/1200) relaxes that constraint and bounds the total. Requiring complete second-order coverage lowers the ceiling to 2.904 cents.

A cost sensitivity test kept 760 matching materials present at eight observations, charged each its largest observed cost and held the last bid books fixed. No fully covered profile stayed positive after three further arbitrary order cancellations. This does not reconstruct historical market depth.

In the separate two-output experiment, second and third prices again matched the earlier series. There is still no observed recovery interval. The next test should freeze candidate selection before observing later costs and eligible depth, and record incomplete recovery events explicitly.

All results are conditional on the model and one new read-only snapshot. No purchases, conversions or sales were made. Account identifiers, listing identifiers, individual quotes and raw observations are excluded.
