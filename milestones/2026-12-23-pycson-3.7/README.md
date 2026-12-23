# PYCSON 3.7 · When one missing input erases the margin

23 December 2026 · [Previous milestone](../2026-12-23-pycson-3.6/README.md)

This experiment asks how much search depth helps, how a candidate fails as supply changes, and whether a modeled surplus survives funding and settlement. There were no purchases, sales or withdrawals. All amounts are modeled USD per ten inputs. Observation times use UTC+8.

## Discovery and repricing

Six public listing snapshots formed three chronological pairs. The first pair contained 1,585,020 and 1,568,131 rows. We retained 891,109 listings with matching identity, eligible delivery and consistent inspected properties across the pair. Excluding any collection and tier capable of a Tec-9 output left 690,960 inputs across eight separate rarity and StatTrak groups. The schema excludes souvenirs and five-item contracts. Every basket uses ten distinct listings within one group.

For each pair we used the higher observed input price. We capped the lower of two public maximum bids at the lowest observed asking price for that output. Duplicate bid snapshots were discarded. These are reference marks. A maximum does not reveal the next order, buyer concentration, filter eligibility or the future price at unlock. The order-level experiments on the older seven rounds use a different data source.

Search partitions the mean normalized wear into regions of constant output condition. Each collection has weight equal to its share of the ten inputs, split uniformly across that collection's outcomes. Outputs within 0.0005 of a wear boundary are excluded. An integer branch-and-bound solver optimized the funding-adjusted objective over fully priced baskets. Independent rational arithmetic checked all eight initial group winners and the two later Classified winners.

## What extra material depth bought

The baseline scenario assumes 3% input contingency, 2% seller fee, 3% output haircut, 3.9% plus $0.35 funding cost and 1.5% plus an assumed $1 withdrawal charge. For a single contract with the exact buffered outlay credited, the modeled surplus is 0.936341 times marked gross proceeds less 1.07017 times input asks less $1.35. Idle cash costs, minimums, FX, funding access and opportunity cost depend on the account. The relaxed objective is an upper bound when minimums bind. Only the normal Classified group cleared zero in the first pair.

| Listings per exact market name | Eligible inputs | Best modeled net |
| --- | ---: | ---: |
| 1 | 754 | −4.3409 |
| 5 | 3,702 | −1.6178 |
| 10 | 7,234 | +0.6601 |
| 50 | 28,795 | +1.0494 |
| All | 90,074 | +1.1653 |

Each row was reoptimized to its bound on the same panel. This is a single depth ablation. It does not establish that a depth of ten will work on another day.

## Frozen basket and dynamic repair

| Listing pair | Original items matched | Reoptimized ask | Weighted gross | Modeled net |
| --- | ---: | ---: | ---: | ---: |
| 10:34:04–10:35:00 | 10 | 81.871 | 96.25895 | +1.1653 |
| 10:37:41–10:38:24 | 10 | 81.860 | 96.25895 | +1.1771 |
| 10:44:56–10:45:41 | 9 | 83.464 | 96.25895 | −0.5395 |

The break-even input sum was $83.0196. On the last pair, keeping nine inputs and replacing the missing one with the same market name yielded −$2.9088. Permitting any single replacement yielded −$1.1197. A full rebuild retained six originals. The outcome mix and marked gross stayed constant across the three best baskets. Higher input costs explain this change. A missing listing does not establish a fill or the exact time of disappearance.

Removing the initial ten and solving for a separate fully funded second basket yielded −$2.7101 in the same group. Removing the dominant collection gave −$3.7269. Raising the wear guard to 0.001 still gave +$1.1372. Neither the independent second basket nor the fixed-basket capital stress is a joint portfolio optimum.

## Settlement and depth

The favorable first basket lost money on 60% of the outcome mass. A further 1.29% reduction in weighted proceeds would have consumed its margin. Moving the seller fee to 6% gave −$2.5135 even after reoptimization. With one buffered stake and identical future baskets assumed available, the probability of funding five serial attempts without a top-up was 28.48%. This finite-state stress uses independent draws and a fixed exit date. It cannot estimate actual opportunity frequency.

The earlier seven military-grade observations used the second matching order. Repricing 55 one- or two-input removals gave 48 different replacement baskets. All passed the internal 2% seller-fee scenario with 3% input buffer. None remained positive with another 1.5% proceeds haircut. Overlapping replacements cannot be counted as separate trades.

The Windows research tool rotates input names, rechecks availability, excludes own bids, reserves hypothetical order capacity, separates platform turnover from cash withdrawal and supports delayed repricing after 168 hours. 26 offline and simulated-transport tests passed. Live account-dependent verification and future settlement remain outstanding. No credentials, listing identifiers, account records or raw responses are included here.

[Listing snapshot](https://docs.waxpeer.com/api/buy-items/prices-snapshot) · [Maximum bids](https://docs.waxpeer.com/api/buy-order/buy-orders-snapshot) · [Order filters](https://docs.waxpeer.com/api/buy-order/buy-orders-v2) · [Seller fee](https://waxpeer.com/faq/fees-sell) · [Deposit fees](https://faq.waxpeer.com/faq/fees-deposit) · [Withdrawal fees](https://faq.waxpeer.com/faq/fees-withdraw) · [Hold balance](https://waxpeer.com/faq/hold-balance) · [Steam trade protection](https://help.steampowered.com/en/faqs/view/365F-4BEE-2AE2-7BDD)
