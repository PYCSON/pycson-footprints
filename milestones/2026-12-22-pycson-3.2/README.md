# PYCSON 3.2 · Independent inputs and a zero-proceeds stress test

22 December 2026 · Follow-up to [3.1 order-level verification](../2026-12-22-pycson-3.1/VERIFICATION.md)

We tested whether a ten-input mixture retains positive modeled net value after assigning zero proceeds to every Tec-9 result. This is an offline study of one day of observations. No purchases, contracts or sales took place.

## A feasible single contract

One mid-tier panel had 267 ordinary inputs and 14 quoted output variants. Three different objectives produced recipes with no possible Tec-9 output under the model. Select the second eligible order separately for each outcome, after checking wear. Each further deletion removes one order across the whole book, chosen to hurt the weighted expectation as much as possible. Two deletions can hit the same outcome.

| Objective | Second | One further deletion | Two further deletions | All use third | 6% sale fee, second |
|---|---:|---:|---:|---:|---:|
| M · highest base value | +2.6147 | +0.7795 | −1.2056 | −2.8738 | −1.4985 |
| R · highest worst case after one deletion | +1.6828 | +1.1865 | −1.0701 | −0.8110 | −2.8170 |
| D · highest worst case after two deletions | +2.0434 | +1.0509 | −0.5035 | −0.9685 | −1.9579 |

All entries are US cents per contract. Input prices carry a 3% buffer. Gross proceeds are multiplied by 0.97, one minus the sale fee (base 2%), and 0.985. Each collection gets its share of the ten inputs and divides that probability equally across its outputs. Wear is normalized per input, averaged and mapped into each output range. The numerical search uses guarded wear regions and integer optimization. A separate rational calculation checked the selected recipes and enumerated adverse allocations of zero to three further deletions.

## Can it repeat?

Using M first leaves a negative best second contract in this panel. Joint optimization instead found two disjoint batches. The first returned +0.02095 cents in expectation. The second retained at least +0.02546 cents in expectation after removing the order used by any one realized output of the first. This assumes no other withdrawals. Their combined expected value was +0.13068 cents. A hypothetical round-down of each net receipt to the nearest mill turns the first negative. Actual settlement rounding remains unverified.

## Expanded low-cost screen

Seven input snapshots covered 234,756 distinct listing labels across 16 collections. A price and wear frontier search tested 16,556,375 collection allocations summed over snapshots, including repeated allocations, within a raw ten-input cost cap of USD 0.260. The experiment used a single later panel of 51 order books. This tests input sensitivity and cannot establish simultaneous availability.

- Requiring a qualifying second bid for every non-Tec-9 outcome gave no positive value in any of the seven snapshots.
- Crediting zero for every gap as well as every Tec-9 yielded weak positive candidates at two times. Both winners used the same ten inputs. After consuming those labels once, the replenishment simulation found no repeat.
- Allowing Tec-9 proceeds in the comparison simulation produced one later positive batch after 22 minutes and 6 seconds between observations. It used four newly seen labels and two repriced inputs. The observation interval does not establish a sustainable cadence.

## Remaining validation

The new read-only observer can track repeated listings, changes of price, distinct batches, and sign changes at the second and third eligible bids. It separates left-censored, unrecovered and continuously positive samples. A second mode freezes initial costs and reprices the same outputs at the first observation at least 168 hours later. Actual [Steam trade protection](https://help.steampowered.com/en/faqs/view/365F-4BEE-2AE2-7BDD) runs from receipt. [Waxpeer selling fees](https://faq.waxpeer.com/faq/fees-sell) depend on app connection.

Even assuming independent draws, frozen prices and unlimited replenishment, a discrete convolution for M gives a 34.16% probability of a cumulative loss over 100 contracts. The historical search and evaluation share data. Long-run profitability, executable capacity and settlement remain unverified. Twelve offline client tests passed, including mocked data collection and delayed repricing. Windows and live credentialed requests still require local validation.

Only aggregate conclusions are published here. Raw snapshots, listing and account identifiers, credentials and local reports are excluded.
