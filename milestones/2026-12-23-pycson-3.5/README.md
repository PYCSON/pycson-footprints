# PYCSON 3.5 · Diversification, replenishment and the capacity of a signal

23 December 2026 · [Previous milestone](../2026-12-23-pycson-3.4/README.md)

## What changed

We separated three quantities that are easy to confuse in a large search. How many collection allocations look attractive? How many avoid dependence on a single output? How many can be supplied with disjoint materials? We also tested whether new listings or repricing of existing listings drove a short historical window.

All timestamps use China time. Values are modeled US cents per ten inputs. This is a retrospective study with zero transactions. The newly requested seven-round observation is separate from the archived seven market snapshots used here. Only methods and aggregate results are public.

## Same-panel evidence

The baseline reserves the highest eligible order and marks each output to the next one. Inputs cost 1.03 times the displayed price. Baseline proceeds use a multiplier of 0.936341. We take the lowest of a move to third orders with missing prices marked to zero, a further single cancellation, and a joint 25% cut to the largest probability-weighted output contribution plus a modeled 6% selling fee. A positive floor means this set of stresses passed. Complete loss of an output is a separate test.

| Panel | Materials | Positive baseline allocations | Positive at third orders | Positive stress floor |
| --- | ---: | ---: | ---: | ---: |
| 22 Dec 14:53, ordinary Mil-Spec | 267 | 477 | 0 | 0 |
| 22 Dec 17:02, ordinary Consumer Grade | 848 | 200 | 56 | 4 |
| 23 Dec 08:26, ordinary Mil-Spec | 546 | 0 | 0 | 0 |

On the Consumer Grade panel, the smallest dominant-output share among the four survivors was 53.23%. Under a 50% ceiling, the best floor was −0.043 cents. A one-mill input cost improvement would clear zero under otherwise unchanged conditions. The improvement alone would still leave less than one tenth of a cent.

Removing either of two specific listings independently eliminated every stress-positive solution after reoptimization. Increasing the wear-boundary margin from 0.00050 to 0.00100 reduced the count from four to one.

## A burst with capacity one

We held the **later 17:02** order panel fixed and varied only the archived input market across seven observations from 15:48 to 16:35. This deliberately uses future information to isolate material effects. It cannot establish execution at the earlier times.

The number of stress-positive allocations was 0, 0, 0, 52, 0, 0, 0. At 16:11, twelve of the 52 held the largest contribution to at most 50%. All 52 still depended most on the same output. The strongest floor fell from +1.295 to +0.476 cents under the 50% ceiling. At 40% it was +0.237 cents. All three selected variants failed a complete loss of the critical output.

Removing first appearances left 20 feasible allocations. Reversing price cuts on existing listings left 26. Applying both restrictions left zero. Requiring the next observation to retain the inputs at the higher of the two prices also left zero.

### Can any two allocations coexist?

Within each wear and order-filter interval, a collection-count vector fixes the output distribution and eligible marks. We derived an integer maximum input budget for each qualifying vector. For each pair, including repeated vectors, we pooled both budgets and upper wear limits and required twenty distinct listings in the combined collection counts. This relaxes the original two-contract problem.

- 1,378 unordered pairs were tested.
- 1,366 failed a supporting-line lower bound on combined cost.
- The remaining 12 failed a minimum-wear dynamic program under the pooled budget.

One feasible solution and zero feasible pairs establish **capacity one** in this conditional experiment, even before charging for shared order depth. The same test ruled out all ten pairs of the four survivors in the 17:02 panel.

## Sequential public screening and the overnight control

A separate screen used contemporaneous public quotes for selection across 16 collections and 16,556,375 profile visits with repetitions. It searched minimum-wear cost frontiers, which can omit higher-wear opportunities. The next observation had to retain the same ten inputs and a positive strategy score. Confirmed inputs were removed from subsequent searches within each policy.

The headline and 35%-contribution-capped policies each produced five next-observation confirmations. Repricing at the later order panel with missing second orders marked to zero left one positive and zero positives respectively. None had full later second-order coverage. Missing observations may reflect panel coverage. No historical fills are inferred.

Holding the earlier Mil-Spec materials fixed and switching to the following morning’s order book raised the optimized baseline from +2.615 to +3.387 cents. With the morning materials it was −5.186 cents. The material panels differ in coverage. This motivates tracking replenishment and repricing separately.

## Next evidence needed

Observe actual contemporaneous depth at discovery and confirmation, track repeat listings and price changes separately, then revalue frozen costs after the predefined observation lag. Consistent positive results across independent windows, buyer liquidity and realized turnover remain unverified.
