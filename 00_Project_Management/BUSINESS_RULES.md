# Business Rules

> ## This file is a REFERENCE, not a source of truth
>
> Every rule below comes from
> **`07_Source_Documents\Indirect_Sales_Workflow_25pct_ACoS_Cap.pdf`** (@Utharsika,
> 16 October 2026). That PDF is the authority.
>
> **Copied here on 31 December 2026.** If the PDF has changed since, the PDF wins.
> Check its date before acting on anything on this page.

---

## 1. The governing rule

**Every campaign's average ACoS must stay at or below 25%.**

A campaign is judged on **all** its attributed sales, not only on the ASIN it advertises.
Some of a campaign's sales appear on other ASINs.

---

## 2. The three sale types

| Type | Definition |
|---|---|
| **Direct sale** | Advertised ASIN = purchased ASIN |
| **Indirect sale** | Advertised ASIN ≠ purchased ASIN, from the Purchased Product report |
| **Not visible** | The shopper clicks your ad and buys a competitor's product. **No report shows it.** |

That third line matters: it is a stated limit of the data, not a gap to be estimated
around.

---

## 3. Reports and inputs

Pull every report for the **same date range**, and **leave out the last 7 days** so
attribution has settled.

| Report | Columns used | Used for |
|---|---|---|
| Sponsored Products Purchased Product | Campaign, Ad Group, Advertised ASIN, Purchased ASIN, Orders, Sales | Direct vs indirect split |
| Sponsored Products Advertised Product | Campaign, Ad Group, Advertised ASIN, Spend | Spend and ACoS |
| Business Report — Detail Page Sales and Traffic by Child ASIN | Child ASIN, Units Ordered | Check ad orders against total orders |
| Target ASIN list | ASIN | Which advertised ASINs to analyse |

---

## 4. Formulas

| Name | Formula |
|---|---|
| Spend gap | `spend − (sales × 25%)` |
| Other ASIN share | `other ASIN orders ÷ (advertised ASIN orders + other ASIN orders)` |
| ACoS (own sales) | Spend ÷ the ASIN's own sales |
| ACoS (all sales) | Spend ÷ (own sales + the orders its ads brought on other ASINs) |

---

## 5. Decision rules

Apply to **each campaign** and to **each row** (advertised ASIN, ad group, purchased ASIN).
The percentages below are the ones that follow from a 25% cap.

| Action | ACoS | What to do |
|---|---|---|
| **Keep** | 25% or lower | No change. Review next cycle. |
| **Monitor** | Above 25% up to 28.75% | Watch for 7 days. **Do not raise bids.** |
| **Optimise** | Above 28.75% up to 37.5% | Lower bids on weak targets, add negative keywords, check the listing. |
| **Investigate** | Above 37.5%, **or** spend with no sales | Review search terms and targets. **Pause only after checking the other-ASIN orders it brings.** If still empty after 14 days, pause. |
| **Add target** | Purchased ASIN is not on the target list and has **3 or more** indirect orders | Add the ASIN to the target list and give it its own campaign. |

### The two rules people get wrong

1. **Never pause an ASIN on its own ACoS alone.** Check the orders its ads bring on
   *other* ASINs first. A campaign that looks wasteful on its own sales may be carrying
   another product. This is step 7's check and the Investigate row's condition.
2. **Monitor means do nothing but watch.** It explicitly forbids raising bids.

---

## 6. The nine workflow steps

| Step | Action | Output | Check |
|---|---|---|---|
| 1 | Set the ACoS cap | Cap used in every check | Same cap on all campaigns |
| 2 | Pull the reports | Three CSVs, one date range | Last 7 days left out |
| 3 | List the target ASINs | Target ASIN list | Only these advertised ASINs analysed |
| 4 | Split direct and indirect sales | Direct/indirect orders and sales per row | Advertised = purchased is direct |
| 5 | Find ASINs with high indirect sales | Top purchased ASINs with source ASINs and campaigns | Ranked by indirect orders |
| 6 | Check each campaign's average ACoS | Campaigns marked within/above 25%, with spend gap | Spend gap = spend − (sales × 25%) |
| 7 | Fix campaigns above 25% | One action per campaign: lower bids or add negatives | Check other-ASIN orders before pausing any ASIN |
| 8 | Check against the Business Report | Mismatch list | **Ad orders must not exceed total orders** |
| 9 | Log and review in 14 days | Filled log | Campaign back at or below 25% |

---

## 7. The ASIN analysis table

One row per ASIN, filled at step 5.

| Column | Meaning |
|---|---|
| ASIN | |
| Advertised ASIN orders | Sales where this ASIN was advertised **and** bought |
| Other ASIN orders | Its sales that came from ads for a **different** ASIN |
| Other ASIN share | `other ÷ (advertised + other)` |
| Top advertised ASIN behind it | |
| Orders its ads brought on other ASINs | |
| Spend | |
| ACoS (own sales) | |
| ACoS (all sales) | Adds the orders its ads brought on other ASINs |

---

## 8. What is implemented, and what is blocked

**Do not assume every rule above is live.** As at 21 October 2026, in the canonical
implementation:

| Rule | State |
|---|---|
| Cap, thresholds, spend gap, steps 1–3, 6–8 | **Live** |
| Step 4 direct/indirect split | **BLOCKED** |
| Step 5 top indirect ASINs | **BLOCKED** from the database; works from uploaded reports |
| Add target (≥3 indirect orders) | **BLOCKED** |
| ASIN table columns 2–6 and 8 | **N/A on screen** |
| Step 9 log | Format only — no table exists to persist it |

Cause: the Sponsored Products **Purchased Product report is not in either database**.
It is not estimated or approximated anywhere. See
[`BLOCKER_RESOLUTION.md`](BLOCKER_RESOLUTION.md).

---

## 9. Configuration, not literals

The cap is a **configurable input** on the dashboard, not a hardcoded 25. The four
threshold bands are derived from whatever cap is set. Changing the cap changes every
band without a code change.

This matters for the company rule that no business number is written as a literal in
code.

---

**Authority:** `07_Source_Documents\Indirect_Sales_Workflow_25pct_ACoS_Cap.pdf`
**Implementation:** `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\`
**Live:** `https://indirect-sales-analysis.vercel.app/#overview`
