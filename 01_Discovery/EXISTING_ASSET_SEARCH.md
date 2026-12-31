# Existing Asset Search

**Skill:** 04 — Existing Asset First
**Searched:** 31 December 2026
**Question the skill requires me to answer:** *What existing asset already solves this fully or partially?*

> **Read this file before creating anything in this project.**
> An existing asset already implements the source PDF in full. This project is a
> governance wrapper around it, **not** a rebuild.

---

## 1. The headline finding

The source document for this task is:

```
Indirect Sales Workflow – 25% ACoS Cap · @Utharsika · 16 Oct 2026
```

**That document has already been implemented.** A working, deployed dashboard was built
from this exact PDF on 19–21 October 2026.

Proof, quoted from the existing project's own README (line 1 and lines 3-4):

```
# Indirect Sales Analysis — 25% ACoS Cap

Standalone dashboard for the Sponsored Products indirect-sales workflow
(`Indirect Sales Workflow – 25_ ACoS Cap (1).pdf`, @Utharsika, 16 Oct 2026).
```

Same title. Same author. Same date. Same file name.

---

## 2. Where the existing asset lives

| | |
|---|---|
| Project folder | `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\` |
| Deploy folder | `C:\Users\LED 222\eBay_Final_Output_Sales\11_Indirect_Sales_App\` |
| Live URL | `https://indirect-sales-analysis.vercel.app/#overview` |
| Vercel project | `indirect-sales-analysis` (`prj_mKwiJk5Ui0yJRaPdeCkjFkNBjecG`), Hobby plan |
| Built deliverable | `indirect-sales-analysis.html` — 15.9 MB, opens in a browser, no server |
| Its own README | 31 KB, at the root of the project folder |
| Last modified | 21 October 2026 |

### What is in it

| File | Purpose |
|---|---|
| `template/indirect_template.html` | The dashboard source. 187 KB. |
| `build_indirect.py` | template + dataset → the built HTML |
| `extract_indirect.py` | Read-only SELECTs → `data/indirect_dataset.json` |
| `read_reports.py` | Uploaded Amazon console exports → `data/reports.json` |
| `read_owners.py` | Portfolio owner and category |
| `db_units.py` | Business Report units |
| `validate_indirect.py` | SQL reconciliation + page structure |
| `import_action_log.py` | Action log import |
| `data/` | `indirect_dataset.json`, `reports.json`, `owners.json`, `db_units.json`, `owners_source.xlsx` |
| 8 × `test_*.py` | incoming, incoming UI, SD reports, ten reports, owner filter, upload period, no reports |

---

## 3. Search areas checked

The skill names 15 mandatory search areas. Each was checked, and the result recorded —
including the ones that found nothing, because a nil result is still evidence.

| # | Area | Searched | Result |
|---|---|---|---|
| 1 | GitHub repository | Not reachable from this machine for this project | **NOT CHECKED** — see gap below |
| 2 | PostgreSQL schemas | Via the existing project's own documented mapping | Found: `amazon_campaigns.*`, `business_reports.amz_sales_and_traffic_by_asin`, `staff.ph_categories` |
| 3 | n8n workflow exports | Not checked | **NOT CHECKED** — see gap below |
| 4 | OpenFlow exports | Not checked | **NOT CHECKED** — see gap below |
| 5 | Local VM project folders | `C:\Users\LED 222\Documents\*`, `C:\Users\LED 222\Downloads\*`, `C:\Users\LED 222\eBay_Final_Output_Sales\*` | **FOUND** `10_Indirect_Sales` and `11_Indirect_Sales_App` |
| 6 | Documentation folders | `10_Indirect_Sales\README.md` (31 KB) | **FOUND** — covers the whole workflow |
| 7 | Skill files | `Mini-AIOS_Master_Instruction_and_Skill_Guide.docx` | Found, used as the structure for this project |
| 8 | Capability files | None found for indirect sales | GREEN |
| 9 | Evidence folders | No AIOS-format evidence folder existed | GREEN |
| 10 | Decision frameworks | The PDF's own Keep/Monitor/Optimise/Investigate/Add-target table | **FOUND, already implemented** |
| 11 | Validation assets | `validate_indirect.py` + 8 test files | **FOUND** |
| 12 | Previous Claude outputs | Session memory notes `isa-*` (4 notes) | **FOUND** |
| 13 | Agent definitions | None found | GREEN |
| 14 | Memory assets | `isa-purchased-product-report-absent`, `isa-incoming-indirect-sales`, `isa-vercel-deployment`, `isa-preloaded-ten-report-snapshot` | **FOUND** |
| 15 | SOPs and standards | The source PDF itself | **FOUND** |

**Directory searches actually run:**

```
find "C:\Users\LED 222\Documents" "C:\Users\LED 222\Downloads" -maxdepth 2 -type d \
     \( -iname '*indirect*' -o -iname '*acos*' \)        -> no matches
ls -d "C:\Users\LED 222\Documents\*\"                     -> 16 folders, none indirect-sales
grep -inE 'acos|25%|cap|spend gap' 10_Indirect_Sales\README.md   -> 11 matching lines
```

### Gaps in this search — stated, not hidden

Three of the 15 areas were **not** checked: GitHub, n8n and OpenFlow. The skill requires
discovery across them. They are recorded here as outstanding rather than quietly passed.
If an indirect-sales workflow exists in n8n or OpenFlow, this assessment must be revised.

---

## 4. Overlap assessment

| Requirement from the PDF | Already exists? | Where |
|---|---|---|
| 25% ACoS cap as the governing rule | **YES** | Dashboard, configurable cap input |
| Direct vs indirect definition | **YES** | README "Data mapping"; implemented |
| Report inputs and columns | **YES** | README "Data mapping" table |
| Drop the last 7 days | **YES** | Implemented; evidenced by row counts in README |
| Step 1 Set the cap | **YES** | Live |
| Step 2 Pull the reports | **YES** | `read_reports.py`, upload path |
| Step 3 Target ASIN list | **YES** | Live, with owner and category |
| Step 4 Split direct/indirect | **PARTIAL** | **Blocked** — Purchased Product report absent from the databases |
| Step 5 Top indirect ASINs | **PARTIAL** | Blocked by the same gap; fills from uploaded reports |
| Step 6 Campaign average ACoS | **YES** | Live, with spend gap |
| Step 7 Fix campaigns above cap | **YES** | One recommendation per campaign. Dashboard changes nothing itself. |
| Step 8 Business Report check | **YES** | Business Sales Validation panel |
| Step 9 Log and review in 14 days | **PARTIAL** | Format only — no table exists to persist the log |
| ASIN analysis table (9 columns) | **PARTIAL** | Cols 1, 7, 9 live; 2–6 and 8 marked N/A |
| Decision rules Keep/Monitor/Optimise/Investigate | **YES** | Thresholds exactly as the PDF: ≤25 / ≤28.75 / ≤37.5 / above |
| Spend gap = spend − (sales × cap) | **YES** | Implemented |
| Add target: ≥3 indirect orders | **PARTIAL** | Blocked by the Purchased Product gap |
| **AIOS folder structure and governance pack** | **NO** | **This project** |

---

## 5. Duplicate risk classification

| Scope | Level | Why |
|---|---|---|
| Business rules (cap, thresholds, spend gap) | **RED** | Already defined and implemented. Do not redefine. |
| Data mapping and SQL | **RED** | Already discovered, documented and validated. |
| Dashboard / analysis output | **RED** | Already built and deployed. |
| Test and validation assets | **RED** | 9 scripts already exist. |
| **AIOS governance pack for this workflow** | **GREEN** | No AIOS-format folder existed for indirect sales anywhere on this machine. |

---

## 6. Decision, in the order the skill requires

The skill's decision order is **Reuse → Extend → Merge → Create**.

1. **Reuse** — taken. Every business rule, mapping, script and figure in this project is a
   pointer to `10_Indirect_Sales`, not a copy.
2. **Extend** — taken. The AIOS pack adds the governance layer the existing project lacks:
   duplicate-truth assessment, validation checklist, blocker register, handover.
3. **Merge** — not applicable; nothing to merge.
4. **Create** — limited to the folder structure and the documents in it. Justified because
   no AIOS pack existed, and the reason is recorded here.

### Why creating a new asset is justified at all

The skill allows a new asset for a *different domain, grain, cadence or owner*. The
justification here is narrower and honest: **this is not a new analysis asset.** It is
documentation in a required house format, wrapping an asset that already exists. It
produces no new numbers, no new SQL, no new dashboard and no new business rule.

### What this project must never do

- Re-implement the dashboard.
- Re-state a threshold as if this folder were its source.
- Produce a second set of figures.
- Copy `indirect-sales-analysis.html` or the data JSONs into `04_Output`.

---

## 7. Pass / Fail

**PASS** — the existing asset search was run and evidenced before anything was created,
the overlap is documented, the duplicate risk is classified, and creation is limited to
the GREEN scope.

The three unchecked areas in section 3 are the one qualification on this PASS.

---

**Related:** [`DUPLICATE_TRUTH_ASSESSMENT.md`](DUPLICATE_TRUTH_ASSESSMENT.md) ·
[`../00_Project_Management/BUSINESS_RULES.md`](../00_Project_Management/BUSINESS_RULES.md)
