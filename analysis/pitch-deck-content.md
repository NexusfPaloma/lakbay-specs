# Lakbay — Pitch Deck Content & Source Traceability

**Project Title:** Development of an Android-Based Crowdsourced PUV Proximity Alert and Regulatory Compliance Platform Using Supabase and Node.js for Philippine Commuters  
**Short Name:** Lakbay  
**Company / Team:** Bayanihan  
**Proponent:** Nexus F. Paloma (`nexuspaloma24@gmail.com`)  
**Repository:** https://github.com/NexusfPaloma/lakbay-specs  
**Academic Period:** `2627S1` (`2026-08-10` to `2026-12-21`)  
**Editable Deck File:** `lakbay-specs/analysis/Pitch Deck.pptx`

---

## Visual & Typography Compliance (Baseline Design Rubric)

- **Slide Format:** 16:9 Widescreen (`13.333" × 7.5"`), visual-first layout with actual conceptual software mockups (Android app + LPTRP Web Portal), 300-DPI charts, and **large key points** (zero bullet lists and zero paragraphs on slides).
- **Primary Font (Sans-Serif):** **Segoe UI** — Titles, headings, KPI tiles, and large key points.
- **Secondary Font (Serif):** **Georgia** — Taglines, role sublabels, and chart emphasis callouts.
- **Strict Font Size Hierarchy:**
  - **Titles:** `34–40 pt, bold` (`40 pt` on Slide 1, `34 pt` on Slide 7 — within `32–40 pt`)
  - **Taglines:** `20–22 pt` (`22 pt` on Slide 1, `20 pt` on Slide 7 — within `18–24 pt`)
  - **Headings:** `24–30 pt, bold` (`30 pt` slide titles, `24–28 pt` card/KPI headings — within `24–32 pt`)
  - **Body / Large Key Points:** `18–22 pt` (**no body text below `18 pt`** — within `18–24 pt`)
  - **Footnotes / Source Citations:** `11 pt` (within `10–12 pt`)

---

## Slide-by-Slide Key Points & Visuals

### Slide 1 — Project Name, Tagline, & Team Contact
- **Visual:** Conceptual Android App Hero Mockup (`lakbay_hero_mockup.png`) showing spatial grid privacy (`No PII`), `~3 min` PUV proximity card, and flood detour alert.
- **Title (`40 pt bold`):** `LAKBAY` (Company: `BAYANIHAN`)
- **Tagline (`22 pt Georgia italic`):** *Privacy-First PUV Proximity Alerts & LPTRP Compliance for Philippine Commuters*
- **Large Key Points (`18 pt`):** `Android + Web` · `DPA 2012 Native` · `Supabase + Node`
- **Contact (`18 pt`):** `Proponent: Nexus F. Paloma (VSU)` · `Email: nexuspaloma24@gmail.com` · `Repo: github.com/NexusfPaloma/lakbay-specs`
- **Footnote (`11 pt`):** Full approved title & Adviser `Mr. Rodney M. Maniego Jr. (2627S1)`.

### Slide 2 — The Problem
- **Heading (`30 pt bold`):** `The Problem: Blind Commutes & Privacy Risk`
- **KPI Graphics (`28 pt` + `18 pt`):** `35 Findings` (Verified across 7 factors) · `3% / PHP 5M` (Max NPC privacy fine) · `5 µg/m³ PM2.5` (WHO roadside air limit)
- **4 Large Key-Point Cards (`24 pt` heading + `19 pt` key point, zero bullets):**
  - `01` **Unpredictable Waits** — No live PUV maps or schedules; terminals misalign with demand
  - `02` **Flood & Typhoon Delays** — Sudden corridor floods force reroutes and canceled trips
  - `03` **Terminal Insecurity** — Recurring harassment of women commuters; low reporting
  - `04` **LGU & Privacy Gaps** — LGUs lack LPTRP data; tracking apps erode DPA 2012 trust
- **Footnote (`11 pt`):** Sense Making citations (`Roquel et al., 2021`; `Mittal et al., 2024`; `Abad et al., 2020`; `Peralta et al., 2023`; `Mojica & Ferrer, 2022`; `Corpuz et al., 2023`; `Perez et al., 2022`; `NPC Cir. 2022-01`; `WHO, 2021`).

### Slide 3 — Solution (MVP & Software Mockups)
- **Heading (`30 pt bold`):** `Solution: Privacy-First Transit & LPTRP Platform`
- **Visual:** Conceptual Dual Software Mockup (`lakbay_ui_mockups.png`) depicting the Android commuter app overlapping the Next.js LPTRP Regulatory Compliance Web Portal and four-tier mediation architecture.
- **4 Large Key Points (`20 pt bold` + `18 pt`, zero bullets):**
  - **Live PUV & Flood Alerts** — Crowdsourced Android sightings
  - **Spatial Grid Privacy** — No PII trails; DPA 2012 native
  - **Ad-Supported + Plus** — Non-tracked ads or PHP 49/mo
  - **LPTRP Portal & API** — LGU analytics & density feeds
- **Scope Callout (`20 pt bold`):** `17 MVP Features • 222 UFP • 169 CFP`
- **Footnote (`11 pt`):** Business Requirements (`9` active URs, `17` FRs), Use Case Model (`26` UCs), Project Estimation (`222 UFP` / `169 CFP`), & System Architecture.

### Slide 4 — Market Opportunity
- **Heading (`30 pt bold`):** `Market Opportunity: Policy & Mobile Demand`
- **Visual:** 300-DPI Target Segment Adoption Ramp chart (`market_adoption_chart.png`) showing `5,000` free MAU, `150 → 450` `Lakbay Plus` subs, `4 → 12` LGU/Coop SaaS orgs, `3/yr` LPTRP onboardings, and `3` Density API clients (`Y1–Y10`), plus callout: *Year 5 target (12 orgs) = <1% of PH LGUs* (`18 pt Georgia`).
- **3 Large Stat Tiles (`26 pt` + `18 pt`):**
  - `~3 min | +37%` — Shorter waits & higher stop access
  - `1,642 PH LGUs` — Cities & municipalities under LPTRP
  - `97.5M (83.8%)` — Connected Filipinos on mobile web
- **Footnote (`11 pt`):** `Ashraf et al. (2023)`; `NEDA PDP 2023–2028`; `Perez et al. (2022)`; `PSA/PSGC (149 cities, 1,493 municipalities)`; `DataReportal Digital 2025 PH`; Feasibility Analysis.

### Slide 5 — Business Model
- **Heading (`30 pt bold`):** `Business Model: Dual Commuter & LGU SaaS`
- **Visual:** 300-DPI 10-Year Projected Annual Gross Inflows Stacked Bar Chart (`revenue_model_chart.png`: `PHP 178K` Y1 → `PHP 1.62M/yr` Y5–Y10), plus callout: *LGU SaaS drives 55% of Y5–Y10 inflows* (`18 pt Georgia`).
- **2 Financial KPI Tiles (`24 pt` + `18 pt`):** `PHP 55.7K` (Year 0 Outlay) · `+PHP 240.7K` (10-Yr NPV, Y2+)
- **4 Large Pricing Key Points (`18 pt bold`):**
  - `LGU SaaS` — `PHP 6K–6.5K / mo`
  - `Density API` — `PHP 8,000 / mo`
  - `Lakbay Plus` — `PHP 49 / mo`
  - `Ads + Setup` — `PHP 1.50 & 15K`
- **Footnote (`11 pt`):** Approved Feasibility Analysis (`Conservative 5% + Default, 10% discount`; sustained payback `Y9`; `Y2` under Conventional Tech `NPV PHP 1.35M`).

### Slide 6 — Team
- **Heading (`30 pt bold`):** `Team Bayanihan: Lean Roles & Governance`
- **3 Visual Role Cards with Monogram Avatars (`24 pt` heading + `18 pt` Georgia role + `18 pt` key points, zero bullets):**
  - `NP` **Lead & PM** (*Nexus F. Paloma*) — Strategy & Finance · Requirements & Scope
  - `EN` **Engineering** (*Bayanihan Dev Track*) — Kotlin, Node & Next · Supabase PostGIS RLS
  - `QA` **QA & Privacy** (*Bayanihan QA Track*) — 10 Test Suites · DPA 2012 & Releases
- **Governance Strip (`18–19 pt`):** `Adviser: Mr. Rodney M. Maniego Jr. (VSU) | External DPA Legal & Audit Budgeted` · `Planning & Analysis Complete: 35 Findings • 17 FRs • 222 UFP / 169 CFP`
- **Footnote (`11 pt`):** Feasibility Analysis (`1-founder lean sensitivity NPV +PHP 3.14M, Y2 payback`), Manuscript Ch. 7, Git Guidelines, & Budgeted External Retainers.

### Slide 7 — Call to Action
- **Title (`34 pt bold`):** `Partner With Bayanihan to Launch Lakbay`
- **Tagline (`20 pt Georgia italic`):** *Privacy-First Transit Intelligence — Ready for Design, Build, & LGU Pilots*
- **3 Giant Action Cards (`24 pt` heading + `20 pt` metric + `18 pt` key point, zero paragraphs):**
  - `01` **Approve Build** (`17 FRs • 222 UFP`) — Kick off 4-repo MVP build in 2627S1
  - `02` **Pilot With LGUs** (`4 → 12 Orgs`) — Co-design LPTRP compliance portal
  - `03` **Fund Y0 Setup** (`PHP 55,700`) — DPA legal review, test phones & permits
- **Contact Strip (`18–19 pt`):** `Bayanihan | Nexus F. Paloma • nexuspaloma24@gmail.com` · `https://github.com/NexusfPaloma/lakbay-specs`
- **Footnote (`11 pt`):** Visayas State University · Dept. of Computer Science · Adviser: `Mr. Rodney M. Maniego Jr. (2627S1)`.

---

## Artifact-to-Slide Source Review Matrix

| Slide | Focus | Supporting Repository Artifacts & Verified Sources |
| --- | --- | --- |
| 1 | Project Name, Tagline, & Contact | `business-logic-v1.0.md`, `sense-making.md`, `business-requirements.md`, `Manuscript Draft.docx`, `Bayanihan` & GitHub repo |
| 2 | Problem | `sense-making.md` (35 verified findings & APA citations) |
| 3 | Solution (MVP & Mockups) | `business-requirements.md`, `use-case-model.md`, `project-estimation.md`, `project-estimation-cosmic.md`, `01_ARCHITECTURE.md` |
| 4 | Market Opportunity | `sense-making.md`, `feasibility-analysis.md`, PSA/PSGC (`1,642` LGUs), DataReportal Digital 2025 PH (`97.5M`, `83.8%`) |
| 5 | Business Model | `feasibility-analysis.md` (10-year PHP inflows, outflows, NPV, payback) |
| 6 | Team & Governance | `feasibility-analysis.md`, `Manuscript Draft.docx`, `git-guidelines.md`, `business-logic-v1.0.md` |
| 7 | Call to Action | `feasibility-analysis.md`, `project-estimation.md`, `project-estimation-cosmic.md`, `business-requirements.md`, `Manuscript Draft.docx` |
