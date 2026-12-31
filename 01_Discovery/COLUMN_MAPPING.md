# Column Mapping

> **Canonical source:** `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\README.md`,
> section "Data mapping". This file reproduces it for the AIOS pack; the README wins
> on any difference.
>
> **Copied 31 December 2026.** Mapping as discovered 19–21 October 2026.

---

## PDF field → database column

| PDF field | Schema.table | Column | Status |
|---|---|---|---|
| Campaign | `amazon_campaigns.campaigns` | `campaign_name` | **FOUND** |
| Ad Group | `amazon_campaigns.ad_groups` | `ad_group_name` | **FOUND** |
| Advertised ASIN | `amazon_campaigns.performance_data` | `asin` | **FOUND** |
| Advertising Spend | `amazon_campaigns.performance_data` | `spend` | **FOUND** |
| Orders / Sales | `amazon_campaigns.performance_data` | `total_orders`, `total_sales` | **FOUND — totals only** |
| Report Date | `amazon_campaigns.performance_data` | `date` | **FOUND** |
| Child ASIN / Units Ordered | `business_reports.amz_sales_and_traffic_by_asin` | `child_asin`, `units_ordered` | **FOUND** |
| Target ASIN list | `staff.ph_categories` + `ph_category_products` + `users` | `ref_id`, `category_name`, `username` | **DERIVED** |
| **Purchased ASIN** | — | — | **MISSING** |
| Attribution window | — | — | **NEEDS VERIFICATION** |

---

## The two rows that matter most

**`Orders / Sales` is "totals only".** `performance_data` gives the campaign's total
orders and sales at advertised-ASIN grain. It does not say which ASIN was *bought*. That
is why the direct/indirect split cannot come from this table.

**`Purchased ASIN` is MISSING, not "not yet mapped".** See
[`../00_Project_Management/BLOCKER_RESOLUTION.md`](../00_Project_Management/BLOCKER_RESOLUTION.md)
BLK-01 for the full negative evidence. Two candidate substitutes were tested and
rejected:

| Candidate | Why rejected |
|---|---|
| `search_term_sku_data` | Advertised grain, not purchased. 35,424 of 35,443 rows are ASINs already advertised in that ad group — 0.05% noise, no signal. |
| `keyword_performance_data` | Carries `purchases_1d/7d/14d/30d` but has **no ASIN column**, so a purchase cannot be attached to a product. |

---

## Upload-path columns

The Purchased Product report is not in the database, so it arrives as a console export.
Columns read from it:

| Export column | Used as |
|---|---|
| `7 Day Other SKU Orders (#)` | Indirect order count |
| `7 Day Other SKU Sales` | Indirect sales value |
| Campaign, Ad Group, Advertised ASIN, Purchased ASIN | The relationship grain |

**`units_ordered` is never used as an order count.** It is a Business Report measure and
is only used for the step-8 cross-check.

The `7 Day` prefix is where the de-facto 7-day attribution window comes from — inherited
from the export, not chosen. See BLK-03.

---

## Scope filters

| Filter | Value |
|---|---|
| Marketplace | `market_place = 23` (UK) |
| Accounts | `sub_source = 8` (LEDSone), `sub_source = 6` (DC Voltage) |
| Campaign types | SP + SD. **SB excluded** — no ad-level data; whole-campaign spend lands on one arbitrary ASIN. |

---

## Grain — the thing to get right

| Dataset | Grain |
|---|---|
| `performance_data` | advertised ASIN × campaign × ad group × date |
| Purchased Product export | advertised ASIN × purchased ASIN × campaign × ad group |
| Incoming Indirect Sales | account × campaign × ad group × **source** advertised ASIN × **target** purchased ASIN |
| Business Report | child ASIN × date |

**Spend exists only at advertised grain.** Allocating spend to a purchased ASIN is the
thing to refuse — there is no spend column and no ACoS in the incoming view for exactly
that reason.

---

**Related:** [`DATA_RELATIONSHIP.md`](DATA_RELATIONSHIP.md) ·
[`DATABASE_DISCOVERY.md`](DATABASE_DISCOVERY.md)
