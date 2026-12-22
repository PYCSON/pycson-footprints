# PYCSON 2.9 · Rotation under thin order books · 2026-12-22

**Research decision: prioritize independent exit checks. No execution.** [Previous protocol](../2026-12-22-pycson-2.8/METHOD.md)

## Market coverage

The schema now has 313 collection and tier combinations across five input grades. Four public listing captures (14:47 to 14:52 UTC+8) yield two consecutive pairs with 872,318 and 869,252 matching inputs respectively. Require matching identities and floats in both, charge the higher ask, check exterior boundaries and keep a 0.0005 output float margin. After a 403 on the final separate price summary, the last minimum ask was derived from that capture's complete public CSV. No further fetch was required. The time span is short and the two pools substantially overlap.

For new names the valuation uses the smallest of two maximum public bids and two minimum asks. The stress tests apply extra proceeds discounts after input +3%, proceeds −3%, conditional selling fee 2% and illustrative withdrawal 1.5%. The price screen cannot validate float filters, second bids, ownership or buyer funding. Different market names can share a buyer.

## Key results

- The shortlist included 13 distinct normal Mil-Spec contracts and 42 pairs with no common inputs or output market names. At 5% and 10% extra discounts the same pair led these 42. Its 20 materials and 60 distinct possible outputs avoid immediate reuse. Combined cost USD 3.27334. Model expected profit +0.54615 at baseline, +0.35518 at 5%, +0.16420 at 10%. Baseline probability of a positive combined result 28.7%, median −1.39598. Losing all proceeds from the largest single outcome contribution turns the baseline to −0.00932.
- Repricing this fixed pair using the later two public captures leaves all 20 inputs present at the same combined cost and about +0.5461 expected profit. Short replay only. No mature seven-day observation.
- A four-contract alternative uses 40 distinct inputs and 91 nonoverlapping outputs. Expected profit +0.6852, +0.4519 at 5%, +0.2186 at 10%. Removing one key outcome leaves +0.1297, but together with the 5% haircut results in −0.0758. The recipes are mutually exclusive with other alternatives that share inputs.
- For the older classified StatTrak control, reserve the highest order per output then consume the next eligible record for the realized outcome. The second contract's incremental value is −0.5868 or −0.1631 without replenishment, +0.4020 with full reset. At fixed buffered cost the two effective quotes must sum to at least USD 114.828 at mill precision. Do not infer a clock interval from this. Only one earlier authenticated book was available.
- The historical T+10 calibration used only matured leaders from days t−70 to t−11. On 235 dates the median absolute error increased from 5.19 to 5.76 percentage points. Keep the forecast out of the decision rule.

The public result excludes raw snapshots, listing identifiers, credentials and account data. The private package includes targeted read-only checks, prior timeline import and offline tests. Further decisions require actual second- and third-order observations, repeated supply checks and mature exit marks.

[Collection metadata](https://github.com/ByMykel/CSGO-API) · [Public maximum prices](https://docs.waxpeer.com/api/buy-order/buy-orders-snapshot) · [Order-level data](https://docs.waxpeer.com/api/buy-order/buy-orders-v2) · [Steam protection](https://help.steampowered.com/en/faqs/view/365F-4BEE-2AE2-7BDD)
