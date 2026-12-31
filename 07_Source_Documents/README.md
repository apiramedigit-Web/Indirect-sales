# 07_Source_Documents

The authoritative inputs for this project. **Read-only.** If a document here conflicts
with anything written elsewhere in this pack, the document here wins.

---

## Contents

| File | What it is | Authority over |
|---|---|---|
| `Indirect_Sales_Workflow_25pct_ACoS_Cap.pdf` | The workflow specification. @Utharsika, 16 October 2026. 3 pages. | The 25% cap, the nine steps, the decision rules, the ASIN analysis table, every formula |
| `Mini-AIOS_Master_Instruction_and_Skill_Guide.docx` | The Mini-AIOS skill pack. 13 skills. | The folder structure of this project, and the governance rules it follows |

---

## About the PDF

It was supplied as `Indirect Sales Workflow – 25_ ACoS Cap (1) (1).pdf` and copied here
under a clean name. The original in `C:\Users\LED 222\Downloads\` is untouched.

**It had already been implemented before this pack existed.** The canonical project cites
it by name in its own README. See
[`../01_Discovery/EXISTING_ASSET_SEARCH.md`](../01_Discovery/EXISTING_ASSET_SEARCH.md).

### What it contains

| Section | Pages |
|---|---|
| Purpose and rule; direct / indirect / not-visible | 1 |
| Reports and inputs | 1 |
| Workflow, steps 1–9 | 1–2 |
| ASIN analysis table, 9 columns | 2–3 |
| Decision rules: Keep / Monitor / Optimise / Investigate / Add target | 3 |

### What it does **not** say

Flagged because these gaps have been filled by inheritance rather than decision:

- Which **attribution window** applies (1/7/14/30 day) — see BLK-03
- Whether the cap applies **per account** or across accounts
- Where the step-9 **log** should persist — see BLK-02
- Any action at the **incoming** grain — the dashboard's recommendation there is derived,
  and labelled as derived

---

## The skills this pack is governed by

The ones that shaped what is and is not in this project:

| Skill | Effect here |
|---|---|
| 04 — Existing Asset First | The search that found the work was already done |
| 05 — Duplicate Truth Prevention | Why `02_SQL` and `04_Output` hold no copies |
| 08 — Evidence First | Why the validation checklist is honest about not being re-run |
| 10 — Unknown Developer Test | The handover's pass/fail table |

---

## Rules for this folder

- **Never edit a file here.** A source document is a record of what was asked for.
- A revised PDF is added as a **new dated file**, not an overwrite — the old one stays so
  past decisions remain explicable.
- Anything derived from these documents belongs in another folder, with the authority
  named.
