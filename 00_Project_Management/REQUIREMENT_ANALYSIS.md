# Requirement Analysis

**Source:** `07_Source_Documents\Indirect_Sales_Workflow_25pct_ACoS_Cap.pdf` · @Utharsika · 16 Oct 2026
**Analysed:** 31 December 2026
**Method:** each requirement in the PDF traced to the canonical implementation at
`eBay_Final_Output_Sales\10_Indirect_Sales`, and classified from its evidence.

---

## Classification key

| Status | Meaning |
|---|---|
| **VERIFIED COMPLETE** | Implemented, and evidence exists that it works |
| **PARTIALLY IMPLEMENTED** | Some of it works; the rest is blocked or marked N/A |
| **IMPLEMENTED BUT UNVERIFIED** | Code exists, no evidence it was exercised |
| **BLOCKED** | Cannot be built until an external input arrives |
| **NOT IMPLEMENTED** | Nothing exists |

> A requirement is **not** marked complete merely because code exists.

---

## 1. Inputs

| Requirement | Status | Evidence |
|---|---|---|
| SP Purchased Product report | **BLOCKED** | Absent from both databases. Negative evidence re-checked on every run by `validate_indirect.py`. Available only as a manual console upload. |
| SP Advertised Product report (spend) | **VERIFIED COMPLETE** | `amazon_campaigns.performance_data.spend` |
| Business Report by Child ASIN | **VERIFIED COMPLETE** | `business_reports.amz_sales_and_traffic_by_asin` |
| Target ASIN list | **VERIFIED COMPLETE** | Derived from `staff.ph_categories` + `ph_category_products` + `users` |
| Same date range for all reports | **VERIFIED COMPLETE** | Enforced in the upload path; `test_upload_period.py` |
| Drop the last 7 days | **VERIFIED COMPLETE** | Evidenced by the feed itself: on 19 Oct it held 16,090 rows for 17 Oct, 9,247 for 18 Oct, 2,839 for 19 Oct |

---

## 2. The nine workflow steps

| Step | Requirement | Status | Code path / evidence |
|---|---|---|---|
| 1 | Set the ACoS cap | **VERIFIED COMPLETE** | Configurable cap input; all bands derive from it |
| 2 | Pull the reports | **VERIFIED COMPLETE** | `read_reports.py`, upload path, `test_ten_reports.py`, `test_sd_reports.py` |
| 3 | List the target ASINs | **VERIFIED COMPLETE** | Target ASIN List section, with portfolio owner and category |
| 4 | Split direct and indirect | **BLOCKED** | Needs the Purchased Product report. Shown as an explicit "Data unavailable" panel naming the cause. |
| 5 | Find ASINs with high indirect sales | **PARTIALLY IMPLEMENTED** | Blocked from the database; works from uploaded reports. Incoming Indirect Sales delivers the other side of the same relationship. |
| 6 | Check each campaign's average ACoS | **VERIFIED COMPLETE** | Campaign ACoS and Spend Gap table |
| 7 | Fix campaigns above 25% | **VERIFIED COMPLETE** (as advice) | One recommendation per campaign. **The dashboard changes nothing** — no bid, no pause, no negative keyword. |
| 8 | Check against the Business Report | **VERIFIED COMPLETE** | Business Sales Validation panel |
| 9 | Log and review in 14 days | **PARTIALLY IMPLEMENTED** | Format exists; **no table exists to persist the log**. `import_action_log.py` present. |

---

## 3. The ASIN analysis table

| Col | Field | Status |
|---|---|---|
| 1 | ASIN | **VERIFIED COMPLETE** |
| 2 | Advertised ASIN orders | **BLOCKED** — N/A on screen |
| 3 | Other ASIN orders | **BLOCKED** — N/A |
| 4 | Other ASIN share | **BLOCKED** — N/A |
| 5 | Top advertised ASIN behind it | **BLOCKED** — N/A |
| 6 | Orders its ads brought on other ASINs | **BLOCKED** — N/A |
| 7 | Spend | **VERIFIED COMPLETE** |
| 8 | ACoS (own sales) | **BLOCKED** — N/A |
| 9 | ACoS (all sales) | **VERIFIED COMPLETE** |

Six of nine columns depend on naming the purchased ASIN.

---

## 4. Decision rules

| Requirement | Status | Note |
|---|---|---|
| Keep ≤ 25% | **VERIFIED COMPLETE** | |
| Monitor > 25% to 28.75% | **VERIFIED COMPLETE** | |
| Optimise > 28.75% to 37.5% | **VERIFIED COMPLETE** | |
| Investigate > 37.5% or spend with no sales | **VERIFIED COMPLETE** | Zero-sales cases show N/A, never a fabricated percentage |
| Add target: ≥ 3 indirect orders | **BLOCKED** | Needs purchased-ASIN identity |
| Spend gap = spend − (sales × cap) | **VERIFIED COMPLETE** | |

---

## 5. The one blocking gap

**The Sponsored Products Purchased Product report is not in `order_management_copy` or
`ledsone`.**

This is load-bearing: the direct/indirect split the workflow is *named after* cannot be
computed from the database, and must not be estimated.

Negative evidence, re-checked on every run:

- **0 columns** in either database match `purchased_asin | advertised_asin | same_sku |
  other_sku | other_asin | brand_halo`.
- No table matching `purchas|halo|attribut` in either database is an ad-attribution fact
  — 33 + 7 tables checked.
- `amazon_campaigns.ad_groups.extended_data` (jsonb) has **no keys**.
- `search_term_sku_data` is advertised grain, not purchased: 35,424 of 35,443 rows are
  ASINs already advertised in that ad group. **Tested as a derivation path and rejected.**
- `keyword_performance_data` has `purchases_1d/7d/14d/30d` but **no ASIN column**.
- Neither the skills pack nor `ledsone_postgresql_data_structure (1).xlsx` documents such
  a report.

**One indirect signal does survive.** Where an ASIN's ad-attributed orders exceed its own
Business Report units ordered, some of those orders were placed on other ASINs.
**245 of 2,611** advertised ASINs showed this in September. The indirect sales are real
and material — but the purchased ASIN cannot be named.

**To unblock:** ingest the Purchased Product report into `amazon_campaigns` on the same
daily sync as `performance_data`. Every blocked panel then fills **with no page change**.

---

## 6. Requirements the PDF does not answer

Flagged rather than assumed:

| Question | Why it matters |
|---|---|
| Attribution window (1/7/14/30 day)? | Marked NEEDS VERIFICATION in the data mapping. Changes every figure. |
| Is the account scope right? | The supplied list was eBay accounts. Unconfirmed. |
| Where should the step-9 log persist? | No table exists. The 14-day review cannot be tracked without one. |
| Does the cap apply per account, or across both? | The PDF says "every campaign"; it does not segment by account. |

**None of these were guessed.** Each needs an owner's answer.

---

**Related:** [`BUSINESS_RULES.md`](BUSINESS_RULES.md) ·
[`BLOCKER_RESOLUTION.md`](BLOCKER_RESOLUTION.md) ·
[`../01_Discovery/COLUMN_MAPPING.md`](../01_Discovery/COLUMN_MAPPING.md)
