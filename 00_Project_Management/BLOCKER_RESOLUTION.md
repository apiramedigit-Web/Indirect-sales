# Blocker Resolution Register

**Maintained from:** 31 December 2026
**Rule:** a blocker stays open until the condition that clears it is **evidenced**, not
until somebody believes it is fixed.

---

## BLK-01 — Purchased Product report absent from both databases

| | |
|---|---|
| **Severity** | **P0 — blocks the workflow's core purpose** |
| **Status** | **OPEN** |
| **Raised** | 19 October 2026 |
| **Owner** | **UNASSIGNED** — needs the data/sync owner |
| **Blocks** | Step 4, step 5, the Add-target rule, ASIN table columns 2–6 and 8 |

### What is missing

The Sponsored Products **Purchased Product** report. It is the only source that names
the **purchased** ASIN against the **advertised** ASIN. Without it, "indirect sale" —
the thing this workflow is named after — cannot be computed from the database.

### Evidence it is genuinely absent

Re-checked automatically by `validate_indirect.py` on every run:

| Check | Result |
|---|---|
| Columns matching `purchased_asin\|advertised_asin\|same_sku\|other_sku\|other_asin\|brand_halo` in `order_management_copy` or `ledsone` | **0** |
| Tables matching `purchas\|halo\|attribut` that are ad-attribution facts | **0 of 40** (33 + 7 checked) |
| `amazon_campaigns.ad_groups.extended_data` (jsonb) keys | **none** |
| `search_term_sku_data` as a derivation path | **Rejected** — advertised grain. 35,424 of 35,443 rows are ASINs already advertised in that ad group (0.05% noise) |
| `keyword_performance_data` as a substitute | **Rejected** — has `purchases_1d/7d/14d/30d` but **no ASIN column** |
| Documented in the skills pack or `ledsone_postgresql_data_structure (1).xlsx` | **No** — the workbook lists 5 Amazon tables, all advertised-grain |

### What was done instead of estimating

Nothing was estimated. Every blocked panel renders an explicit `N/A` or a
"Data unavailable" message **naming the cause**. Zero-sales cases show N/A, never a
fabricated percentage.

A manual upload path exists: the Purchased Product report can be exported from the
Amazon console and uploaded to the dashboard. That is how the current snapshot works.
It is a workaround, not a fix — it needs a person every cycle.

### The surviving signal

Where an ASIN's ad-attributed orders exceed its own Business Report units ordered, some
of those orders were placed on other ASINs. **245 of 2,611** advertised ASINs showed
this in September.

This proves the indirect sales are real and material. It **cannot** name which ASIN was
bought, so it does not clear the blocker.

### Resolution condition

> Ingest the Sponsored Products Purchased Product report into `amazon_campaigns` on the
> same daily sync as `performance_data`.

Every blocked panel then fills **with no page change** — the dashboard is already built
to consume it.

### Verification when it lands

1. `validate_indirect.py` reports a non-zero column match.
2. Step 4 panel renders figures instead of "Data unavailable".
3. ASIN table columns 2–6 and 8 lose their N/A.
4. Add-target rule produces candidates.

---

## BLK-02 — No table to persist the step-9 action log

| | |
|---|---|
| **Severity** | P1 |
| **Status** | **OPEN** |
| **Owner** | UNASSIGNED |
| **Blocks** | Step 9 — "log and review in 14 days" |

Step 9 requires a filled log and a 14-day review. The dashboard provides the **format**
only; there is no table behind it, so nothing persists between sessions.
`import_action_log.py` exists but has no destination of record.

**Consequence:** the 14-day review cannot be tracked. Whether a campaign came back under
the cap is not recorded anywhere.

**Resolution condition:** a persisted store for the action log, with owner, date, action
and review date.

---

## BLK-03 — Attribution window not verified

| | |
|---|---|
| **Severity** | P1 |
| **Status** | **OPEN** |
| **Owner** | @Utharsika (workflow author) |

The data mapping marks the attribution window **NEEDS VERIFICATION**. Amazon reports
1-day, 7-day, 14-day and 30-day attribution. The PDF does not say which applies.

**Why it matters:** every order count, sales figure and ACoS on the dashboard depends on
it. A 7-day and a 30-day read of the same period give different answers.

The Incoming Indirect Sales section uses `7 Day Other SKU Orders (#)` and
`7 Day Other SKU Sales` **as reported** — a 7-day read, by inheritance from the export,
not by a confirmed decision.

**Resolution condition:** a written ruling on the attribution window.

---

## BLK-04 — Account scope unconfirmed

| | |
|---|---|
| **Severity** | P2 |
| **Status** | **OPEN** |
| **Owner** | Whoever supplied the original scope |

The account list supplied as the scope (Sunsone, Ledsone, Electricalsone, Huttenlampen,
ledsone uk de, ledsone de) is the **eBay** account list from the Final Output Sales
dashboard. Those accounts carry eBay listing IDs, not ASINs — `ppc_performance` shows
them under `source_name = 'EBAY'` with `ref_id` holding an item_id.

The only UK accounts with ASIN-level advertising data are `amazon Ledsone` and
`amazon Dcvoltage`. The dashboard covers both and filters between them.

**The existing README asks for this to be confirmed. It has not been.**

**Resolution condition:** written confirmation that LEDSone + DC Voltage is the intended
scope.

---

## Closed blockers

| ID | Issue | Closed | How |
|---|---|---|---|
| BLK-05 | `indirect-sales-analysis.vercel.app` served the dashboard to anonymous visitors | 21 Oct 2026 | Protection was `ssoProtection.deploymentType = "all_except_custom_domains"`, which exempts project domains. Set to `"all"`. **Verify with plain `curl` — must give 302 to `vercel.com/sso-api`.** |
| BLK-06 | Production URL looked un-updated | 21 Oct 2026 | `/` now serves the dashboard by copying the build over **both** `public/index.html` and `public/dashboard.html`. An old "Not available" stub at `index.html` was the cause. |
| BLK-07 | `vercel deploy` failed: *Root Directory "11_Indirect_Sales_App" does not exist* | 21 Oct 2026 | The project's Root Directory **is** `11_Indirect_Sales_App`, so deploy must run **one level up**. The CLI uploads the cwd, then looks for the folder inside it. |

---

## Summary

| Status | Count |
|---|---|
| **Open** | 4 (1 × P0, 2 × P1, 1 × P2) |
| Closed | 3 |
| **Unassigned owners** | **3 of 4 open** |

The most useful single action is assigning an owner to **BLK-01**. Nothing else restores
the half of the workflow that is missing.
