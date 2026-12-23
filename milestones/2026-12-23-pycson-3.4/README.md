# PYCSON 3.4 · When to change the mix and when to pass

23 December 2026 · [Previous milestone](../2026-12-23-pycson-3.3/README.md)

The 3.3 wide search left one important question. If a single outcome drives expected proceeds, can changing the mix protect the edge when that outcome weakens?

This entry records an offline experiment and a prospective observation protocol. Monetary returns are modeled US cents per ten inputs. No purchases, contracts or sales were placed.

## 1. A false positive worth preserving

Across eight input groups and four overlapping windows on 22 December, the broad screen counted 3,476,930 paired observations, including repeat sightings. It used the higher input cost across observations, capped public output marks at the lower bid/ask observations and applied a further 10% haircut to modeled proceeds.

Six groups had no strictly positive baseline in the covered screen. Ordinary Mil-Spec retained the prior Tec-9 exclusion and lost all positive solutions when the largest contributing outcome lost half its proceeds. Ordinary Consumer Grade admitted feasible mixes even after losing the entire largest contribution. These were feasible lower bounds, with a remaining optimization gap.

We froze the four Consumer Grade selections and their original input costs, then repriced them using the later 17:02 China-time order panel.

| Modeled net EV per contract | Range across four windows |
| --- | ---: |
| Public marks after the single-outcome loss | +0.918 to +1.225 |
| Later first eligible order per output | +3.218 to +3.424 |
| Later second eligible order, missing valued at zero | −2.479 to −2.273 |

Outputs carrying **51.11% of total probability** lacked a qualifying second order at the later observation. The four windows shared listings and a mix pattern. Timing, coverage and depth changed together, so the experiment cannot isolate a causal effect or estimate a fill rate.

## 2. Reoptimize with eligible orders

A separate search on the 17:02 panel covered 848 Consumer Grade inputs, nine collections and 51 output variants. Every possible output required a qualifying second order. The model applies a 3% input buffer and multiplies proceeds by 0.97 × (1 − modeled selling fee) × 0.985.

The baseline maximum was +3.835 cents, with just 19.33% modeled probability of a profitable individual contract. One outcome carried 16% probability and 63.62% of expected proceeds. With a 25% cut to that outcome and a 6% selling fee together, the baseline mix retained about +0.265 cents.

Each fixed mix gives an affine expected value in the stressed output mark. Reoptimizing at interval endpoints and splitting when the winning slopes differ recovers the upper envelope on a 0.001 USD grid. With other marks fixed and a 0.00050 wear-boundary margin, the following are conditional breakpoints for that panel.

| Modeled selling fee | First strictly positive mark (USD) | First mark clearing one cent (USD) |
| --- | ---: | ---: |
| 2% | 0.522 | 0.595 |
| 6% | 0.570 | 0.640 |

At 2% the best positive allocation changed from 8/1/1 to 6/2/2 below 0.549 USD. At or below 0.521 USD the model passes. Complete loss of the critical outcome remained unprofitable even after reoptimization.

## 3. Prospective test

Recompute thresholds per observation. Require positive results under additional cancellation, third-order depth with missing proceeds set to zero, an outcome shock, a fee shock and the combined shock. Flag one cent of combined-stress margin separately. Seek a second observation of the same ten inputs within 30 minutes. Freeze confirmation costs, prevent reuse within a run and revalue after at least 168 hours.

These are research filters. The candidate shortlist can miss feasible combinations. Observed orders may share buyers. Live execution, capital turnover and persistent out-of-sample profitability remain open.
