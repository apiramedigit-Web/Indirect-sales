# Handover

**Project:** Sponsored Products — Indirect Sales Analysis (25% ACoS Cap)
**Prepared:** 31 December 2026
**Skill:** 10 — Unknown Developer Test

---

## 1. The first thing to understand

**This folder is documentation. The working project is somewhere else.**

| What | Where |
|---|---|
| **The actual project** | `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\` |
| The deploy folder | `C:\Users\LED 222\eBay_Final_Output_Sales\11_Indirect_Sales_App\` |
| The live dashboard | `https://indirect-sales-analysis.vercel.app/#overview` |
| Its own 31 KB README | `10_Indirect_Sales\README.md` — **more detailed than anything here** |
| This AIOS pack | `C:\Users\LED 222\Documents\Indirect_Sales_Analysis\` |

If you want to change how the dashboard works, go to `10_Indirect_Sales`. If you want to
know why decisions were made, stay here.

---

## 2. What the project does, in four lines

Amazon judges an ad campaign on the ASIN it advertises. The business judges it on every
sale it caused, including sales that landed on *other* ASINs. The rule is that a
campaign's average ACoS stays at or below 25%, counting all attributed sales. The
dashboard shows which campaigns breach that and by how much.

**The dashboard recommends. It changes nothing** — no bid, no pause, no negative keyword.

---

## 3. Status

| Steps 1, 2, 3, 6, 7, 8 | **Live** |
|---|---|
| Steps 4, 5, 9 | **Blocked or partial** |

The Sponsored Products **Purchased Product report is not in either database**, so the
direct/indirect split the workflow is named after cannot be computed from the warehouse.
It is **not estimated** — blocked panels say so on screen.

A manual console upload works around it. That is how the current snapshot exists.

Full detail: [`../00_Project_Management/BLOCKER_RESOLUTION.md`](../00_Project_Management/BLOCKER_RESOLUTION.md)

---

## 4. Running it

```bash
cd "C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales"

python extract_indirect.py     # read-only SELECTs -> data/indirect_dataset.json
python read_reports.py         # uploaded console exports -> data/reports.json
python build_indirect.py       # template + dataset -> indirect-sales-analysis.html
python validate_indirect.py    # SQL reconciliation + page structure
```

`extract_indirect.py` reads `WLP_SOURCE_DB_URL` (ledsone warehouse, read-only
`tech_user`). **Nothing in that folder writes to any database.**

Edit `template/indirect_template.html`, never the built `indirect-sales-analysis.html`.

---

## 5. Deploying — three things that will catch you

All three cost time on 21 October 2026. They are recorded so they cost nobody time again.

### 5.1 Deploy from one level up

The Vercel project's **Root Directory is `11_Indirect_Sales_App`**. Run `vercel deploy`
inside that folder and it fails with:

```
Root Directory "11_Indirect_Sales_App" does not exist
```

The CLI uploads the current directory, then looks for the root directory *inside* it.
Deploy from `eBay_Final_Output_Sales\`, or stage a directory holding `.vercel/` beside an
`11_Indirect_Sales_App/` copy.

### 5.2 Protection must stay `"all"`

It was once `ssoProtection.deploymentType = "all_except_custom_domains"`, which **exempts
project domains**. `indirect-sales-analysis.vercel.app` served the entire dashboard to
anonymous requests while only the generated production URL was protected.

> **Never assume "Vercel Authentication is enabled" means production is covered.**
> Test with plain `curl`. It must return **302 to `vercel.com/sso-api`**.

### 5.3 Copy the build to both files

`/` serves the dashboard only because the build is copied over **both**
`public/index.html` **and** `public/dashboard.html`. An old "Not available" stub at
`index.html` is what once made production look un-updated.

### Account constraints

| | |
|---|---|
| Vercel project | `indirect-sales-analysis` (`prj_mKwiJk5Ui0yJRaPdeCkjFkNBjecG`) |
| Team | `apiramedigit-labs-projects` · `apiramedigit@gmail.com` |
| Plan | **Hobby** |

Hobby allows **no team members**, so only the owner can open the dashboard. Password
Protection, Trusted IPs and shareable links all need Pro or Enterprise. Authenticated
verification uses `vercel curl <url>`.

**The CLI token lives in `~/AppData/Roaming/com.vercel.cli/Data/auth.json`. Read it
inside a script, never echo it.**

---

## 6. The one concept to get right

Every indirect sale is **one relationship** read from two ends:

- **Outgoing** — what my ASIN's ads sold on other products (`advertised_asin = target`)
- **Incoming** — what other products' ads sold of my ASIN (`purchased_asin = target`)

**Never add them together.** Same relationships, opposite ends — summing double counts.
`upTotals`, `upAliRows` and `upCampRows` are deliberately untouched by the incoming code.

**Never build the incoming view by filtering the outgoing slice.** It tests the
*advertised* side and will find nothing.

Full explanation: [`../01_Discovery/DATA_RELATIONSHIP.md`](../01_Discovery/DATA_RELATIONSHIP.md)

---

## 7. Unknown Developer Test

Can a developer who has never seen this project, using only this pack and its links:

| | |
|---|---|
| Understand the objective | **PASS** |
| Find the real repository and folder | **PASS** |
| Run the pipeline | **PASS** |
| Deploy it safely | **PASS** — the three traps are written down |
| Understand the business rules | **PASS** — with the PDF named as authority |
| Understand the database mapping | **PASS** |
| Know what is blocked and why | **PASS** |
| Avoid double counting | **PASS** |
| Know what is unverified | **PASS** |
| **Confirm the dashboard is correct today** | **FAIL** — nothing has been re-run since 21 Oct 2026 |
| **Know who owns the blockers** | **FAIL** — 3 of 4 open blockers are unassigned |

**Result: PASS with two stated gaps.** Both are gaps in the project's state, not in this
documentation.

---

## 8. Hand-off actions

| Priority | Action | Owner |
|---|---|---|
| **P0** | Assign an owner to BLK-01 (Purchased Product ingest) | Data/sync owner |
| **P1** | Decide the attribution window (BLK-03) | @Utharsika |
| **P1** | Confirm the account scope (BLK-04) | Scope owner |
| **P1** | Re-run validation and file evidence | Whoever takes this on |
| **P2** | Decide where the step-9 log persists (BLK-02) | Data owner |
| **P2** | Decide whether Hobby is adequate | Account owner |

---

**Related:** [`NEXT_STEPS.md`](NEXT_STEPS.md) ·
[`../00_Project_Management/PROJECT_OVERVIEW.md`](../00_Project_Management/PROJECT_OVERVIEW.md) ·
[`../01_Discovery/EXISTING_ASSET_SEARCH.md`](../01_Discovery/EXISTING_ASSET_SEARCH.md)
