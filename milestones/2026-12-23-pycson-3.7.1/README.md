# PYCSON 3.7.1 · Search depth and the cost of reusing scarce inputs

23 December 2026 · [Previous milestone](../2026-12-23-pycson-3.7/README.md)

The immediate objective is net realizable proceeds. This experiment uses publicly visible prices for screening. No orders, transfers or withdrawals were placed. No credential, listing reference, order book or individual recipe is published here.

## What changed

Four new public observations extend the earlier six to five paired panels, spanning 10:33:48–11:03:25 UTC+8 across sources. The same listing must survive both observations with consistent attributes. Use its higher ask and, for each output, the minimum of the two public maximum bids and observed ask floor. The public quote cannot settle eligibility, available depth or future price. Source timestamps differ by up to 80 seconds.

Within each panel, the normal Classified comparison holds the price model fixed. Exact market names include exterior. The first two columns retain only the cheapest listed inputs per name. The third uses all eligible inputs after excluding collections that can yield the previously dominant output family. Results are modeled USD per single funded contract.

| Panel | Cheapest 10 | Cheapest 50 | Full | Eligible rows |
| --- | ---: | ---: | ---: | ---: |
| 1 | 0.660 | 1.049 | 1.165 | 90,074 |
| 2 | 0.672 | 1.039 | 1.177 | 93,232 |
| 3 | −1.075 | −0.685 | −0.539 | 90,810 |
| 4 | 0.307 | 0.578 | 0.797 | 93,557 |
| 5 | 0.314 | 0.608 | 0.827 | 93,433 |

Average improvement was $0.510 versus ten and $0.168 versus fifty. These are internal baselines. There is no head-to-head execution record against commercial products.

## Inventory and funding

The fourth and fifth Classified solutions each reused seven of the first ten listings. Treating that first purchase as spent and reoptimizing gave −$1.472 and −$1.410 for separate funded turns. Of the 40 listings frozen in panel four, 38 survived in panel five. Neither repeated sightings nor overlapping solutions establish independent opportunities.

The base case buffers input prices by 3% and discounts output quotes by 3%. It applies 2% seller fees, 3.9% plus $0.35 funding and 1.5% plus an assumed $1 network charge for withdrawal. The extended scenario adds a 1% currency loss and 14 days at 5% simple annual carry. Charges are applied once per parallel batch. These are examples, not account-specific costs.

In the final panel a fourth contract with separate input listings and disjoint output names lifted modeled net expectation from $0.171 to $0.255 on $107.24 prepaid. Under the assumed independent outcome model, profit probability was 43.13% and median batch P&L was −$57.82. A 0.5% further drop in outputs changes the four-contract expectation to −$0.288.

## Capacity bound

To test whether scale can absorb fixed fees, allow any number of simultaneous contracts and unlimited output liquidity at the quoted price. Assign each scarce input a nonnegative amount. A linear program proposes amounts. Reprice all eligible inputs conservatively using integer arithmetic and check that no positive contract remains after the added charges. The sum of the charges then bounds the contribution of all disjoint contracts. An independent single-listing exclusion test tightens the bound when every profitable contract in a tier must use the same input.

* At a further 2% output loss, the net upper bounds for a nonempty batch were −$1.128, −$1.128, −$1.128, −$0.921 and −$0.964.
* In the final panel a further 0.5% loss already caps net expectation below −$0.175. A single Classified input was essential even without that extra loss. Removing it caps batch expectation below −$0.740 under the extended assumptions.
* Skipping the batch yields zero. Bounds cover the supported, fully quoted and wear-guarded contracts in each static panel. They do not bound future replenishment or alternative settlement paths.

Next check independent material replacement and second and third qualifying order depth on forward observations, then reprice fixed baskets after the actual availability delay. These five overlapping panels cannot estimate daily opportunity frequency or establish realized profit.
