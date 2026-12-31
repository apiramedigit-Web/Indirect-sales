# Project Overview

**Project:** Sponsored Products — Indirect Sales Analysis (25% ACoS Cap)
**Format:** Mini-AIOS project pack
**Created:** 31 December 2026
**Source document:** `Indirect Sales Workflow – 25% ACoS Cap` · @Utharsika · 16 October 2026

---

## 1. What this project is

A Mini-AIOS governance pack for the Sponsored Products indirect-sales workflow.

**What it is not:** a new analysis, a new dashboard, or a new set of business rules.
Those already exist and are deployed. This pack documents and governs them in the
required house structure.

> **Start here if you are new:**
> [`../01_Discovery/EXISTING_ASSET_SEARCH.md`](../01_Discovery/EXISTING_ASSET_SEARCH.md)
> explains why this pack contains no code and no figures.

---

## 2. The business problem

Amazon judges a campaign on the ASIN it advertises. The business does not.

When a shopper clicks an ad for ASIN A and buys ASIN B, that sale belongs to the
campaign — but it lands on a different product's row in the report. Judge the campaign
on its own ASIN alone and it looks wasteful, so somebody pauses it, and the sales it was
quietly producing on other products stop too.

**The rule:** every campaign's average ACoS stays at or below 25%, counting **all** its
attributed sales.

---

## 3. Scope

| | |
|---|---|
| Marketplace | UK (`market_place = 23`) |
| Accounts | LEDSone (`sub_source` 8) and DC Voltage (`sub_source` 6) |
| Campaign types | SP + SD. **SB excluded.** |
| Reporting window | Rolling; the **last 7 days are always dropped** so attribution settles |
| Snapshot on the live dashboard | 2026-10-01 → 2026-10-18, read 2026-10-21 15:36:30 |

**Why SB is excluded** — this is a real decision with a real cost behind it, not an
oversight. Amazon publishes no ad-level data for Sponsored Brands, so the whole
campaign's spend lands on one arbitrary ASIN. Including SB in an earlier project
overstated one ASIN by **1,114×**.

**Account note worth knowing.** The account list originally supplied as the scope
(Sunsone, Ledsone, Electricalsone, Huttenlampen, ledsone uk de, ledsone de) was the
**eBay** account list. Those carry eBay item IDs, not ASINs. The only UK accounts with
ASIN-level advertising data are `amazon Ledsone` and `amazon Dcvoltage`. The existing
README flags this as needing confirmation — **it has not been confirmed.**

---

## 4. Where the work actually lives

| | |
|---|---|
| Canonical project | `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\` |
| Deploy folder | `C:\Users\LED 222\eBay_Final_Output_Sales\11_Indirect_Sales_App\` |
| Live dashboard | `https://indirect-sales-analysis.vercel.app/#overview` |
| Deliverable | `indirect-sales-analysis.html` — 15.9 MB, no server, no credentials |
| This pack | `C:\Users\LED 222\Documents\Indirect_Sales_Analysis\` |

---

## 5. Status in one line

**The workflow is built and deployed. One input is missing, and it blocks the half of
the workflow the project is named after.**

| Steps 1, 2, 3, 6, 7, 8 | Live |
|---|---|
| Steps 4, 5, 9 and the Add-target rule | Blocked or partial |

The Sponsored Products **Purchased Product report is not in either database**. Without
it the direct/indirect split cannot be computed. It is not estimated — every blocked
panel says so on screen.

See [`BLOCKER_RESOLUTION.md`](BLOCKER_RESOLUTION.md).

---

## 6. Folder map

| Folder | Holds | State |
|---|---|---|
| `00_Project_Management` | Overview, requirements, business rules, plan, blockers | Populated |
| `01_Discovery` | Existing-asset search, duplicate-truth assessment, data mapping | Populated |
| `02_SQL` | Pointers to the canonical extract scripts | Pointer only — **no SQL written here** |
| `03_Validation` | Validation checklist and recorded results | Checklist populated; results pending a run |
| `04_Output` | — | **Empty by design.** The deliverable is the dashboard. |
| `05_Evidence` | Execution logs, query results, screenshots, MCP outputs | Empty — awaiting the next run |
| `06_Handover` | Handover, next steps, daily progress | Populated |
| `07_Source_Documents` | The source PDF and the Mini-AIOS guide | Populated |

**`04_Output` is empty on purpose.** Copying the 15.9 MB dashboard here would create a
second copy of the figures that ages the moment the real one is rebuilt.

---

## 7. Owners

| Role | Who |
|---|---|
| Workflow author | @Utharsika |
| Implementation | Apirame |
| Vercel account | `apiramedigit@gmail.com`, Hobby plan |
| Unblocking the Purchased Product report | Data / sync owner — **not yet assigned** |

---

**Next:** [`REQUIREMENT_ANALYSIS.md`](REQUIREMENT_ANALYSIS.md) ·
[`BUSINESS_RULES.md`](BUSINESS_RULES.md) ·
[`../06_Handover/HANDOVER.md`](../06_Handover/HANDOVER.md)
