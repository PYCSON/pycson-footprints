# Depth stress test · 22 December 2026

[Parent study](README.md)

The 2.9 study used public quotes for new market names. This follow-up uses a historical two-pass order book covering 50 market names and 937 surviving inputs. Only 267 inputs belong to the normal Mil-Spec subset in the main experiment. All figures are hypothetical net USD per contract. No purchases, sales or account data are included.

## Stress model

Reserve the best eligible record for each possible output and count one unit per remaining record. Include anonymous quotes without assuming independent buyers. Apply the existing 3% input buffer, 0.936341 proceeds factor and 0.0005 wear guard. A shock to one output cuts its quote from rank two to rank three. Missing deeper bids receive zero proceeds in that stress state.

Within each wear interval, the loss for output i equals its probability times its net price drop. We subtract the k largest losses from baseline expected profit. The mixed integer program represents their sum as the minimum over nonnegative t of k times t plus the sum of positive parts of loss_i minus t. Each listing can enter once. After solving, we recompute wear with rational arithmetic and enumerate shock sets on the chosen plan.

| Net expectation | Baseline maximizer | Three-output stress maximizer |
| --- | ---: | ---: |
| No extra deletion | +0.026147 | +0.016828 |
| Worst one | +0.007795 | +0.011865 |
| Worst two distinct | -0.007093 | +0.007652 |
| Worst three distinct | -0.014646 | +0.003438 |
| Worst four distinct | -0.018204 | -0.000338 |
| Worst two including repeats | -0.012056 | -0.010701 |

All 220 distinct triples remain positive on the selected 12-output plan. Two of 78 two-loss scenarios turn negative when the same output can lose two records. Reoptimizing over the 267 inputs with that stronger requirement yielded no positive solution. Scenario counts carry no empirical probability. A further 1% haircut on stressed proceeds erases the three-output margin.

Removing each selected input separately and reoptimizing before purchase yielded ten positive three-shock replacements. Repricing the same solution on an earlier book and rerunning the search on two larger overlapping supply pools supported the same three-shock value. These checks reuse observations and cannot establish persistence.

## Sequential control

With the classified StatTrak control and no replenishment, greedy allocation of two contracts yielded +0.670786 in total. Jointly allocating 20 distinct inputs and requiring each contract to be positive on its own yielded +0.676966. Both trail the best single contract at +1.045732. Optimizing material assignment recovered only 0.00618.

The offline timing test now removes the hypothetical consumed record by its session-local tag if it is still present. It reports first positive incremental value and a second consecutive positive observation. It stops on missing quotes, session changes and observation gaps over 20 minutes. No refill time or live trading cadence has been established.
