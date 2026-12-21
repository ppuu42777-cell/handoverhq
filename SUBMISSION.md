# HandoverHQ — Hackathon Submission Package

**Hackathon:** AWS Amplify Your Ideas  
**Category:** Workplace Efficiency  
**Project Name:** HandoverHQ — Shift-Handover Risk Brief Tool for Research Labs and Small Factories

---

## Submission Links (Fill Before Final Submit)

- **AWS Amplify Live URL:** `[PLACEHOLDER: https://main.<your-app-id>.amplifyapp.com]`
- **Demo Video URL:** `[PLACEHOLDER: https://youtu.be/<your-video-id>]`
- **Public Source Repository URL:** `[PLACEHOLDER: https://github.com/<your-username>/handoverhq]`
- **AWS Builder Center Article URL:** `[PLACEHOLDER: https://community.aws/content/<your-article-slug>]`

---

## Short Description (Tagline / Summary)

HandoverHQ is a lightweight, single-file shift-handover risk brief application for research labs and small factories. It replaces scattered clipboards and chat threads with automatic 0-100 risk scoring, prioritized shift briefs, an aggregated equipment watchlist, an auditable acknowledge/close workflow, and one-click Markdown and print-ready exports.

---

## Detailed Project Description

### The Problem
During shift turnovers in research laboratories and small manufacturing shops, critical equipment anomalies, overdue maintenance tasks, and safety controls often get lost across verbal handoffs, paper clipboards, and unstructured chat messages. Without objective risk prioritization or formal incoming-shift acknowledgement, minor issues escalate into spoiled lab runs, unplanned downtime, or workplace safety incidents.

### The Solution
**HandoverHQ** streamlines shift transitions into a clear, disciplined workflow:
1. **Unified Lab & Factory Register:** Tracks shift handover entries with equipment tags, operational areas, risk levels, impact categories, owners, shifts, due times, and action notes (pre-loaded with 8 realistic sample entries across wet chemistry, cleanroom, microbiology, QC analytics, CNC machining, packaging, and utilities).
2. **Automatic Risk Scoring (0-100):** Dynamically calculates priority using Severity (8-45), Due Urgency (2-28), Workflow Status (2-15), and Operational Impact (2-12) — surfacing overdue, unacknowledged risks ahead of lower-urgency items with transparent point breakdowns.
3. **Prioritized Shift Brief:** Auto-generates an actionable shift brief featuring Top Risks, Overdue Items, and an aggregated Equipment Watchlist highlighting assets with multiple open anomalies.
4. **Accountable Workflow & Audit Log:** Operators formally Acknowledge, Close, or Reopen entries with verification notes; every mutation and brief export is logged in a searchable audit trail and per-item history timeline.
5. **Instant Distribution:** Exports the shift brief as a clean Markdown (`.md`) download, copies Markdown to clipboard, or prints a clipboard-ready brief with physical sign-off lines using `@media print`.
6. **Zero-Friction Deployment:** Pure HTML/CSS/JS in a single `index.html` with `localStorage` persistence, responsive dark-sidebar UI, crisp inline SVG icons, and zero external CDN dependencies — running offline locally or at $0/month on AWS Amplify Hosting Free Tier.

### Technology Stack
- **Frontend:** Pure HTML5, CSS3 (custom design tokens, responsive layout, `@media print`), Vanilla JavaScript (ES5/ES6 compatible, zero frameworks, zero external CDNs)
- **Persistence:** Browser `localStorage` with structured state serialization and sample dataset reset
- **Hosting:** AWS Amplify Hosting (Static Single-File Deployment)

### AI Assistance Disclosure
HandoverHQ and its accompanying documentation were built with the assistance of an AI coding assistant, with full syntax verification, functional testing, and editorial review prior to submission.

---

## Pre-Submission Checklist

- [ ] **Deploy to AWS Amplify Hosting**
  - [ ] Upload or connect repository containing `index.html` to AWS Amplify Console
  - [ ] Confirm live HTTPS deployment loads cleanly with zero console errors
  - [ ] Replace the `[PLACEHOLDER]` AWS Amplify Live URL above
- [ ] **Verify Live Application Features**
  - [ ] Confirm 8 sample lab/factory handover entries load with live stats dashboard
  - [ ] Test adding, editing, and deleting an entry
  - [ ] Test search and filters (Risk Level, Status, Area, Sort)
  - [ ] Test Acknowledge, Close, and Reopen workflow and confirm Audit Log records updates
  - [ ] Test Prioritized Brief view (Top Risks, Overdue Items, Equipment Watchlist)
  - [ ] Test Export Brief (.md) download and Print Brief layout (`Ctrl/Cmd + P`)
  - [ ] Confirm `localStorage` persistence across page reload and responsive layout on mobile width
- [ ] **Record Demo Video (Recommended: 2-3 minutes)**
  - [ ] Show Dashboard & Stats overview + Automatic Risk Scoring explanation
  - [ ] Demonstrate filtering, Acknowledge/Close workflow, and Audit Log entry
  - [ ] Open Equipment Watchlist and Prioritized Brief view
  - [ ] Trigger Export Brief (.md) and Print-Friendly preview
  - [ ] Upload video and replace the `[PLACEHOLDER]` Demo Video URL above
- [ ] **Publish AWS Builder Center Article**
  - [ ] Copy and polish `ARTICLE.md` into AWS Builder Center
  - [ ] Add live Amplify screenshot(s) and link to the deployed app
  - [ ] Publish and replace the `[PLACEHOLDER]` Article URL above
- [ ] **Final Hackathon Portal Submission**
  - [ ] Select category: **Workplace Efficiency**
  - [ ] Confirm public repo includes `index.html`, `README.md`, `ARTICLE.md`, `SUBMISSION.md`
  - [ ] Verify AI disclosure is clearly stated in README and submission form
  - [ ] Submit before the hackathon deadline
