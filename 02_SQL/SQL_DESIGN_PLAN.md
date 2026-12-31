# SQL Design Plan

> ## No SQL file is written in this folder. That is deliberate.
>
> The queries for this workflow already exist, are validated, and are under version
> control in the canonical project. Copying them here would create a second set that
> ages the moment the originals change — the exact failure
> [`../01_Discovery/DUPLICATE_TRUTH_ASSESSMENT.md`](../01_Discovery/DUPLICATE_TRUTH_ASSESSMENT.md)
> exists to prevent.
>
> This file points at them and explains how they fit together.

---

## 1. Where the SQL lives

| Script | Location | What it does |
|---|---|---|
| `extract_indirect.py` | `eBay_Final_Output_Sales\10_Indirect_Sales\` | Read-only `SELECT`s → `data/indirect_dataset.json`. 25 KB — the main extraction. |
| `read_reports.py` | same | Reads the uploaded Amazon console exports → `data/reports.json` |
| `read_owners.py` | same | Portfolio owner and category → `data/owners.json` |
| `db_units.py` | same | Business Report units → `data/db_units.json` |
| `validate_indirect.py` | same | SQL reconciliation + page structure checks |
| `import_action_log.py` | same | Action log import |

---

## 2. Pipeline

```
ledsone warehouse (read-only, tech_user)
        │
        │  extract_indirect.py      read_owners.py      db_units.py
        ▼                                 │                  │
  data/indirect_dataset.json       data/owners.json   data/db_units.json
        │                                 │                  │
        └─────────────┬───────────────────┴──────────────────┘
                      │
   Amazon console exports ──> read_reports.py ──> data/reports.json
                      │
                      ▼
              build_indirect.py
       template/indirect_template.html
                      │
                      ▼
        indirect-sales-analysis.html  (15.9 MB)
                      │
                      ▼
          11_Indirect_Sales_App/public/
          index.html + dashboard.html  ──> Vercel
```

---

## 3. Run order

```bash
cd "C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales"

python extract_indirect.py     # read-only SELECTs -> data/indirect_dataset.json
python read_reports.py         # uploaded console exports -> data/reports.json
python build_indirect.py       # template + dataset -> indirect-sales-analysis.html
python validate_indirect.py    # SQL reconciliation + page structure
```

`extract_indirect.py` reads `WLP_SOURCE_DB_URL`. **Nothing writes to any database.**

---

## 4. Design constraints the SQL must keep

These are the rules the existing queries already honour. Any change to them must keep
honouring these.

| Constraint | Why |
|---|---|
| Read-only. `SELECT` only. | `tech_user` is a read-only role; the project writes nothing. |
| Drop the last 7 days | Attribution has not settled. Evidenced: 16,090 / 9,247 / 2,839 rows for 17 / 18 / 19 Oct. |
| Filter `market_place = 23` | UK only |
| Filter `sub_source` to 8 and 6 | LEDSone and DC Voltage |
| Exclude Sponsored Brands | No ad-level data. Including it once overstated one ASIN **1,114×**. |
| Spend only at advertised grain | Allocating spend to a purchased ASIN is invalid |
| Sum at the relationship grain, do not join per row | A per-row Business Report join reads 1,130 instead of 796 |
| Never substitute `units_ordered` for an order count | Different measure, different source |

---

## 5. Queries that were designed and rejected

Recorded so nobody re-attempts them believing they are new ideas.

| Approach | Verdict |
|---|---|
| Derive purchased ASIN from `search_term_sku_data` | **Rejected.** Advertised grain. 35,424 of 35,443 rows are ASINs already advertised in that ad group — 0.05% noise, no usable signal. |
| Use `keyword_performance_data.purchases_*` | **Rejected.** No ASIN column, so a purchase cannot be attached to a product. |
| Read `ad_groups.extended_data` jsonb | **Rejected.** No keys. |
| Estimate the direct/indirect split | **Refused on principle.** The workflow is named after this split; estimating it would make every figure unfalsifiable. Blocked panels say so on screen instead. |

---

## 6. If BLK-01 is unblocked

When the Purchased Product report is ingested into `amazon_campaigns` on the same daily
sync as `performance_data`:

1. `extract_indirect.py` gains the purchased-ASIN join.
2. `validate_indirect.py`'s negative column check starts reporting a match — **that is
   the signal the blocker has cleared**.
3. Every blocked panel fills **with no page change**.

The dashboard is already built to consume it. No new SQL file belongs in this folder
then either — the change goes into `extract_indirect.py`.

---

**Related:** [`../01_Discovery/COLUMN_MAPPING.md`](../01_Discovery/COLUMN_MAPPING.md) ·
[`../03_Validation/VALIDATION_CHECKLIST.md`](../03_Validation/VALIDATION_CHECKLIST.md)
