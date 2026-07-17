# GRC Risk-Register Dashboard

A single-file, zero-dependency enterprise risk and compliance dashboard. It
renders a composite risk register as an interactive report: KPIs, a residual
risk heat map, treatment and category breakdowns, a NIST CSF control-coverage
view, and a sortable, filterable register. Open `index.html` in any browser; no
build step, no server, no data leaves the page.

---

## Quick Overview

**What it shows:**
- Five executive KPIs (total risks, high/critical count, average residual score, open treatments, overdue items)
- A 5x5 residual risk heat map (likelihood x impact) with per-cell risk IDs
- Risks by treatment status, category, and residual severity
- Control coverage across the six NIST CSF 2.0 functions (Govern, Identify, Protect, Detect, Respond, Recover)
- A sortable and filterable risk register with inherent vs. residual scoring

**How it is built:**
- One `index.html`, vanilla JavaScript, Chart.js from CDN
- Data model embedded as a JavaScript array; swap it for your own register
- Light-mode, responsive layout

---

## Scoring Model

Each risk carries an inherent score and a residual score on a standard 5x5
scale, where `score = likelihood x impact`. Residual reflects the effect of
implemented controls. Severity bands:

| Band | Score |
|---|---|
| Low | 1 to 6 |
| Medium | 8 to 12 |
| High | 15 to 16 |
| Critical | 20 to 25 |

Framework mappings: NIST CSF 2.0 functions and ISO/IEC 27001:2022.

---

## Data

The register in `index.html` (the `RISKS` array) is an illustrative composite
for a fictional company, Stark Industries, consistent with the other pieces in
this portfolio. It contains no real or personal data. To reuse the dashboard,
replace the `RISKS` array with your own entries; every visual recomputes
automatically. Fields per risk:

```
id, title, category, owner,
il, ii   // inherent likelihood / impact (1-5)
rl, ri   // residual  likelihood / impact (1-5)
ctrl     // count of implemented controls
treat    // Mitigate | Transfer | Accept | Avoid
status   // Open | In Progress | Monitored | Closed
due      // YYYY-MM-DD
csf      // NIST CSF function
```

---

## Usage

```bash
# Just open it
open index.html          # macOS
# or serve it
python3 -m http.server   # then browse to localhost:8000
```

---

## Files

```
grc-risk-dashboard/
├── README.md (this file)
└── index.html (the dashboard: markup, styles, data, and logic)
```

---

*Part of the AI Security Engineer / GRC Portfolio*
*Risk reporting that a board and an auditor can both read*
