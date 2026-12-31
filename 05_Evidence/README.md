# 05_Evidence

**Skill:** 08 — Evidence First

Evidence lives outside the code repository. This is where it goes for this project.

> **Status: empty as at 31 December 2026.** Nothing has been run from this pack. The
> evidence quoted elsewhere in these documents comes from the canonical project's own
> records of 19–21 October 2026, and is cited as such each time.

---

## The folders

| Folder | What belongs in it |
|---|---|
| `EXECUTION_LOGS/` | Console output from `validate_indirect.py` and the 8 `test_*.py` scripts. One file per run, named with the date. |
| `QUERY_RESULTS/` | Saved result sets from read-only checks. CSV or JSON, with the query that produced them. |
| `SCREENSHOTS/` | Dashboard screenshots. Must show the snapshot header — account, date range, read time — or they prove nothing. |
| `MCP_OUTPUTS/` | Raw output from MCP tool calls used in verification. |

---

## Naming

```
YYYY-MM-DD_<what>_<result>.<ext>

2026-12-31_validate_indirect_PASS.log
2026-12-31_test_incoming_FAIL.log
2026-12-31_overview_snapshot.png
```

Date first so the folder sorts chronologically. Result in the name so a failure cannot
hide among passes.

---

## What makes a piece of evidence valid

| Requirement | Why |
|---|---|
| Dated | A figure without a date cannot be matched to a snapshot |
| Names the snapshot | Account, date range and read time — the dashboard moves |
| Shows the command that produced it | Otherwise it cannot be reproduced |
| **Failures kept, not deleted** | A suite that only ever shows passes is not evidence |

---

## What must never be stored here

| Never | Why |
|---|---|
| Database credentials, `WLP_SOURCE_DB_URL` values, Vercel tokens | The CLI token lives in `~/AppData/Roaming/com.vercel.cli/Data/auth.json`. Read it inside a script, **never echo it**. |
| A copy of `indirect-sales-analysis.html` | Second ageing copy of the figures |
| A copy of `data/*.json` | Same reason |
| Screenshots with credentials on screen | |

---

## First evidence this project needs

In order of usefulness:

1. **`curl` against the live URL** — must return **302 to `vercel.com/sso-api`**. This
   one caught a real exposure on 21 October, when project domains were exempt from
   protection and the dashboard was served to anonymous requests.
2. A full run of `validate_indirect.py` with today's date.
3. The 8 `test_*.py` runs.
4. A dashboard screenshot showing the current snapshot header.

Until at least 1 and 2 exist, the state of the dashboard today is **unverified** — see
[`../03_Validation/VALIDATION_CHECKLIST.md`](../03_Validation/VALIDATION_CHECKLIST.md).
