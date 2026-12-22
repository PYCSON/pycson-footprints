# PYCSON 2.6–2.8 | From a feasible recipe to a dated test

Research record · 22 December 2026 · No orders placed or simulated as fills

## Replaying 2.6 and 2.7

- For one batch of 50 output books, match two passes, exclude own orders, apply wear constraints and remove one or two entire eligible orders per output. Anonymous quotes establish observed prices only. Buyer independence remains unknown.
- The 2.6 search produced 2,692 positive input allocations after one removal, including 65 after two with complete quotes. These share inputs. Supply checks on nine public observations left 10 of the 65 positive using maximum input costs and the original depth. Fourteen lacked inputs, 35 had inconsistent prices and six lost their edge.
- Version 2.7 coordinated two sets of ten distinct inputs and accounted for repeated output draws. For one ST case, summing the two individual EVs gives USD 1.70212. Shared book consumption reduces this by USD 0.77693. Three greedy batches have combined EV of about USD −0.196. This assumes no replenishment during the batch.
- Research assumptions include a 3% cost buffer, 3% haircut on proceeds, 2% selling fee and 1.5% withdrawal. Fixed costs and failures are excluded. These are sensitivity parameters.

## Measurement in 2.8

1. Freeze input identities, costs and output wear before measuring an exit. Separate a hypothetical immediately available inventory from newly traded items. For newly received CS2 items the earliest comparison is after seven days from receipt. Record missing or late marks. A dated price is still not proof of a fill.
2. Treat public maximum quotes and authenticated depth as different datasets. A public price decrease need not be a cancellation. Do not infer a refill from an unchanged maximum. A single order may list multiple units while its owner is only known to have funds for one. Test a one-unit cap alongside stated remaining quantity.
3. Observe a maximum-price drop of at least 1% from a prior quote of at least USD 1. Measure time from first detection to first observation at or above the former price. Split series at gaps above 180 seconds or missing prices. Check a following observation at least 30 seconds later. Allow no overlapping episodes per item. Report confirmation separately.
4. Keep incomplete episodes. For five-minute summaries restrict to drops with at least five minutes of scheduled follow-up in the same segment, independent of outcomes. A return first seen after the deadline with the last low before it straddles the cutoff. No inference about prices between samples.
5. For genuine depth compare prices for a fixed output wear with one or more orders removed. Re-evaluate fixed recipes at future points without replacing missing exit prices or presuming old orders remain funded. Reoptimizing later defines a new observation.

## Limitations

Exploratory thresholds were selected while inspecting data. Sparse observations and related products preclude a market-wide inference of execution probability. No raw snapshots, account identifiers, credentials, listing IDs or trading functionality are published.

[Steam trade protection](https://help.steampowered.com/en/faqs/view/365F-4BEE-2AE2-7BDD) · [Waxpeer top quotes](https://docs.waxpeer.com/api/buy-order/buy-orders-snapshot) · [Waxpeer order depth](https://docs.waxpeer.com/api/buy-order/buy-orders-v2)
