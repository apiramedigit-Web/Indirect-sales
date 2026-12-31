# Project Plan

**Created:** 31 December 2026

> No completion dates are invented here. A date appears only where one was actually set
> and evidenced. Everything outstanding is sequenced by dependency, not by guess.

---

## 1. What is already done

| Phase | Delivered | When | Evidence |
|---|---|---|---|
| Discovery | Database mapping, Purchased Product gap proven absent | 19 Oct 2026 | `validate_indirect.py` negative checks |
| Build | Dashboard: KPIs, ACoS-vs-cap chart, campaign table, spend gap, ASIN analysis, target list | 19–20 Oct 2026 | `indirect-sales-analysis.html` |
| Extend | Incoming Indirect Sales section | 20 Oct 2026 | `test_incoming.py`, `test_incoming_ui.py` |
| Extend | Sponsored Display reports added | 21 Oct 2026 | `test_sd_reports.py` |
| Deploy | Vercel, protection set to `all` | 21 Oct 2026 | 302 to `vercel.com/sso-api` on plain curl |
| Snapshot | Ten-report preload, 2026-10-01 → 2026-10-18 | 21 Oct 2026 15:36 | Live dashboard header |
| **Govern** | **This AIOS pack** | **31 Dec 2026** | This folder |

---

## 2. What is outstanding

Ordered by dependency. Each item names what unblocks it.

### Phase A — Decisions only (no code)

Nothing below can be built correctly until these are answered.

| # | Decision needed | Blocker | Who |
|---|---|---|---|
| A1 | Which attribution window applies (1/7/14/30 day)? | BLK-03 | @Utharsika |
| A2 | Is LEDSone + DC Voltage the intended account scope? | BLK-04 | Scope owner |
| A3 | Does the cap apply per account or across both? | — | Workflow author |
| A4 | Where should the step-9 action log persist? | BLK-02 | Data owner |

**A1 is the one that changes numbers.** Every order count and ACoS on the dashboard
depends on it, and it is currently inherited from the export's 7-day columns rather than
chosen.

### Phase B — The P0 unblock

| # | Task | Depends on | Acceptance |
|---|---|---|---|
| B1 | Assign an owner to BLK-01 | — | Named person |
| B2 | Ingest the Purchased Product report into `amazon_campaigns`, same daily sync as `performance_data` | B1 | `validate_indirect.py` reports a non-zero column match |
| B3 | Confirm the blocked panels fill | B2 | Steps 4 and 5 render figures; ASIN cols 2–6, 8 lose N/A; Add-target produces candidates |

**B2 needs no dashboard change.** The page is already built to consume the report.

### Phase C — Close the remaining workflow gaps

| # | Task | Depends on | Acceptance |
|---|---|---|---|
| C1 | Build the action-log store | A4 | A log row survives a page reload |
| C2 | Wire the 14-day review | C1 | A campaign's return under the cap is recorded |
| C3 | Re-run the full validation suite and file the evidence | B3 | `05_Evidence` populated |

### Phase D — Operating cadence

| # | Task | Depends on | Acceptance |
|---|---|---|---|
| D1 | Decide the refresh cadence (the snapshot is manual today) | B2 | Written cadence |
| D2 | Decide whether the Hobby plan is adequate | — | Hobby allows no team members; only the owner can open the dashboard |

**D2 is a real constraint, not a nicety.** On Hobby, Password Protection, Trusted IPs and
shareable links all need Pro or Enterprise. If anyone besides the owner must see this
dashboard, the plan has to change.

---

## 3. Dependency chain

```
A1 attribution window ─┐
A2 account scope ──────┼─> correct figures
A3 cap scope ──────────┘

B1 owner ─> B2 ingest ─> B3 panels fill ─> C3 evidence
A4 log destination ─> C1 log store ─> C2 14-day review
```

---

## 4. What this pack will not do

- Rebuild the dashboard.
- Produce a second set of figures.
- Write new SQL.
- Change a business rule.

Those belong to the canonical project at
`C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\`.

---

## 5. Risks

| Risk | Impact | Control |
|---|---|---|
| This pack drifts from the PDF | People act on a stale rule | Every rule names the PDF and the date it was copied |
| Someone pastes live figures into this folder | Second ageing copy of the truth | `04_Output` and `05_Evidence` hold no results |
| BLK-01 stays unowned | Half the workflow never works | Raised as the single most useful action |
| Attribution window assumed rather than decided | Every figure quietly wrong | A1 raised before any further build |
| Someone pauses a campaign on its own ACoS | Loses the sales it drove on other ASINs | Written into `BUSINESS_RULES.md` §5 as a named trap |

---

**Related:** [`BLOCKER_RESOLUTION.md`](BLOCKER_RESOLUTION.md) ·
[`../06_Handover/NEXT_STEPS.md`](../06_Handover/NEXT_STEPS.md)
