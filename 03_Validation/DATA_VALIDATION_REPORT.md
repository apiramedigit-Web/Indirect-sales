# Data Validation Report

> **This report is OPEN. It has no result yet.**
>
> Nothing has been executed from this pack. The figures below are the canonical
> project's recorded outcomes from **21 October 2026**, quoted as the baseline a fresh
> run must be compared against — not as today's result.

---

## 1. How to produce a real result

```bash
cd "C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales"
python validate_indirect.py 2>&1 | tee "...\05_Evidence\EXECUTION_LOGS\2026-12-31_validate_indirect.log"
```

Then fill section 3 and change the status at the top of this file.

---

## 2. Baseline — 21 October 2026

### 2.1 Snapshot

| | |
|---|---|
| Marketplace | UK, `market_place = 23` |
| Accounts | LEDSone (`sub_source` 8), DC Voltage (`sub_source` 6) |
| Campaign types | SP + SD, SB excluded |
| Period | 2026-10-01 → 2026-10-18 |
| Read at | 2026-10-21 15:36:30 |
| Reports loaded | 10 |

### 2.2 Incoming Indirect Sales totals

| Measure | Both accounts | DC Voltage only | Before SD exports |
|---|---|---|---|
| Target ASINs with incoming sales | **662** | 356 | 292 |
| Relationships | **812** | 432 | 355 |
| Orders | **718** | 392 | 338 |
| Sales | **£15,724.70** | £8,019.80 | £7,223.50 |
| Unique source ASINs | **547** | 293 | 245 |

**Additive check: PASS.** Each column is larger than the one to its right on every
measure. Adding reports added rows; it never restated earlier ones.

### 2.3 Grain de-duplication

| | |
|---|---|
| Source rows | 359 |
| Relationships after summing at grain | **355** |
| Relationships split across date spans | 4 |

**PASS** — a split relationship is one line, not two.

### 2.4 Business Report join

| | |
|---|---|
| Rows read with the spanning lookup | **796** |
| Rows a per-row join would read | 1,130 |

**PASS** — the lookup is once per `(account, ASIN)`, not per relationship. A per-row join
would multiply one ASIN's total across every source row.

### 2.5 Purchased Product report — absence re-checked

| Check | Result |
|---|---|
| Matching columns in `order_management_copy` or `ledsone` | **0** |
| Ad-attribution fact tables matching `purchas\|halo\|attribut` | **0 of 40** |
| `ad_groups.extended_data` jsonb keys | **none** |

**Absence confirmed.** This check runs on every execution; a non-zero result is the
signal that BLK-01 has cleared.

### 2.6 Attribution settling

| Date | Rows held on 19 Oct |
|---|---|
| 17 Oct | 16,090 |
| 18 Oct | 9,247 |
| 19 Oct | 2,839 |

**PASS** — recent days are visibly incomplete, which independently confirms the PDF's
7-day drop rule.

### 2.7 Indirect signal that survives the blocker

| | |
|---|---|
| Advertised ASINs in scope | 2,611 |
| With ad orders exceeding own Business Report units | **245** |

Indirect sales are real and material. The purchased ASIN still cannot be named.

---

## 3. Current run — NOT YET PERFORMED

| Check | Baseline | Today | Verdict |
|---|---|---|---|
| Snapshot period | 2026-10-01 → 2026-10-18 | — | — |
| Target ASINs with incoming sales | 662 | — | — |
| Relationships | 812 | — | — |
| Orders | 718 | — | — |
| Sales | £15,724.70 | — | — |
| Source ASINs | 547 | — | — |
| Grain dedup | 359 → 355 | — | — |
| Business Report rows | 796 | — | — |
| Purchased ASIN columns found | 0 | — | — |

**Expect the figures to differ.** The window end moves with the extraction date, so a
fresh extraction covers a different period. A difference is not a failure; an
*unexplained* difference is.

---

## 4. What a fresh run must not show

| Red flag | What it would mean |
|---|---|
| A percentage where sales are zero | A fabricated figure has entered the page |
| Incoming totals appearing in Overview KPIs or campaign ACoS | Double counting — the guard has broken |
| A spend or ACoS column at incoming grain | Spend allocated to a purchased ASIN |
| Business Report rows ≈ 1,130 | The spanning lookup has become a per-row join |
| Relationships = source rows exactly | Grain de-duplication has stopped working |
| Non-zero purchased-ASIN columns | **Good news** — BLK-01 has cleared. Update the register. |
