# Next Steps

**As at:** 31 December 2026

---

## The single most useful action

> **Assign an owner to BLK-01 — ingesting the Sponsored Products Purchased Product
> report into `amazon_campaigns`.**

Nothing else restores the half of the workflow that is missing. Steps 4 and 5, the
Add-target rule and six of nine ASIN table columns all wait on this one input.

The work is a data-sync task, not a dashboard task. **The dashboard needs no change** —
every blocked panel fills the moment the report arrives.

---

## P0

| # | Action | Acceptance | Owner |
|---|---|---|---|
| 1 | Assign BLK-01 to a named person | A name in `BLOCKER_RESOLUTION.md` | Manager |
| 2 | Ingest the Purchased Product report on the same daily sync as `performance_data` | `validate_indirect.py` reports a non-zero column match | Data/sync owner |

---

## P1 — decisions before more building

These cannot be guessed. Each changes what "correct" means.

| # | Question | Why it matters | Owner |
|---|---|---|---|
| 3 | Which attribution window — 1, 7, 14 or 30 day? | **Changes every figure on the dashboard.** Currently inherited from the export's `7 Day` columns, never chosen. | @Utharsika |
| 4 | Is LEDSone + DC Voltage the intended scope? | The list originally supplied was the **eBay** account list; those carry item IDs, not ASINs. Still unconfirmed. | Scope owner |
| 5 | Does the cap apply per account or across both? | The PDF says "every campaign" and does not segment by account. | Workflow author |
| 6 | Where should the step-9 action log persist? | No table exists, so the 14-day review cannot be tracked. | Data owner |

---

## P1 — verification

| # | Action | Acceptance |
|---|---|---|
| 7 | `curl` the live URL | **302 to `vercel.com/sso-api`**. Do this first — the site once served the whole dashboard anonymously. |
| 8 | Re-run `validate_indirect.py` and the 8 `test_*.py` scripts | Output filed in `05_Evidence/EXECUTION_LOGS/` |
| 9 | Screenshot the dashboard showing its snapshot header | Filed in `05_Evidence/SCREENSHOTS/` |

Until 7 and 8 exist, the dashboard's state **today** is unverified. Everything recorded
in this pack is from 21 October 2026.

---

## P2

| # | Action | Note |
|---|---|---|
| 10 | Build the action-log store | Depends on #6 |
| 11 | Decide the refresh cadence | The snapshot is manual today |
| 12 | Decide whether the Hobby plan is adequate | Hobby allows no team members — **only the owner can open the dashboard** |
| 13 | Search GitHub, n8n and OpenFlow for existing indirect-sales assets | The three areas skipped in `EXISTING_ASSET_SEARCH.md` |

---

## Deliberately not doing

| | Why |
|---|---|
| Rebuilding the dashboard | It exists and is deployed |
| Writing SQL in `02_SQL` | The queries exist in `extract_indirect.py` |
| Copying the HTML into `04_Output` | Creates a second ageing copy of the figures |
| Estimating the direct/indirect split | The workflow is named after it; estimating it would make every figure unfalsifiable |
| Changing any threshold | The PDF is the authority, not this pack |

---

## Review

This pack should be re-checked against the canonical project whenever:

- the source PDF is revised
- the cap changes
- BLK-01 clears
- the account scope is confirmed

**Nothing here has a deadline, because none was set.** Dates will not be invented to
make the plan look finished.
