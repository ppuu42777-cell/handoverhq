# HandoverHQ

**Shift-Handover Risk Brief Tool for Research Labs and Small Factories**

Built for the **AWS Amplify Your Ideas** hackathon (**Workplace Efficiency** category).

HandoverHQ replaces scattered shift notes, spreadsheets, and verbal handoffs with an automated, risk-prioritized shift brief. Outgoing and incoming shift leads can log lab and floor anomalies, automatically rank active hazards on a transparent 0-100 risk score, track equipment with recurring issues on an aggregated watchlist, enforce an auditable acknowledge/close workflow, and distribute clean Markdown or print-ready briefs in seconds.

---

## Features

- **Realistic Sample Dataset (8 Shift Entries):** Pre-loaded with 8 research lab and factory floor handover entries covering fume hoods, CNC mills, ISO-6 cleanroom air handlers, autoclaves, HPLC instruments, heat sealers, and compressed air utilities — complete with dynamic relative due times so overdue items and watchlist aggregation appear immediately.
- **Full CRUD Management:** Add, inspect, edit, and delete handover entries with live risk-score previews inside the entry form, field validation, and smart equipment/area autocomplete suggestions.
- **Automatic Risk Scoring (0-100 Scale):** Every active entry is scored dynamically from four transparent factors:
  - **Severity (8-45 pts):** Critical (+45), High (+32), Medium (+18), Low (+8)
  - **Due Urgency (2-28 pts):** Overdue >4h (+28), Overdue (+22), Due <=2h (+14), Due <=6h (+8), Due >6h (+2)
  - **Workflow Status (2-15 pts):** Open (+15), Monitoring (+9), Acknowledged (+2), Closed (score = 0)
  - **Operational Impact (2-12 pts):** Safety/Hazard (+12), Production/Yield (+9), Compliance/QC (+6), Routine Maintenance (+2)
- **Prioritized Brief Generation:** Automatically builds a structured shift brief containing an Executive Summary, Top Prioritized Risks with score breakdowns, Overdue Items, Aggregated Equipment Watchlist, Full Active Register, and an editable Outgoing Shift Lead note.
- **Search and Multi-Facet Filtering:** Filter the register by free-text query, risk level, status (including Active Only and Overdue Only), and facility area, with sorting by Risk Score, Earliest Due, Severity, or Recently Updated.
- **Acknowledge / Close / Reopen Workflow with Audit Log:** Explicit operator sign-off modals record who acknowledged, closed, edited, created, or deleted each item with timestamps and verification notes. Both a global searchable Audit Log and per-item history timelines are maintained automatically.
- **Equipment Watchlist View:** Automatically groups entries by asset to spotlight machines or lab instruments carrying multiple open risks (e.g., `CNC-02`) and lets operators log new issues directly against an asset.
- **Markdown Export and Copy:** Download a formatted `.md` shift brief (`handoverhq-brief-YYYY-MM-DD-HHMM.md`) or copy it directly to the clipboard for Slack, Teams, email, or wikis.
- **Print-Friendly Brief View:** Dedicated `@media print` styling hides the dark sidebar and UI controls to produce a clean, clipboard-ready physical handover sheet with outgoing/incoming signature lines.
- **Stats Dashboard & Local Persistence:** Tracks Open Risks (with Critical/High breakdown), Overdue Items, Acknowledged Rate, and Watchlist Assets. All state persists automatically in browser `localStorage`, with a one-click Reset Sample Data option.
- **Zero External Dependencies:** Pure HTML, CSS, and vanilla JavaScript in a single `index.html` file with inline SVG icons — no CDNs, no build tools, and full offline support.

---

## How to Run

### Option 1: Open Directly in Any Browser (Zero Setup)
1. Clone or download this repository.
2. Double-click `index.html` (or open it via `File -> Open` in Chrome, Edge, Firefox, or Safari).
3. Start reviewing the 8 sample handover entries, acknowledging/closing items, or switching to **Prioritized Brief**.

### Option 2: Run a Local Static Server
If you prefer serving over `http://localhost`:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

### Option 3: Deploy to AWS Amplify Hosting
1. Open the **AWS Amplify Console** and choose **Create new app**.
2. Connect your Git repository (or choose **Deploy without Git** and upload a `.zip` containing `index.html`).
3. Leave the build command empty (or set `baseDirectory: /`) since the application requires no build step.
4. Deploy and open the generated `https://*.amplifyapp.com` URL.

---

## Repository Contents

| File | Description |
| --- | --- |
| `index.html` | Complete single-file HandoverHQ web application (HTML, CSS, vanilla JS, inline SVGs) |
| `README.md` | Project overview, feature list, run/deployment instructions, and AI disclosure |
| `ARTICLE.md` | Draft AWS Builder Center article covering the build, lessons learned, and Amplify cost |
| `SUBMISSION.md` | AWS Amplify Your Ideas hackathon submission checklist and entry template |

---

## AI Disclosure

This project — including the single-file `index.html` application architecture, UI styling, automatic risk scoring logic, sample dataset, and supporting documentation (`README.md`, `ARTICLE.md`, `SUBMISSION.md`) — was built with the assistance of an **AI coding assistant**. All generated code, workflow logic, JavaScript syntax, and documentation were reviewed and verified before submission.
