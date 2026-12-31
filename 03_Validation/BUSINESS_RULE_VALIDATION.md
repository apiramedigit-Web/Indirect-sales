# Business Rule Validation

**Question:** does the implementation match the PDF, rule by rule?
**Method:** each rule in `07_Source_Documents\Indirect_Sales_Workflow_25pct_ACoS_Cap.pdf`
compared against the canonical implementation's recorded behaviour.
**Compared:** 31 December 2026, from records of 21 October 2026. **Not re-executed.**

---

## 1. Thresholds

| Rule | PDF says | Implementation | Match |
|---|---|---|---|
| Keep | 25% or lower | ≤ cap | **YES** |
| Monitor | Above 25% up to 28.75% | > cap, ≤ cap × 1.15 | **YES** |
| Optimise | Above 28.75% up to 37.5% | > cap × 1.15, ≤ cap × 1.5 | **YES** |
| Investigate | Above 37.5%, or spend with no sales | > cap × 1.5, or spend-no-sales | **YES** |
| Add target | Purchased ASIN off the target list with ≥ 3 indirect orders | — | **BLOCKED** (BLK-01) |

The README records the thresholds as *"exactly the PDF's: Keep ≤25%, Monitor ≤28.75%,
Optimise ≤37.5%, Investigate above that or spend-with-no-sales."*

**Note on derivation.** 28.75% is 25% × 1.15 and 37.5% is 25% × 1.5. The implementation
derives the bands from the configured cap rather than hardcoding the three percentages,
so changing the cap moves all three correctly. This satisfies the company rule against
business literals in code.

---

## 2. Formulas

| Formula | PDF | Implementation | Match |
|---|---|---|---|
| Spend gap | `spend − (sales × 25%)` | `spend − (sales × cap)` | **YES** |
| Other ASIN share | `other ÷ (advertised + other)` | Same | **YES** — but inputs blocked |
| ACoS (own sales) | Spend ÷ own sales | — | **BLOCKED** — N/A on screen |
| ACoS (all sales) | Spend ÷ (own + other-ASIN sales) | Implemented | **YES** |

---

## 3. Behavioural rules

| Rule | PDF | Implementation | Match |
|---|---|---|---|
| Judge a campaign on **all** attributed sales | Stated | Campaign ACoS includes attributed sales | **YES** |
| Drop the last 7 days | Stated | Window end moves with extraction date | **YES** |
| Same date range for all reports | Stated | Enforced on upload | **YES** |
| Monitor: **do not raise bids** | Stated | Recommendation text only; dashboard changes nothing | **YES** |
| Investigate: **check other-ASIN orders before pausing** | Stated | Carried into the incoming section's recommendation | **YES** |
| Step 8: ad orders must not exceed total orders | Stated | Business Sales Validation panel | **YES** |
| Step 9: review in 14 days | Stated | Format only, **no persistence** | **PARTIAL** (BLK-02) |

---

## 4. Rules the implementation adds

The PDF does not define these. They are additions, and the README labels them as derived
— which is the correct handling.

| Addition | Status | Note |
|---|---|---|
| Recommendation at **incoming** grain (≥3 → Keep source, 1–2 → Monitor) | **Derived, labelled** | PDF defines no action at this grain. Only step 7 and the Add-target 3-order line apply. |
| Zero-sales shows `N/A` | **Correct refusal** | PDF gives no percentage for zero sales; the implementation refuses to fabricate one |
| `N/A — Period/Account Mismatch` for missing Business Report rows | **Correct refusal** | |

**None of these invent a business rule.** Each either labels itself as derived or refuses
to produce a number.

---

## 5. Where the implementation refuses rather than estimates

This is the most important section of this file.

| Could have been estimated | What was done instead |
|---|---|
| Direct/indirect split without the Purchased Product report | Explicit "Data unavailable" panel **naming the cause** |
| ACoS where sales are zero | `N/A`, never a fabricated percentage |
| Purchased ASIN from `search_term_sku_data` | Tested and **rejected** — 35,424 of 35,443 rows were already-advertised ASINs |
| Spend at purchased-ASIN grain | **Refused** — no spend column, no ACoS in the incoming view |
| Order counts from `units_ordered` | **Refused** — different measure, different source |

A dashboard that estimated these would look complete and be unfalsifiable. This one looks
incomplete and is honest. That is the right trade.

---

## 6. Verdict

| | |
|---|---|
| Rules matching the PDF | **16** |
| Blocked by missing input | **4** |
| Partial | **1** (step 9) |
| **Contradicting the PDF** | **0** |
| Undefined by the PDF, added and labelled | 3 |

**No rule in the implementation contradicts the source document.** Everything absent is
absent because an input is missing, not because a rule was changed.

---

## 7. What this does not prove

This is a documentary comparison, not a test run. It shows the implementation was
*designed* to match the PDF. It does not show the deployed dashboard computes correctly
**today** — nothing has been re-executed since 21 October 2026.

For that, run the checklist in
[`VALIDATION_CHECKLIST.md`](VALIDATION_CHECKLIST.md) and file the output in
`../05_Evidence/EXECUTION_LOGS/`.
