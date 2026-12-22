# Reproduce the pricing scenarios · 离线复算

[English](README.md) · [中文](README.zh-CN.md) · [evidence.json](evidence.json)

Download the JSON file into an empty directory. Save the code below as `check.py` alongside it and run `python check.py` with Python 3.10 or later. It reads one local file. It uses no third-party packages, credentials or network requests.

将汇总文件与下方代码放在同一目录，代码另存为 `check.py`，运行 `python check.py`。脚本只验算公开数字。它无法重建未公开的订单原文、资产清单或真实成交过程。

## Inputs and interpretation

- Prices and input totals are integer thousandths of a US dollar. Each fee in basis points uses a denominator of 10,000. Weights follow the order of the four entries in `books`.
- Compute the weighted quote, then apply the price haircut, sale fee and withdrawal fee in succession. Subtract the buffered input cost. The return denominator is that same buffered cost.
- For the Glock-only scenario, replace exactly one output's quote. The second row may have the same buyer. The projected return assumes one tradable output and ignores settlement, fixed costs and elapsed time.
- For earlier subset checks, `forward` and `late` correspond to 09:41 and 09:43 in Shanghai. Each count refers to a selected set of 127 overlapping combinations. The JSON contains their totals only.
- File fingerprints identify the local versions used for this record. They support comparison by someone holding the original files. They cannot independently authenticate the venue, capture time or completeness.

## Standard-library check

```python
from decimal import Decimal as D, ROUND_HALF_UP
from pathlib import Path
import json

report = json.loads(Path(__file__).with_name("evidence.json").read_text("utf-8"))
books = report["books"]
assert [b["item"] for b in books] == ["AK-47", "AWP", "Glock-18", "M4A1-S"]
for b in books:
    assert b["rows_each_pass"] == b["common_order_count"] == b["null_only"] + b["identified"]
    assert b["top"] >= b["second"] > 0
assert sum(b["common_order_count"] for b in books) == 32
assert sum(b["null_only"] for b in books) == 31

rates = {k: D(v) / 10000 for k, v in report["assumptions_bps"].items()}
conditions = {
    "top": (set(), "sell_base"),
    "glock_second": ({"Glock-18"}, "sell_base"),
    "all_second": ({b["item"] for b in books}, "sell_base"),
    "top_sell_6pct": (set(), "sell_high"),
}

for name, case in report["cases"].items():
    weights = [D(i) / 100 for i in case["weights_pct"]]
    assert len(weights) == 4 and sum(weights) == 1
    cost = D(case["input_sum"]) / 1000 * (1 + rates["input_buffer"])
    assert cost == D(case["buffered_cost_usd"])
    for mode, (switch, fee) in conditions.items():
        prices = [D(b["second" if b["item"] in switch else "top"]) / 1000 for b in books]
        gross = sum(w * p for w, p in zip(weights, prices))
        net = gross * (1 - rates["quote_haircut"]) * (1 - rates[fee])
        profit = net * (1 - rates["withdrawal"]) - cost
        roi = profit * 100 / cost
        expected = case["scenarios"][mode]
        assert profit.quantize(D("0.000001"), ROUND_HALF_UP) == D(expected["expected_net_usd"])
        assert roi.quantize(D("0.0001"), ROUND_HALF_UP) == D(expected["roi_pct"])
        print(name, mode, f"USD {profit:+.2f}", f"{roi:+.2f}%")
```

## Expected output

```text
A top USD +1.29 +2.52%
A glock_second USD -4.76 -9.30%
A all_second USD -5.18 -10.13%
A top_sell_6pct USD -0.85 -1.66%
B top USD +0.83 +1.60%
B glock_second USD -2.94 -5.64%
B all_second USD -3.26 -6.25%
B top_sell_6pct USD -1.33 -2.55%
```
