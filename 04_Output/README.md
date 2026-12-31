# 04_Output — intentionally empty

**There is no output file in this folder, and there should not be one.**

---

## Where the deliverable actually is

| | |
|---|---|
| **Live dashboard** | `https://indirect-sales-analysis.vercel.app/#overview` |
| **Built file** | `C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales\indirect-sales-analysis.html` |
| **Size** | 15.9 MB — opens directly in a browser. No server, no external requests, no credentials. |
| **Current snapshot** | UK · DC Voltage and LEDSone · SP + SD · 2026-10-01 → 2026-10-18 · read 2026-10-21 15:36:30 |

---

## Why nothing is copied here

Copying the dashboard into this folder would produce a **second copy of the figures**
that stops matching the real one the next time it is rebuilt. Somebody would then open
the nearer file and act on stale numbers.

That is the precise failure mode
[`../01_Discovery/DUPLICATE_TRUTH_ASSESSMENT.md`](../01_Discovery/DUPLICATE_TRUTH_ASSESSMENT.md)
classifies **RED**.

The same reasoning keeps `data/*.json` out of this folder.

---

## The rule for this folder

> **Do not paste a figure from the dashboard into any file in this project.**
> Link to the dashboard instead.

If this project ever produces a genuine output of its own — something the canonical
project does not — it belongs here, with the date it was produced and the snapshot it
came from.

As at 31 December 2026 it has produced none. It is documentation.

---

## How to rebuild the real deliverable

```bash
cd "C:\Users\LED 222\eBay_Final_Output_Sales\10_Indirect_Sales"
python extract_indirect.py
python read_reports.py
python build_indirect.py
python validate_indirect.py
```

To deploy, read
[`../06_Handover/HANDOVER.md`](../06_Handover/HANDOVER.md) first — `vercel deploy` must
run one level **above** `11_Indirect_Sales_App`, and the protection setting has caught
people out before.
