# PYCSON 2.8 · 2026-12-22

**Decision: continue observation only. Long-run profitability is unverified.** No executed transactions. No user credentials, private item identifiers, or raw market snapshots are included here.

[Protocol and starting point](METHOD.md)

## Test of executable depth

Five fresh public listing captures, one repeated payload, three overlapping pairs of distinct payloads. The last pair shared 42,524 eligible inputs. All later pricing is conditional on the earlier authenticated two-pass book. A lower public maximum can invalidate old quotes, but no unchanged maximum proves the second bid is still available.

One complete highest order removed per possible result. Each remaining order contributes at most one unit. Incompatible wear ladders are excluded. Separate contracts cannot share inputs. USD net expectations under the assumptions in METHOD.md.

| Group | One contract | Two combined | Single after another 2% decline | Threshold for reset between 30 hypothetical contracts |
|---|---:|---:|---:|---:|
| Classified ST | +1.0457 | +0.6770 | -0.0375 | 41.84% |
| Restricted | +0.4589 | +0.3476 | +0.0008 | 19.18% |
| Mil-Spec | +0.0261 | +0.0031 | +0.0060 | 17.85% |

The pair values are feasible solutions within the defined search. One ST subproblem hit a time limit. One restricted output only has a single remaining compatible order. Breaking symmetry by excluding its collection from the first of two furnaces improved the restricted feasible pair from +0.1906 to +0.3476. The 6% selling-fee rerun returned no fully priced positive single among five tested groups.

With full demand reset, greedy disjoint selection stopped after 2, 2, and 1 contracts respectively. This is not a capacity upper bound. The last group could be split into two jointly. None of the three pairs beat the corresponding best single in total expectation.

## Recovery observations

36 public maximum-price panels, 13:34:42–14:42:27 UTC+8, with gaps. Retaining the first of consecutive identical full panels leaves 22 observations and 378 drops. Of the 220 events with five minutes of clock follow-up, 83 returned within five minutes (37.7%), 51 were also reconfirmed within five minutes. 131 were last seen below at or beyond the cutoff and 6 straddled the cutoff. Median time to detect a return **among the 83 only** was 94 seconds. Retaining repeated panels instead gave 84/268. A wear-suffix subset excluding starred and souvenir names returned 19/83. No qualifying fall for the two key ST outputs. The sample is exploratory and clustered.

The threshold column assumes unlimited replacements at fixed cost, independent outcomes, and complete book reset with probability r between consecutive contracts. After each sale, the chosen output consumes one remaining order. Exhaustion has zero immediate liquidation value. Expected proceeds are computed by propagating the marginal distribution of spent orders for each output. The threshold solves for zero 30-contract expectation. At 1% worse proceeds the ST threshold rises to 57.87%. **Top-price returns cannot estimate r.** Even with perfect reset, exact 30-contract ST loss probability is 18.08%.

## Historical cross-check and next decision

An older 351-day ask-based study had 300 evaluable ten-day leaders. Positive marks fell from 221 to 108 under an extra 10% proceeds discount. Separate market, separate populations, no fill evidence.

The private research package freezes three new hypotheses at 14:36:48 UTC+8. The first new authenticated observation starting 7 or 10 days later within a six-hour grace window is used even when quotes are missing. No repricing of the original cost and no reselection on future information. Actual unlock depends on receipt. Measure real second- and third-order recovery, missing depth and supply turnover before considering repeated execution.
