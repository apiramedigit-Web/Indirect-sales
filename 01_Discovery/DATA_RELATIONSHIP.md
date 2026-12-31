# Data Relationships

> Reproduced for the AIOS pack from `10_Indirect_Sales\README.md`.
> **Copied 31 December 2026.**

---

## 1. The two sides of one relationship

This is the single concept that makes the whole workflow make sense, and the one that is
easiest to get wrong.

Every attributed indirect sale is **one relationship** between two ASINs:

```
  ad for ASIN A  ───clicked───>  shopper buys ASIN B
       │                               │
   advertised                      purchased
```

The same row can be read from either end:

| View | Matches on | Answers |
|---|---|---|
| **Outgoing** (ASIN Level Indirect Sales) | `advertised_asin = target` | *What did my target ASIN's ads sell on other products?* |
| **Incoming** (Incoming Indirect Sales) | `purchased_asin = target` and `advertised_asin ≠ purchased_asin` | *Which other product's ad sold my target ASIN?* |

---

## 2. The trap this cost time to learn

> **Do not build the incoming view from the outgoing slice.**

The outgoing table filters by testing `r.adv` — the **advertised** side. Any incoming
view built on that slice finds nothing, because in an incoming relationship the target is
`r.pur` and `r.adv` is some *other* product.

The incoming scan therefore reads the whole eligible Purchased Product dataset directly
and tests `r.pur`. It deliberately does **not** require `r.adv` to be a selected target.

Filtering the advertised side is exactly what loses the relationships.

---

## 3. Never add the two together

| Rule | Why |
|---|---|
| Incoming is **never** added to the outgoing table | Same relationships, read from opposite ends |
| Incoming is **never** added to the Overview KPIs | Double counting |
| Incoming is **never** added to any campaign ACoS | Double counting |

`upTotals`, `upAliRows` and `upCampRows` are untouched by the incoming code — the
separation is structural, not a convention somebody has to remember.

---

## 4. Grain and de-duplication

| | |
|---|---|
| Incoming grain | `(account, campaign, ad group, source advertised ASIN, target purchased ASIN)` |
| Rows sharing that key | **Summed** |
| Observed | 359 source rows → **355** relationships on the October upload |

The export splits some relationships across date spans — 4 of 359 on that upload. Summing
at the grain makes a split relationship one line, not two.

---

## 5. Spend has only one grain

> **Spend belongs to the advertised-product grain. Full stop.**

There is no spend column and no ACoS in the incoming view, and that is deliberate.
Allocating spend to a *purchased* ASIN is the thing to refuse: the money was spent
advertising a different product.

This is why the ASIN analysis table can show ACoS (all sales) but the incoming table
cannot show ACoS at all.

---

## 6. Business Report join

| | |
|---|---|
| Looked up | `Total order items` for the **purchased** (target) ASIN |
| Key | once per `(account, ASIN)` |
| Rendered | in a cell that spans its source rows |
| Why not per row | a per-row join reads **1,130** instead of **796** — it would multiply one ASIN's total across every source relationship |
| When absent | `N/A — Period/Account Mismatch` |

**On-screen duplication, by request (20 Oct 2026):** the same looked-up value appears
twice in the row — as **Business Total Order Items** beside the Target ASIN and as
**Business Report Orders** further along. One source, one lookup, two cells. Not a
duplicate truth; do not "fix" it.

---

## 7. Recommended action at incoming grain

The PDF defines no action at this grain, so the dashboard's recommendation here is
**derived, and labelled as derived**. Only two rules apply:

- Step 7: *check the other-ASIN orders before pausing any ASIN*
- The 3-order line of **Add target**

| Orders | Recommendation |
|---|---|
| ≥ 3 | Keep source |
| 1–2 | Monitor |

---

**Related:** [`COLUMN_MAPPING.md`](COLUMN_MAPPING.md) ·
[`../00_Project_Management/BUSINESS_RULES.md`](../00_Project_Management/BUSINESS_RULES.md)
