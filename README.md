# Sponsored Products — Indirect Sales Analysis (25% ACoS Cap)

**Mini-AIOS project pack** · Created 31 December 2026
**Source:** `Indirect Sales Workflow – 25% ACoS Cap` · @Utharsika · 16 October 2026

---

## Read this first

> **This folder is documentation. It contains no code, no figures and no dashboard.**
>
> The working project already exists at
> **`C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\`**
> and is deployed at **https://indirect-sales-analysis.vercel.app/#overview**
>
> It was built from this same PDF on 19–21 October 2026. This pack wraps it in the
> Mini-AIOS structure; it does not replace or duplicate it.

Why that matters, and the evidence behind it:
[`01_Discovery/EXISTING_ASSET_SEARCH.md`](01_Discovery/EXISTING_ASSET_SEARCH.md)

---

## The problem, in four lines

Amazon judges an ad campaign on the ASIN it advertises. The business does not. When a
shopper clicks an ad for ASIN A and buys ASIN B, that sale belongs to the campaign — but
it lands on another product's row.

Judge the campaign on its own ASIN alone and it looks wasteful, so somebody pauses it,
and the sales it was quietly producing elsewhere stop too.

**The rule:** every campaign's average ACoS stays at or below **25%**, counting **all**
its attributed sales.

---

## Status in one line

**Built and deployed. One input is missing, and it blocks the half of the workflow the
project is named after.**

| Steps 1, 2, 3, 6, 7, 8 | **Live** |
|---|---|
| Steps 4, 5, 9 and Add-target | **Blocked or partial** |

The Sponsored Products **Purchased Product report is not in either database**, so the
direct/indirect split cannot be computed from the warehouse. **It is not estimated** —
blocked panels say so on screen, naming the cause.

→ [`00_Project_Management/BLOCKER_RESOLUTION.md`](00_Project_Management/BLOCKER_RESOLUTION.md)

---

## Where to go

| If you want to... | Open |
|---|---|
| Understand the project | [`00_Project_Management/PROJECT_OVERVIEW.md`](00_Project_Management/PROJECT_OVERVIEW.md) |
| Know the rules | [`00_Project_Management/BUSINESS_RULES.md`](00_Project_Management/BUSINESS_RULES.md) |
| See what is done vs blocked | [`00_Project_Management/REQUIREMENT_ANALYSIS.md`](00_Project_Management/REQUIREMENT_ANALYSIS.md) |
| Know what is stuck and who owns it | [`00_Project_Management/BLOCKER_RESOLUTION.md`](00_Project_Management/BLOCKER_RESOLUTION.md) |
| Know why this pack has no code | [`01_Discovery/EXISTING_ASSET_SEARCH.md`](01_Discovery/EXISTING_ASSET_SEARCH.md) |
| Find the database mapping | [`01_Discovery/COLUMN_MAPPING.md`](01_Discovery/COLUMN_MAPPING.md) |
| Understand outgoing vs incoming | [`01_Discovery/DATA_RELATIONSHIP.md`](01_Discovery/DATA_RELATIONSHIP.md) |
| Run or deploy it | [`06_Handover/HANDOVER.md`](06_Handover/HANDOVER.md) |
| Pick up the next task | [`06_Handover/NEXT_STEPS.md`](06_Handover/NEXT_STEPS.md) |

---

## Folder structure

```
Indirect_Sales_Analysis/
├── 00_Project_Management/     overview, requirements, rules, plan, blockers
├── 01_Discovery/              asset search, duplicate truth, DB mapping, relationships
├── 02_SQL/                    design plan only — points at the canonical scripts
├── 03_Validation/             checklist, rule comparison, data report
├── 04_Output/                 EMPTY BY DESIGN — the deliverable is the dashboard
├── 05_Evidence/               EXECUTION_LOGS · MCP_OUTPUTS · QUERY_RESULTS · SCREENSHOTS
├── 06_Handover/               handover, next steps, daily progress
└── 07_Source_Documents/       the PDF and the Mini-AIOS guide
```

**`02_SQL` holds no SQL and `04_Output` holds no output.** Both are deliberate, and both
folders say why. Copying the queries or the 15.9 MB dashboard here would create a second
set that ages the moment the originals change.

---

## The three rules this pack lives by

1. **One canonical source.** Every business rule names the PDF as its authority. No rule
   originates in this folder.
2. **No figures stored here.** Not one order count, sales value or ACoS percentage from
   the live data. Link to the dashboard instead of pasting from it.
3. **Evidence or nothing.** A check is ticked only when evidence exists. Nothing in this
   pack has been re-executed — every result quoted is dated 21 October 2026 and labelled.

---

## Two things to be careful about

**Never add incoming and outgoing together.** They are the same relationships read from
opposite ends. Summing them double counts.

**Never pause a campaign on its own ACoS alone.** Check the orders its ads bring on other
ASINs first — that is the whole point of the workflow.

---

## Scope

| | |
|---|---|
| Marketplace | UK (`market_place = 23`) |
| Accounts | LEDSone (`sub_source` 8), DC Voltage (`sub_source` 6) |
| Campaign types | SP + SD. **SB excluded** — no ad-level data; including it once overstated one ASIN **1,114×**. |
| Window | Rolling; the last 7 days are always dropped |
| Live snapshot | 2026-10-01 → 2026-10-18, read 2026-10-21 15:36:30 |

---

## Open items

| | |
|---|---|
| Open blockers | **4** — 1 × P0, 2 × P1, 1 × P2 |
| Blockers with no owner | **3 of 4** |
| Validation re-run from this pack | **Not started** |

**The single most useful action:** assign an owner to BLK-01 — ingesting the Purchased
Product report. Nothing else restores the missing half of the workflow, and the dashboard
needs no change to consume it.
