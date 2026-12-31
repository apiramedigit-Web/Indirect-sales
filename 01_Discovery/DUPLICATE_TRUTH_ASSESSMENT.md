# Duplicate Truth Assessment

**Skill:** 05 — Duplicate Truth Prevention
**Assessed:** 31 December 2026

> **Core rule:** one business rule has one canonical source. Other assets may *reference*
> it. They must never silently redefine it.

---

## 1. The canonical source

For the Sponsored Products indirect-sales workflow, the canonical source is:

| Layer | Canonical source |
|---|---|
| **Business rule** (the cap, the thresholds, the formulas) | `07_Source_Documents\Indirect_Sales_Workflow_25pct_ACoS_Cap.pdf` — @Utharsika, 16 Oct 2026 |
| **Implementation** (rules turned into working logic) | `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\` |
| **Figures** (any number a person acts on) | The deployed dashboard, `https://indirect-sales-analysis.vercel.app/` |

**This folder is none of those.** It is a governance and documentation wrapper.

---

## 2. Required duplicate-risk output

The skill requires this exact table whenever duplicate risk exists.

| New Asset | Existing Asset | Overlap | Risk | Recommendation |
|---|---|---|---|---|
| `00_Project_Management\BUSINESS_RULES.md` | The source PDF; thresholds implemented in `indirect_template.html` | Total — same cap, same four actions, same formulas | **RED** | Reference only. The file restates rules for readability and names the PDF as authority on every one. No rule originates here. |
| `01_Discovery\COLUMN_MAPPING.md` | `10_Indirect_Sales\README.md` "Data mapping" table | Total | **RED** | Reference only. Points at the README; does not re-derive the mapping. |
| `02_SQL\*` | `extract_indirect.py`, `validate_indirect.py` | Total | **RED** | **No SQL file is created here.** `SQL_DESIGN_PLAN.md` points at the scripts. |
| `03_Validation\*` | `validate_indirect.py` + 8 `test_*.py` | High | **AMBER** | A checklist that *records* whether the existing tests passed. It runs nothing of its own and defines no new check. |
| `04_Output\*` | `indirect-sales-analysis.html` (15.9 MB), deployed | Total | **RED** | **Empty by design.** A README points at the real deliverable. Copying the HTML here would create a second, ageing copy of the figures. |
| `00_Project_Management\BLOCKER_RESOLUTION.md` | README section "The Purchased Product report is not in either database" | High | **AMBER** | Extends it into a tracked register with owner and unblock condition. Cause and evidence are quoted, not re-investigated. |
| `06_Handover\HANDOVER.md` | `10_Indirect_Sales\README.md` | Partial | **AMBER** | Different purpose: routes a newcomer to the canonical asset. Does not restate how the code works. |
| **The AIOS folder structure itself** | None found anywhere | None | **GREEN** | Create. This is the only genuinely new thing in this project. |

---

## 3. The seven detection questions

| # | Question | Answer |
|---|---|---|
| 1 | Is this business rule already defined somewhere? | **Yes** — the PDF, implemented in the dashboard. |
| 2 | Is this workflow already built somewhere? | **Yes** — `10_Indirect_Sales`, deployed to Vercel. |
| 3 | Is this data already represented somewhere? | **Yes** — `data\indirect_dataset.json`, `data\reports.json`. |
| 4 | Is this capability already captured somewhere? | Partly — in a 31 KB README, not in AIOS format. |
| 5 | Is this prompt already available somewhere? | No prompt library is created here. |
| 6 | Is this document creating a new source of truth? | **No, and it must not.** Every rule names the PDF as its authority. |
| 7 | Should this asset extend an existing source instead? | **Yes, and it does** — by reference, not by copy. |

---

## 4. The specific danger in this project

The real risk here is not an obvious copy. It is **drift by convenience**:

> Somebody reads `BUSINESS_RULES.md` in this folder, the cap has since changed to 20%,
> and this file still says 25%. They act on the wrong number because this file was
> easier to find than the PDF.

Three controls against that, all applied:

1. **Every rule in this pack carries its authority inline.** No threshold appears without
   the PDF named beside it.
2. **No figures are stored here.** Not one order count, sales value or ACoS percentage
   from the live data. `04_Output` and `05_Evidence` are deliberately empty of results.
3. **A dated staleness warning** sits at the top of `BUSINESS_RULES.md`.

What would break these controls: pasting a number from the dashboard into any file in
this folder. Do not do it. Link to the dashboard instead.

---

## 5. Known duplicate inside the existing asset — not introduced here

For completeness, the existing dashboard contains one deliberate on-screen duplication,
recorded so nobody "fixes" it as an error:

> **Business Total Order Items** and **Business Report Orders** render the same
> looked-up value twice in the Incoming Indirect Sales row. This was done at the user's
> request on 20 October 2026. It is a screen duplication only — one source value, one
> lookup, displayed twice.

Source: `10_Indirect_Sales\README.md`, Incoming Indirect Sales section. Not a duplicate
truth: there is one value, from one lookup.

---

## 6. Pass / Fail

**PASS** — duplicate risk was checked before creation, classified per asset in the
required table format, and the RED items were resolved by reference rather than by
copying.

**The decision on whether any of this should instead be merged into
`10_Indirect_Sales\README.md` belongs to the reviewer, not to me.** The skill is explicit
that Claude must not decide deletion or merge without review. My recommendation is to
keep them separate: the README documents how the tool works, this pack documents how the
project is governed.

---

**Related:** [`EXISTING_ASSET_SEARCH.md`](EXISTING_ASSET_SEARCH.md) ·
[`../00_Project_Management/BUSINESS_RULES.md`](../00_Project_Management/BUSINESS_RULES.md)
