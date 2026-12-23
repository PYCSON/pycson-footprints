# PYCSON 3.6 · How much of a signal survives the next contract?

23 December 2026 · [Previous milestone](../2026-12-23-pycson-3.5/README.md)

This release separates the supply of qualifying inputs from the depth available to sell a second output. It also tests whether a strategy that waits for one or two replacements can detect the same events as a complete rebuild. The experiments use historical observations, without purchases, sales or realized returns. All values below are modeled USD per ten inputs. Times use UTC+8.

## Inverting the search

For each output price and wear interval, reserve eight or nine distinct inputs and solve for the admissible sum of normalized wear and the largest combined ask for the remaining slots. Integer cost bounds screen allocations. Per-collection cost frontiers retain the lowest and highest wear sums at each spend level. Two monotone frontiers can be joined by moving a pair of indices instead of constructing their full Cartesian product.

A condition selects one low-cost reserve for a specified interval and allocation. It can miss a different reserve that costs more but admits a more readily available replacement. The second pass checks actual wear, excludes all reserved IDs and recomputes the complete contract. A separate search rebuilds all ten inputs at every observation.

The independent screen excludes any possible Tec-9 output. It requires a positive second-order valuation, at least $0.010 of expected margin under the weakest stress, and a maximum 50% contribution to expected proceeds from any one output. Stresses include moving every exit to the third order with missing depth valued at zero, removing a further order at the most damaging exit, and a joint 25% decline in the leading contribution with a modeled 6% selling fee. The historical model multiplies input asks by 1.03 and base output bids by 0.936341. These thresholds are design choices.

## What the conditions bought us

Two overlapping material observations at 14:50 and 14:52 on 22 December yielded 40,643 listings across five grade and tracking pools. Using the higher ask and a nearby 14:52–14:53 depth panel gave 62,997 positive conditional budgets without Tec-9. Of these, 43,656 also passed the margin and concentration gates. No selected reserve had an observed substitute inside both its price and wear range. The smallest shortfall was $0.072 in the ordinary Mil-Spec pool. This is conditional on the selected reserves, price coverage and snapshot windows.

A separate same-run consumer-grade sample at 17:02 yielded 31 one-slot conditions with positive stress margin and no Tec-9, none with one cent of headroom. Two slots gave 346 strict conditions across 30 allocations. Only 43 admitted observed wear-compatible substitutes. The closest pair cost $0.063 against a $0.005 cap.

## Why the entire recipe still needs to be rebuilt

A controlled supply replay held the later 17:02 order panel fixed across seven earlier material snapshots. This deliberately uses later information and cannot measure contemporaneous trading returns. In the five modeled collections, six transitions contained 135 first sightings, 120 reappearances and 267 price cuts. The single-reserve matcher had no hits. Full rebuilding recovered the earlier 52 stress-positive profiles at 16:11. Of their selected input sets, 51 involved three or more arrivals or price cuts.

| Changes admitted at 16:11 | Stress-positive profiles |
| --- | ---: |
| Neither arrivals nor cuts | 0 |
| Arrivals including reappearances | 26 |
| Price cuts on existing materials | 20 |
| Both | 52 |

The separate sets overlapped in 17 profiles. The joint changes produced 23 additional profiles. All 52 still included Tec-9, and none passed on the following observation. Counting allocation labels as independent trades would substantially overstate capacity.

## The cost of using the same exit twice

A separate Danger Zone experiment joined each of seven material observations to the latest completed two-product depth panel, lagging by 134–613 seconds. The best baseline recipe reused the same ten listing IDs across all seven observations. A greedy shadow ledger selected one contract and required it to survive the next observation before excluding its inputs.

| Input and demand assumption | Incremental modeled EV |
| --- | ---: |
| First contract at second-order prices | +1.0344 |
| Second contract with ten fresh inputs, depth unchanged | +0.3525 |
| Third candidate after reserving twenty inputs, depth unchanged | −0.0945 |
| Second contract if the first consumes one unit at its realized exit and that unit does not return | −0.4244 |

Both second orders showed one remaining unit. Each output has a modeled probability of one half. With independent draws, two identical outcomes move the second sale to the third order. The four paths give combined EV of +0.6100 without replenishment, below the first contract alone. Under a common probability of full same-price restoration and otherwise fixed prices, the incremental EV crosses zero near 54.62%. This threshold is a sensitivity calculation. The archived observations show no identifiable depletion and recovery cycle for the leading three records. They cannot identify the waiting time.

## Observation protocol

The Windows workflow keeps separate baseline and strict ledgers. Each proposes at most one contract per round and confirms the same ten inputs at a later sample within 30 minutes. The strict ledger additionally reserves one unit at the second order for every possible exit, a deliberately conservative capacity test. The observation counter reports complete 24-hour windows only, breaks continuity across long gaps and never multiplies a short burst into a daily estimate. The historical seven-snapshot span was 46 minutes 32 seconds. The sustainable frequency remains unknown.

The private research bundle includes the input panels, local replay, integer range queries, two-contract outcome tree and a standalone report. Eighteen automated offline tests cover selection bounds, synthetic substitutions, inventory locking, observation gaps and mocked read-only sampling. No live account or Windows machine was used in this validation. No account details, raw order records or credentials are published.
