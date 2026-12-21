# Building HandoverHQ: A Zero-Dependency Shift-Handover Risk Brief Tool on AWS Amplify

Shift changes are one of the highest-risk transitions in any physical operation. Whether you run a university wet-chemistry lab, an ISO-6 cleanroom, or a 15-person CNC machining and packaging shop, critical context has a habit of evaporating right at 06:00, 14:00, and 22:00. A fume hood face-velocity alarm gets jotted onto a whiteboard, a spindle thermal drift warning gets buried in a group chat, and an incoming technician starts a production run without knowing a guard filter is overdue for replacement.

For the **AWS Amplify Your Ideas** hackathon (**Workplace Efficiency** category), I built **HandoverHQ** — a single-file, zero-dependency web application that turns raw shift observations into an automatically scored, prioritized shift-handover risk brief, hosted effortlessly on AWS Amplify.

---

## The Build

My goal was to build a tool that a lab manager or floor supervisor could open on any workstation, tablet, or shared kiosk and use immediately without wrestling with logins, complex ERP menus, or brittle spreadsheets.

HandoverHQ is packaged inside a single `index.html` file built with pure HTML, CSS, and vanilla JavaScript — zero external CDNs, zero frontend build pipeline, and inline geometric SVG icons for crisp rendering online or offline. The interface uses a clean industrial-utility layout with a persistent dark navigation sidebar, a responsive workspace, and four focused operational views:

1. **Register & Stats Dashboard:** Displays live KPI cards (Open Risks with Critical/High counts, Overdue Items, Acknowledged Rate with progress bar, and Equipment Watchlist count with Peak Risk Score), a top-priority alert banner, and a searchable, multi-filterable handover register supporting search by text plus filters for risk level, workflow status, and area.
2. **Prioritized Brief:** Automatically generates an executive shift handover document featuring an Outgoing Shift Lead summary note, the Top Prioritized Risks ranked by computed score, an Overdue Items table, an aggregated Equipment Watchlist, and a full active register. It supports one-click **Markdown download (`.md`)**, clipboard copy, and a dedicated `@media print` stylesheet that strips away navigation and renders a clean physical clipboard brief complete with outgoing/incoming signature lines.
3. **Equipment Watchlist:** Aggregates active and resolved handover entries by asset (such as `CNC-02 (Haas VF-3 Mill)` or `FH-04 (Ducted Fume Hood #4)`) so recurring equipment problems jump out immediately rather than hiding across separate log rows.
4. **Workflow Audit Log:** Every creation, edit (with automatic field diffs), acknowledgement, closure, reopening, deletion, and brief export writes a timestamped, operator-attributed record into both the global searchable audit log and each individual item's timeline.

All entries, operator context, shift window selections, brief notes, and audit records persist automatically in `localStorage`. On first load, HandoverHQ seeds 8 realistic lab and factory shift entries with dynamic relative due times so anyone evaluating the app immediately sees overdue escalations, acknowledged items, resolved closures, and multi-issue equipment watchlist aggregation.

---

## Why It Matters

Small factories and research laboratories sit in an awkward operational gap. Large enterprise plants can afford dedicated Manufacturing Execution Systems (MES) and EHS platforms with custom shift-turnover modules. Small teams — often running 20 to 80 pieces of specialized equipment across two or three shifts — rely on paper logbooks, shared spreadsheets, or ad-hoc messaging apps.

Those informal tools fail in three predictable ways:
- **No prioritization:** A critical safety hazard sits visually next to a routine calibration reminder.
- **No ownership handoff:** Reading a message is not the same as formally acknowledging responsibility for an active risk.
- **No asset-level visibility:** Two "medium" issues on the same CNC mill (spindle thermal drift plus low coolant concentration) signal an urgent maintenance stop when viewed together, but look manageable when scattered across separate notes.

HandoverHQ solves all three with minimal friction. Logging an entry takes 20 seconds, incoming shift leads acknowledge or close items with structured verification notes, and the shift brief generates itself automatically.

---

## The Aha Moment

Early in the build, I initially sorted the prioritized brief strictly by static severity label (`Critical -> High -> Medium -> Low`) and then by due time. When I tested the sample dataset, something felt immediately wrong.

In the sample shift, an autoclave gasket weep (`HO-104`, High severity) had already been acknowledged by the incoming shift lead with a spare gasket staged and three hours remaining before the evening run. Meanwhile, an HPLC column backpressure spike (`HO-105`, Medium severity) was already 45 minutes overdue, still unacknowledged, and threatening a live QC assay batch.

Sorting by static severity buried the overdue, unacknowledged QC blocker beneath an already-contained High item. That realization sparked the **four-factor automatic risk scoring engine (0-100 scale)**:
- **Severity** (8 to 45 points)
- **Due Urgency** (2 to 28 points, escalating sharply once overdue)
- **Workflow Status** (Open +15, Monitoring +9, Acknowledged +2, Closed = 0)
- **Operational Impact** (Safety/Hazard +12, Production/Yield +9, Compliance/QC +6, Routine Maintenance +2)

The moment I switched the register and brief to sort by composite score — and rendered the exact point breakdown chips directly on every risk card — the prioritized brief immediately matched how an experienced shift supervisor actually triages a floor. In the sample data, overdue unacknowledged `HO-105` scores **61/100**, rising ahead of acknowledged `HO-104` (**54/100**), while overdue fume hood safety hazard `HO-101` hits **94/100** at the very top. Transparency was equally crucial: operators trust automated prioritization when they can see *why* an item scored 94 instead of staring at a black-box number.

---

## A Practical Tip for Fellow Builders

**Design the exported artifact first, then work backward into the UI and data model.**

Before styling the dashboard cards, I drafted what an actual shift lead would want printed on a single page or pasted into a shift-turnover channel: an executive readiness status, top 5 risks with clear action notes, overdue items, an asset watchlist, and an audit trail. Designing backward from the Markdown and print brief immediately exposed which fields mattered (like `impactType`, `acknowledgedBy`, and `briefSummaryNote`) and kept the form lean enough that an operator at the end of an 8-hour shift will actually fill it out.

A bonus tip for static web apps: test your relative timestamps with dynamic offsets on first load. Hardcoded dates go stale within a week, making every sample entry look "overdue by 140 days" when hackathon judges open your demo. Computing seed due times relative to `Date.now()` guarantees a crisp, realistic demo on day one or month six.

---

## What I'd Do Differently

While a local-first single-file design is unbeatable for speed, offline reliability, and zero-cost hosting, a multi-building facility quickly needs cross-device synchronization. If I were taking HandoverHQ into production for a 24/7 plant, here is what I would build next using **AWS Amplify Gen 2**:

- **Shared Cloud Persistence:** Back the register and immutable audit log with **AWS AppSync + Amazon DynamoDB** via Amplify Data so a lab technician logging an issue on a bench tablet immediately updates the control room monitor.
- **Verified Operator Identity:** Replace the editable sidebar operator field with **Amazon Cognito** authentication so acknowledgements and safety closures carry cryptographically verified user identities for ISO/GMP compliance.
- **Automated Escalations:** Trigger **Amazon SNS / SES** notifications whenever an entry's auto risk score crosses 85 or remains unacknowledged past its due window.
- **Photo Evidence Attachments:** Add **Amazon S3** (via Amplify Storage) uploads so outgoing operators can attach photos of pressure gauges, error codes, or thermal camera readings directly to a handover card.

---

## Cost to Run on AWS Amplify Free Tier

Because HandoverHQ is a static, single-file application (~164 KB uncompressed, ~30 KB gzipped over CloudFront, with zero server-side compute, zero managed database, and zero third-party asset calls), it fits comfortably inside the **AWS Amplify Hosting Free Tier**:

- **Build & Deploy:** AWS Amplify Free Tier includes **1,000 build minutes/month**. Deploying a static single-file repository takes under 1 minute (and manual drag-and-drop zip deployment consumes **0 build minutes**).
- **Hosting Storage:** Free Tier includes **5 GB stored/month**. HandoverHQ uses roughly **0.00016 GB** (~164 KB).
- **Data Served:** Free Tier includes **15 GB served/month**. Even if a facility loads HandoverHQ 10,000 times per month without browser caching, compressed CDN transfer (~30 KB per load) is roughly **0.3 GB** (~1.6 GB uncompressed) — a small fraction of the monthly Free Tier allowance.

**Total estimated monthly cost on AWS Amplify Free Tier: $0.00/month.**

Even after the 12-month Free Tier window expires, standard AWS Amplify Hosting pay-as-you-go rates ($0.01 per build minute, $0.023 per GB stored per month, and $0.15 per GB served) keep a small factory or research lab deployment well under **$0.25/month** — proving that high-impact workplace efficiency tools do not require heavy infrastructure to deliver real operational value.

---

*Disclosure: HandoverHQ and this article draft were developed with the assistance of an AI coding assistant, with human review, testing, and verification of all functionality and technical details.*
