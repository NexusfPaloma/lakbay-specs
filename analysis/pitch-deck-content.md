# Lakbay — Pitch Deck Content & Source Traceability

**Project Title:** Development of an Android-Based Crowdsourced PUV Proximity Alert and Regulatory Compliance Platform Using Supabase and Node.js for Philippine Commuters  
**Short Name:** Lakbay  
**Company / Team:** Bayanihan  
**Proponent:** Nexus F. Paloma (`nexuspaloma24@gmail.com`)  
**Repository:** https://github.com/NexusfPaloma/lakbay-specs  
**Academic Period:** `2627S1` (`2026-08-10` to `2026-12-21`)  
**Editable Deck File:** `lakbay-specs/analysis/Pitch Deck.pptx`

---

## Visual & Typography Guidelines

- **Slide Format:** 16:9 Widescreen (`13.333" × 7.5"`), large-text presentation hierarchy (`12–16 pt` cards/bullets, `26–58 pt` headings and KPI callouts).
- **Primary Sans-Serif Font:** **Segoe UI** (`Segoe UI Bold` / `Semibold` for headlines, metric badges, and card titles; `Segoe UI Regular` for concise bullets and labels). Pre-installed across Windows and Microsoft PowerPoint for consistent rendering.
- **Secondary Font:** **Georgia** (`Georgia Italic` / `Regular` for the hero tagline, slide subtitles, and editorial callouts).
- **Color Palette:**
  - Deep Transit Navy (`#0F2744`) — Hero/closing canvas and primary section anchors
  - Civic Teal (`#0D9488`) — Mobility, solution, and privacy-by-design accents
  - Jeepney Amber (`#D97706`) — Alerts, key financial highlights, and milestones
  - Off-White Canvas (`#F8FAFC`) & Crisp White Cards (`#FFFFFF`) — High readability

---

## Slide-by-Slide Content

### Slide 1 — Title, Tagline, & Team Contact

- **Project Name:** LAKBAY
- **Company / Team:** Bayanihan
- **Full Approved Title:** Development of an Android-Based Crowdsourced PUV Proximity Alert and Regulatory Compliance Platform Using Supabase and Node.js for Philippine Commuters
- **Tagline:** *Privacy-First Crowdsourced PUV Proximity Alerts & LPTRP Compliance for Philippine Commuters*
- **Hero Metric Cards:** `17 FRs` (Approved MVP Scope) · `222 UFP / 169 CFP` (ISO-Aligned Sizing) · `DPA 2012` (Privacy-by-Design Spatial Grids)
- **Team & Contact Block:**
  - Company / Team: `Bayanihan` · Proponent: `Nexus F. Paloma`
  - Institution: Department of Computer Science, Faculty of Computing, Visayas State University
  - Project Adviser: `Mr. Rodney M. Maniego Jr.` · Term: `Aug 10 – Dec 21, 2026 (2627S1)`
  - Contact & Repository: `nexuspaloma24@gmail.com` · `https://github.com/NexusfPaloma/lakbay-specs`
- **Supporting Artifacts:**
  - `lakbay-specs/analysis/business-logic-v1.0.md`
  - `lakbay-specs/planning/sense-making.md`
  - `lakbay-specs/analysis/business-requirements.md`
  - `lakbay-specs/analysis/Manuscript Draft.docx`

---

### Slide 2 — The Problem

- **Headline:** Philippine Commuters Face Daily Uncertainty Without Privacy-Safe Transit Data
- **Top Metric Callouts (Verified from Sense Making):**
  - `35 Findings` — Peer-reviewed & regulatory scan across 7 environmental factors
  - `Up to 3% / PHP 5M` — Max NPC administrative fine for grave DPA 2012 infractions (`NPC Circular 2022-01`)
  - `5 µg/m³ PM2.5` — WHO annual air guideline underscoring roadside exposure at congested stops (`WHO, 2021`)
- **4 Evidence-Backed Pain Points:**
  1. **Unpredictable Waits & Transfer Friction:** Metro Manila terminals align with transit supply rather than commuter demand (`Roquel et al., 2021`); informal Global South transit lacks official schedules or maps (`Mittal et al., 2024`).
  2. **Flood & Typhoon Corridor Disruptions:** Metro Manila commuters alter departures, reroute, or cancel trips during floods (`Abad et al., 2020`); localized typhoon road damage sharply degrades Visayas network efficiency (`Peralta et al., 2023`).
  3. **Terminal Insecurity & Low Incident Reporting:** Women commuters in provincial areas and Pampanga face recurring harassment and terminal insecurity with persistently low reporting (`Mojica & Ferrer, 2022`; `Corpuz et al., 2023`).
  4. **LGU Capacity Gaps & Location Privacy Risk:** Devolved LPTRP planning exposes LGU analytical capacity gaps (`Perez et al., 2022`), while mobile dark patterns and graph re-identification threaten user autonomy (`Gunawan et al., 2021`; `Lee et al., 2025`).
- **Supporting Artifacts:**
  - `lakbay-specs/planning/sense-making.md`

---

### Slide 3 — The Solution (Lakbay MVP)

- **Headline:** A Privacy-by-Design Platform Uniting Commuters & Transit Planners
- **Left Column — 4 MVP Pillars (9 Active User Requirements, 17 Functional Requirements):**
  1. **Crowdsourced PUV Sightings & Alerts (`UR 1, 3, 4`):** Android app (`Kotlin`) for live PUV proximity, crowding, flood/detour/safety reports, route notifications, Google Sign-In, & guest browse.
  2. **Privacy-by-Design Location Engine (`UR 3.1, 5`):** Spatial grid snapping, personal-ID stripping, minimum aggregation thresholds, dark-pattern-free consent, & instant erasure (`RA 10173`, `NPC Circulars 2023-04 & 2023-06`).
  3. **Non-Tracked Free Tier & `Lakbay Plus` (`UR 6, 7`):** Contextual corridor ads with zero user profiling; optional premium tier for ad-free views, multi-route alerts, & offline corridor schedules.
  4. **LPTRP Compliance Portal & Density API (`UR 8, 9`):** Next.js web portal for anonymized corridor density, transit gaps, audit logs, & org onboarding, plus a rate-limited density API.
- **Right Column — Visual Diagram:** Embedded `lakbay-specs/design/system-architecture.png` (Four-tier mediation architecture: Android Kotlin + Next.js Web → Node.js/TypeScript API → Supabase/PostGIS).
- **MVP Scope Badge:** `17 FRs · 13 Data Groups · 26 Use Cases · 222 UFP / 169 CFP` (ready for implementation).
- **Supporting Artifacts:**
  - `lakbay-specs/analysis/business-requirements.md`
  - `lakbay-specs/analysis/use-case-model.md`
  - `lakbay-specs/design/system-architecture.png`
  - `lakbay-specs/analysis/project-estimation.md` & `project-estimation-cosmic.md`
  - `lakbay-specs/development/skills/01_ARCHITECTURE.md`

---

### Slide 4 — Market Opportunity

- **Headline:** Proven Real-Time Transit Gains Meet National Policy & Institutional Demand
- **Top Verified Impact Callouts:**
  - `~3 min` — Avg. commuter wait reduction from smartphone real-time transit info (`Ashraf et al., 2023`)
  - `Up to +37%` — Expansion in effective transit stop accessibility (`Ashraf et al., 2023`)
  - `PDP 2023–2028` — National priority on intermodal transit & digital connectivity (`NEDA, 2023`)
- **Left Visual — Documented Target Segment Adoption Ramp (`Y1–Y10` from Feasibility Analysis):**
  - Free Commuter Tier: `5,000` MAU (`Y1–Y10`)
  - `Lakbay Plus` Paid Subscribers: `150` (`Y1–Y2`) → `450` (`Y3–Y10`)
  - LGU & Cooperative SaaS: `4` orgs (`Y2–Y4`) → `12` orgs (`Y5–Y10`), plus `3` new LPTRP onboardings/year (`Y2–Y10`)
  - Corridor Density API: `3` institutional clients (`Y4–Y10`)
- **Right Column — Policy Drivers & Verified National Market Context:**
  - **Institutional Pull:** Devolved LPTRP mandates require local analytics for LGUs and modernizing cooperatives (`Perez et al., 2022`; `Sunio, 2025`; `World Bank, 2025`); rail corridors depend on road-based PUV feeders (`Chen et al., 2021`).
  - **Addressable Philippine Context (Verified Public Data):** `1,642` Philippine cities and municipalities (`149` cities, `1,493` municipalities across `82` provinces — `PSA/PSGC`) and `97.5M` internet users (`83.8%` penetration — `DataReportal, 2025`). Achieving the Year 5 goal of `12` institutional SaaS orgs requires `< 1%` national LGU capture.
- **Supporting Artifacts:**
  - `lakbay-specs/planning/sense-making.md`
  - `lakbay-specs/planning/feasibility-analysis.md`
  - Supplemental verified public sources: Philippine Statistics Authority (PSGC LGU count) and DataReportal Digital 2025 Philippines.

---

### Slide 5 — Business Model & Financial Viability

- **Headline:** Dual Commuter-to-Institutional Model Anchored by LGU Compliance SaaS
- **Left Visual — 10-Year Projected Annual Gross Inflows by Revenue Stream (`feasibility-analysis.md`):**
  - `Y1`: `PHP 178,200` · `Y2`: `PHP 511,200` · `Y3`: `PHP 687,600` · `Y4`: `PHP 975,600` · `Y5–Y10`: `PHP 1,623,600/yr` (`55%` of `Y5–Y10` inflows from LGU/Coop Compliance SaaS).
- **Right Column — Financial KPIs & Pricing (`Conservative 5% + Default, 10% discount`):**
  - **KPIs:** `PHP 55.7K` Year 0 Outlay · `Year 2` 1st Positive Year · `+PHP 240.7K` 10-Yr NPV (Sustained Payback `Y9`; `Y2` under Conventional Tech `NPV PHP 1.35M`; `Y5` under Accelerated `NPV PHP 432.9K`).
  - **Pricing Streams:**
    - LGU/Coop Compliance SaaS: `PHP 6,000/mo × 4` (`Y2–Y4`) → `PHP 6,500/mo × 12` (`Y5–Y10`)
    - Corridor Density API: `PHP 8,000/mo × 3` institutional clients (`Y4–Y10`)
    - `Lakbay Plus`: `PHP 49/mo × 150` (`Y1–Y2`) → `450` subs (`Y3–Y10`)
    - Non-Tracked Corridor Ads: `PHP 1.50/MAU/mo × 5,000` free MAU (`Y1–Y10`)
    - LPTRP Setup Fees: `PHP 15,000/org × 3` new orgs/yr (`Y2–Y10`)
  - **Sensitivity Discipline:** Lean post-Y4 payroll is key; `-25%` adoption (`-PHP 1.63M`), `-20%` pricing (`-PHP 1.25M`), `+1 yr` launch delay (`-PHP 1.19M`), or early hiring (`-PHP 891K`) turn NPV negative.
- **Supporting Artifacts:**
  - `lakbay-specs/planning/feasibility-analysis.md`

---

### Slide 6 — Team & Execution Governance

- **Headline:** Bayanihan's Lean Cross-Repository Roles & Compliance Governance
- **3 Documented Functional Tracks (`Bayanihan`):**
  1. **Lead Founder & Project Manager (`Nexus F. Paloma`):** BS Computer Science proponent (Visayas State University); authored Sense Making (`35` findings), 10-year Feasibility Analysis, Business Requirements, Use Case Model, and scope governance under the Conservative 5% model.
  2. **Engineering & Architecture Track (`Bayanihan Engineering`):** In-house 4-repository execution (`specs`, `api`, `android`, `web`), Supabase/PostGIS schema & RLS policies, Node.js/TypeScript mediation API, Kotlin/Compose Android client, and Next.js compliance web portal.
  3. **QA, Security & Compliance Track (`Bayanihan QA & Privacy`):** 10 planned test suites covering all 17 MVP FRs, DPA 2012 / NPC Circular 2023-04 & 2023-06 verification, and `main → beta → release` maturity gates (`git-guidelines.md`).
- **Advisory Oversight & Budgeted External Support:**
  - **Project Adviser:** `Mr. Rodney M. Maniego Jr.` (Dept. of Computer Science, Visayas State University)
  - **Budgeted External Services (`feasibility-analysis.md`):** External DPA 2012 / PIA legal counsel (`PHP 15K` Y0 + `15K/yr`), UI/brand graphics kit (`PHP 12K`), bookkeeping/BIR retainer (`PHP 18K/yr`).
- **Execution Readiness (`2627S1`):** Planning & Analysis deliverables 100% complete (`35` findings, `17` FRs, `26` use cases, `222 UFP` / `413 SFP` / `169 CFP`); lean 1-founder sensitivity raises 10-year NPV to `+PHP 3.14M` (payback `Y2`).
- **Supporting Artifacts:**
  - `lakbay-specs/planning/feasibility-analysis.md`
  - `lakbay-specs/analysis/Manuscript Draft.docx` (Front Matter & Chapter 7)
  - `lakbay-specs/development/git-guidelines.md`
  - `lakbay-specs/analysis/business-logic-v1.0.md`

---

### Slide 7 — Call to Action

- **Headline:** Partner With Bayanihan to Launch Privacy-First Transit Intelligence
- **3 Concrete Asks & Next Steps (`2627S1`):**
  1. **01 — Approve MVP Proposal & Launch Build (`17 FRs · 222 UFP · 169 CFP`):** Authorize transition from completed Planning & Analysis into schema/API design and in-house build across all 4 repositories during `2627S1`.
  2. **02 — Co-Design LGU & Cooperative Pilots (`4 Orgs Y2 → 12 Orgs Y5`):** Partner with early local government units and transport cooperatives to co-design LPTRP compliance dashboards (`55%` of `Y5–Y10` projected inflows).
  3. **03 — Support Year 0 Pre-Launch Readiness (`PHP 55,700`):** Fund external DPA 2012 legal & PIA review (`PHP 15K`), two Android GPS test devices (`PHP 16K`), permits & Play Console (`PHP 12.7K`), and brand/UI kit (`PHP 12K`).
- **Closing Contact Strip:**
  - `Bayanihan` · Proponent: `Nexus F. Paloma` · Email: `nexuspaloma24@gmail.com`
  - Repository: `https://github.com/NexusfPaloma/lakbay-specs` · Adviser: `Mr. Rodney M. Maniego Jr.` · Visayas State University (`2627S1`)
- **Supporting Artifacts:**
  - `lakbay-specs/planning/feasibility-analysis.md`
  - `lakbay-specs/analysis/project-estimation.md` & `project-estimation-cosmic.md`
  - `lakbay-specs/analysis/business-requirements.md`
  - `lakbay-specs/analysis/Manuscript Draft.docx`

---

## Artifact-to-Slide Traceability Matrix

| Slide | Focus | Supporting Repository Artifacts & Verified Sources |
| --- | --- | --- |
| 1 | Project Name, Tagline, & Contact | `business-logic-v1.0.md`, `sense-making.md`, `business-requirements.md`, `Manuscript Draft.docx`, user-supplied `Bayanihan` & GitHub repo |
| 2 | Problem | `sense-making.md` (35 verified findings & APA citations) |
| 3 | Solution (MVP) | `business-requirements.md`, `use-case-model.md`, `system-architecture.png`, `project-estimation.md`, `project-estimation-cosmic.md`, `01_ARCHITECTURE.md` |
| 4 | Market Opportunity | `sense-making.md`, `feasibility-analysis.md`, PSA/PSGC LGU count (`1,642` cities & municipalities), DataReportal 2025 (`97.5M` internet users, `83.8%`) |
| 5 | Business Model | `feasibility-analysis.md` (10-year PHP inflows, outflows, NPV, payback, sensitivity) |
| 6 | Team & Governance | `feasibility-analysis.md`, `Manuscript Draft.docx`, `git-guidelines.md`, `business-logic-v1.0.md` |
| 7 | Call to Action | `feasibility-analysis.md`, `project-estimation.md`, `project-estimation-cosmic.md`, `business-requirements.md`, `Manuscript Draft.docx` |
