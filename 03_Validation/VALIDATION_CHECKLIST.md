# Validation Checklist

**Skill:** 08 — Evidence First
**Rule:** a box is ticked only when evidence exists. "It should work" is not a tick.

> **Status of this checklist: NOT YET RUN from this pack.**
> The results below are what the canonical project recorded on 21 October 2026. Nothing
> was re-executed on 31 December 2026. Re-run before relying on any of it.

---

## How to run it

```bash
cd "C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales"

python validate_indirect.py    # SQL reconciliation + page structure
python test_incoming.py        # incoming: classification + report-grain dedup
python test_incoming_ui.py     # incoming: real UI, headless Chrome
python test_ten_reports.py     # the ten-report preloaded snapshot
python test_sd_reports.py      # Sponsored Display exports
python test_owner_filter.py    # portfolio owner filtering
python test_upload_period.py   # upload path with a different reporting period
python test_no_reports.py      # no reports loaded -> no figures anywhere
```

File the output in `../05_Evidence/EXECUTION_LOGS/`.

---

## A. Data validation

| # | Check | Expected | Evidence | State |
|---|---|---|---|---|
| A1 | Read-only access only | No write of any kind | `extract_indirect.py` uses `tech_user`; README states nothing writes | **Documented** |
| A2 | Last 7 days dropped | Window end moves with extraction date | 19 Oct run ended 12 Oct; 21 Oct run ended 14 Oct | **PASS (21 Oct)** |
| A3 | Marketplace filter | UK only, `market_place = 23` | Scope table | **Documented** |
| A4 | Account filter | `sub_source` 8 and 6 only | Scope table | **Documented** |
| A5 | SB excluded | No Sponsored Brands rows | Scope table | **Documented** |
| A6 | Purchased ASIN genuinely absent | 0 matching columns | `validate_indirect.py`, every run | **PASS (21 Oct)** |
| A7 | No estimated figures anywhere | Blocked panels show N/A naming the cause | README; on-screen | **PASS (21 Oct)** |

## B. Business rule validation

| # | Check | Expected | State |
|---|---|---|---|
| B1 | Cap configurable, not hardcoded | Cap is an input; bands derive from it | **PASS** |
| B2 | Keep ≤ 25% | Matches PDF | **PASS** |
| B3 | Monitor > 25% to 28.75% | Matches PDF | **PASS** |
| B4 | Optimise > 28.75% to 37.5% | Matches PDF | **PASS** |
| B5 | Investigate > 37.5% or spend-with-no-sales | Matches PDF | **PASS** |
| B6 | Spend gap = spend − (sales × cap) | Matches PDF | **PASS** |
| B7 | Zero-sales shows N/A, never a fabricated % | No invented percentage | **PASS** |
| B8 | Add target ≥ 3 indirect orders | — | **BLOCKED** (BLK-01) |
| B9 | **The dashboard changes nothing** | No bid, no pause, no negative keyword | **PASS** |

## C. Double-counting guards

| # | Check | Expected | State |
|---|---|---|---|
| C1 | Incoming not added to outgoing table | `upAliRows` untouched | **PASS** |
| C2 | Incoming not added to Overview KPIs | `upTotals` untouched | **PASS** |
| C3 | Incoming not added to campaign ACoS | `upCampRows` untouched | **PASS** |
| C4 | Relationship grain de-duplicated | 359 source rows → 355 relationships | **PASS (21 Oct)** |
| C5 | No spend at incoming grain | No spend column, no ACoS | **PASS** |
| C6 | Business Report lookup spans rows, not per-row join | Reads 796, not 1,130 | **PASS (21 Oct)** |

## D. Additive-not-restating check

Each report addition must add rows, never restate earlier ones.

| Snapshot | Targets | Relationships | Orders | Sales | Source ASINs |
|---|---|---|---|---|---|
| Before SD exports | 292 | 355 | 338 | £7,223.50 | 245 |
| DC Voltage, 5 files | 356 | 432 | 392 | £8,019.80 | 293 |
| Both accounts, ten reports | **662** | **812** | **718** | **£15,724.70** | **547** |

Each row is larger than the last on every measure. **PASS (21 Oct)**.

> These are the canonical project's recorded figures, quoted as evidence of the test's
> outcome. They are **not** a result this pack produces or maintains.

## E. Negative test

| # | Check | Expected | State |
|---|---|---|---|
| E1 | No reports loaded → no figures anywhere | Every panel empty, nothing invented | **PASS** (`test_no_reports.py`) |
| E2 | Different reporting period on upload | Figures follow the uploaded period | **PASS** (`test_upload_period.py`) |

## F. Deployment

| # | Check | Expected | State |
|---|---|---|---|
| F1 | Plain `curl` to the live URL | **302 to `vercel.com/sso-api`** | **PASS (21 Oct)** |
| F2 | `/` serves the dashboard | Build copied to both `index.html` and `dashboard.html` | **PASS (21 Oct)** |
| F3 | Protection `deploymentType` | Must be `"all"`, never `"all_except_custom_domains"` | **PASS (21 Oct)** |

> **F1 is the one to re-run first.** The site once served the whole dashboard to
> anonymous visitors because project domains were exempt from protection. Never assume
> "Vercel Authentication is enabled" means production is covered — test it.

---

## Outstanding

| # | Check | Why it cannot be ticked |
|---|---|---|
| G1 | Direct/indirect split correct | BLK-01 — no Purchased Product report |
| G2 | Add-target candidates correct | BLK-01 |
| G3 | Attribution window correct | BLK-03 — window never decided, only inherited |
| G4 | Account scope correct | BLK-04 — never confirmed |
| G5 | Step-9 log persists | BLK-02 — no table exists |
| G6 | Full suite re-run from this pack | Not yet run |

---

## Summary

| | |
|---|---|
| Passing with evidence (21 Oct) | 24 |
| Blocked | 5 |
| Not yet re-run | all |

**This checklist does not certify the dashboard as correct today.** It records what was
evidenced on 21 October 2026 and what has never been evidenced at all.
