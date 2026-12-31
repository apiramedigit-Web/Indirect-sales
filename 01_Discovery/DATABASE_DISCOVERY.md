# Database Discovery

> **Canonical source:** `10_Indirect_Sales\README.md` and `extract_indirect.py`.
> Reproduced here for the AIOS pack. **Copied 31 December 2026**; discovery run
> 19–21 October 2026.

---

## 1. Connection

| | |
|---|---|
| Database | ledsone warehouse |
| Env var | `WLP_SOURCE_DB_URL` |
| Role | `tech_user`, **read-only** |
| Access pattern | read-only `SELECT` only |

> **Nothing in the canonical project writes to any database.** Stated in its README and
> true of every script in it.

Credentials are **not** in this pack and must never be written into it. The variable name
is the only thing recorded.

---

## 2. Schemas used

| Schema | Tables used | For |
|---|---|---|
| `amazon_campaigns` | `campaigns`, `ad_groups`, `performance_data` | Campaign, ad group, advertised ASIN, spend, orders, sales, date |
| `business_reports` | `amz_sales_and_traffic_by_asin` | Child ASIN, units ordered |
| `staff` | `ph_categories`, `ph_category_products`, `users` | Target ASIN list, portfolio owner, category |

---

## 3. What was searched for and not found

This is the valuable half of the discovery. The negative results are re-checked on every
run by `validate_indirect.py`.

| Search | Scope | Result |
|---|---|---|
| Columns named `purchased_asin`, `advertised_asin`, `same_sku`, `other_sku`, `other_asin`, `brand_halo` | `order_management_copy` + `ledsone` | **0 columns** |
| Tables matching `purchas\|halo\|attribut` that are ad-attribution facts | 40 tables (33 + 7) | **0** |
| Keys in `amazon_campaigns.ad_groups.extended_data` (jsonb) | — | **none** |
| A purchased-grain substitute in `search_term_sku_data` | 35,443 rows | **Rejected** — 35,424 are already-advertised ASINs |
| A purchased-grain substitute in `keyword_performance_data` | — | **Rejected** — has `purchases_1d/7d/14d/30d`, no ASIN column |
| Documentation of such a report | skills pack, `ledsone_postgresql_data_structure (1).xlsx` | **Not documented.** Workbook lists 5 Amazon tables, all advertised-grain. |

**Conclusion:** the Sponsored Products Purchased Product report does not exist in either
database. This is a proven absence, not an unfinished search.

---

## 4. Data freshness — why the last 7 days are dropped

The PDF requires dropping the last 7 days so attribution settles. The feed confirms the
rule independently. Row counts observed on 19 October 2026:

| Date | Rows held |
|---|---|
| 17 Oct | 16,090 |
| 18 Oct | 9,247 |
| 19 Oct | 2,839 |

Recent days are visibly incomplete. Reading them would understate every recent campaign.

**Consequence:** the window end date **moves with the extraction date**. The 19 Oct
extraction ended 2026-10-12; the 21 Oct re-extraction ended 2026-10-14.

---

## 5. Scale observed

| Measure | Value | When |
|---|---|---|
| Advertised ASINs in scope | 2,611 | September 2026 |
| Of those, with ad orders exceeding own Business Report units | **245** | September 2026 |

That 245 is the surviving evidence that indirect sales are real and material even though
the purchased ASIN cannot be named.

---

## 6. Discovery gaps

| Area | State |
|---|---|
| GitHub repository | Not searched |
| n8n workflow exports | Not searched |
| OpenFlow exports | Not searched |

Recorded as outstanding in
[`EXISTING_ASSET_SEARCH.md`](EXISTING_ASSET_SEARCH.md) §3.

---

**Related:** [`COLUMN_MAPPING.md`](COLUMN_MAPPING.md) ·
[`../00_Project_Management/BLOCKER_RESOLUTION.md`](../00_Project_Management/BLOCKER_RESOLUTION.md)
