# Why 31 of 32 buy orders disappeared

**PYCSON 2.2–2.5.3 · 22 December 2026 · Read-only CS2 market research**

[中文完整记录](README.zh-CN.md) · [Aggregate data](evidence.json) · [Offline arithmetic check](REPLAY.md)

A four-item lookup returned 32 buy orders in each of two passes. The analyser kept one, an AK-47 bid at $25. It discarded the highest bid for **every** item. An instrumented run showed why. All 31 rejected records had a null buyer identifier as their only recorded fault.

That distinction changed the research question. We could now estimate a price for each possible output, but could verify only one buyer identifier. In a sensitivity test, moving **just the Glock** from its first quote to its second turned a projected **+$1.29 into −$4.76** for contract A. Contract B also turned negative.

**Decision** — Archive this as a data-quality milestone. The revised implementation passed offline checks. No orders were submitted and no proceeds were realised. The next study must measure whether the bids persist.

## The path to the discrepancy

The project owner defined the research goals, ran the Windows client locally and returned sanitised diagnostics. AI-assisted development covered the search experiments, client, rejection reporting, replay and regression tests. The owner's question about whether the program itself had rejected good data prompted the second capture.

All times below are Shanghai time (UTC+8). Version numbers refer to this research sequence, separate from the earlier V-series engineering archive.

| Stage | What changed | What the evidence showed |
| --- | --- | --- |
| 2.2 · 09:01–09:07 | Rechecked individual listings, then tested replacement material for ten-input contracts. | Of 1,294,389 rows in the first snapshot, 270,460 passed the initial item checks. Only 16 of 50 previously selected inputs could be matched again. Disappearance alone cannot distinguish a sale from a delisting or an offline seller. |
| 2.3 · 09:36–09:44 | Added distinct replacement assignment, loss constraints and repeated-output stress tests. | Eight candidates were fixed for review. One lacked an input at both rechecks. Seven survived with 70 distinct inputs, giving 127 non-empty subsets. |
| 2.4 · 09:58–10:04 | Compared item checks, public bid summaries and venue-specific historical sales. | Summary prices could not explain order restrictions or remaining size. The Glock had just two recorded sales in the prior 30-day sample and four in 90 days. These windows overlap. |
| 2.5 · 10:17–10:19 | Rechecked 20 inputs for two contracts. Added two passes over public orders and a separate check of the user's open orders. | The input sums were $49.631 and $50.711. Delivery and lock status remained unverified. |
| 2.5.1 · 11:24 | A masked local input window distinguished missing paste data from an HTTP rejection. The first successful report took 19.49 seconds. | The four books returned 8, 11, 3 and 10 rows per pass. Only one row survived. This file did not preserve rejection reasons. |
| 2.5.2 · 11:45 | Recorded a primary reason, additional field checks and per-book ID overlap. | The 21.86-second run explained all 31 exclusions in that sample. Two uploaded copies were byte-identical and counted once. |
| 2.5.3 · offline | Split price evidence from buyer identification. Added an offline replay and a second-quote stress test. | The live capture came from 2.5.2. The 2.5.3 client still needs a fresh authenticated read. |

## A replacement can exist and still lose money

Across five earlier ten-item selections, re-optimising missing inputs left only the normal Restricted case positive under the initial stress assumptions, at about +$0.17.

The first replacement test kept the output distribution fixed and used a limited list of alternatives. Each individual missing slot could be covered in both example contracts. When three slots were missing, only **52/120** and **20/120** cases retained positive modelled value. These are enumerated scenarios, not estimates of fill probability.

In a later snapshot, six inputs in one Restricted-grade example had disappeared. Selecting cheap replacements independently produced no assignment of six distinct assets. Global assignment found 216 combinations preserving the outputs. The best still lost about **$0.65** on paper. This separated the problem of completing a contract from the problem of completing it profitably.

The 09:36 listing snapshot had 1,294,666 rows. Of 270,306 rows passing the initial filter, 267,409 matched the 09:07 snapshot and 265,953 remained after collection exclusions. Under the 6% sale fee, no priced candidate in the five tested groups combined positive expectation with full recovery in its worst branch. One group needed a tighter bound after the original search hit its node limit. This conclusion is limited to the specified sample and constraints.

The two later rechecks of the seven selected contracts used the same 127 subsets. The table counts positive modelled outcomes across those subsets. The price model increased input cost by 3% and reduced sale prices by 3% before fees. The repeated-output penalty applies to copies beyond the first of each output.

| Assumed sale fee | Extra haircut on repeats | Withdrawal | 09:41 | 09:43 |
| ---: | ---: | ---: | ---: | ---: |
| 2% | 0% | 0% | 127 | 127 |
| 2% | 5% | 0% | 89 | 84 |
| 2% | 5% | 1.5% | 18 | 17 |
| 6% | 0% | 0% | 0 | 0 |

The first recheck used a bid payload timestamped before candidate selection. The second payload was later. These selected subsets share inputs across comparisons and cannot establish a market-wide success rate.

## What the second capture established

Each row below is a StatTrak™ item. Quote amounts are USD. Both passes had matching price lists and the same order-ID sets within each book. The table counts each book once.

| Output | Rows per pass | IDs in both passes | Null buyer | Identified | Highest | Second |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| AK-47 Asiimov · Well-Worn | 8 | 8 | 7 | 1 | 65.610 | 65.460 |
| AWP Neo-Noir · Field-Tested | 11 | 11 | 11 | 0 | 50.075 | 49.924 |
| Glock-18 Gold Toof · Well-Worn | 3 | 3 | 3 | 0 | 41.327 | 25.188 |
| M4A1-S Vaporwave · Field-Tested | 10 | 10 | 10 | 0 | 69.683 | 68.627 |
| **Total** | **32** | **32** | **31** | **1** | | |

The old filter required a non-empty buyer string even for price discovery. A separate diagnostic compared two null values and incorrectly displayed a positive identity match. The operator could see a reason to discard the row and an apparent buyer match at the same time.

| Evidence | 2.5.3 treatment |
| --- | --- |
| Same unique order in both passes, consistent conditions, valid quantities and a matching buyer identifier | Eligible for single-item pricing and distinct-buyer checks after wear matching and own-order exclusion. |
| Same checks, but the buyer is explicitly null in both passes | Retain a reference quote. Buyer identity stays unknown. It cannot increase the identifiable buyer count or support a two-buyer assignment. |
| Missing buyer field, blank or malformed identifier, incompatible conditions, own order or ambiguous order match | Exclude and record why. Missing required prices leave the corresponding estimate undefined. |

The diagnostic cannot explain why the venue returned null. It also omits the mapping from each anonymous price to its order ID. A historical replay can compare price levels but cannot establish unchanged per-order prices. The matching counts at 11:24 do not prove that those earlier records had identical causes.

## How much one bid mattered

The two scenarios use materials observed roughly 87 minutes before the diagnostic. The four output weights in table order are 10/10/40/40% for A and 25/25/25/25% for B. The base assumptions include the two 3% adjustments, a 2% sale fee and 1.5% withdrawal. The last row changes only the sale fee relative to the first.

| Scenario | A · expected net / cost return | B · expected net / cost return |
| --- | ---: | ---: |
| Highest quotes | +$1.29 / +2.52% | +$0.83 / +1.60% |
| Only Glock falls to the second quote | −$4.76 / −9.30% | −$2.94 / −5.64% |
| Second quote on all four | −$5.18 / −10.13% | −$3.26 / −6.25% |
| Highest quotes with 6% sale fee | −$0.85 / −1.66% | −$1.33 / −2.55% |

The Glock gap was $16.139. Its 40% weight in A made the contract more sensitive to that gap. The next row in a book can belong to the same buyer. With identified buyers alone, only 10% of A's output probability and 25% of B's were covered. Neither contract had enough evidence for a complete identified-buyer estimate.

## Verification and open work

- Replayed the 2.2 material checks. Compared two constrained solvers with exhaustive small cases in 300 checks. Reproduced both 127-subset summaries byte for byte.
- Compared buyer assignment with exhaustive enumeration in 250 generated cases. Re-ran the 2.5 series filtering, client and diagnostic checks, including four new tests for null identity and the historical sample shape.
- Replayed both reports in Chromium and checked fee switching, wear filters, export, mobile layout and distinct-buyer assignment. Synthetic test IDs never serve as evidence of historical identity.
- The [public arithmetic check](REPLAY.md) reproduces the aggregate scenarios. Raw market exports, identifiers, credentials, private strategy code and local logs remain outside this archive.

**Next experiment, proposed** — Capture fresh input prices and two-pass quotes close together, repeat at predefined intervals, and record how often the best quote survives. Reprice after the top bid disappears and with less favourable fees. Track incomplete input sets and unknown buyer coverage separately. These tests still leave delivery, settlement, time to sale and realised returns unmeasured.

[Waxpeer order-book reference](https://docs.waxpeer.com/api/buy-order/buy-orders-v2) · [Public bid snapshot](https://docs.waxpeer.com/api/buy-order/buy-orders-snapshot) · [Project archive](../../README.md)
