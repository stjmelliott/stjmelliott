# Scott Elliott

**Founder & Principal Systems Architect — [Strong Tower Consulting, LLC](https://strongtoweronline.com/)**  
Forest City, Iowa · Operating since 2008 (more than 18 years in freight transportation systems engineering)

---

## Core Engineering & Advisory Focus

- **Independent Freight TMS Advisory & Legacy Modernization:** Architecture reviews, SQL Server / Sybase / MySQL / PostgreSQL / IBM Db2 performance tuning, custom reporting rationalization, and *Stabilize / Optimize / Exit* roadmaps for North American motor carriers, private fleets, and freight brokerages (including vendor-neutral advisory for Truckmate®, TMWSuite®, McLeod LoadMaster®, and AS400 stacks).
- **ANSI X12 Freight EDI Governance:** Production parsing, structural validation, and pre-bill exception gates for EDI `204` (Load Tender), `990` (Tender Response), `214` (Shipment Status), `210` (Freight Invoice), and `997` (Functional Acknowledgment).
- **Freight SQL Data Mining, Lane Costing & Revenue Recovery:** Read-replica reporting architecture, unbilled detention leakage audits, Asset Carrier & Brokerage/3PL lane Operating Ratio / deadhead RPM drag analytics, driver settlement-to-dispatch mileage reconciliation, FMCSA carrier census analytics, and automated U.S. DOE/EIA Form EIA-888 fuel surcharge peg-scale indexing.
- **Freight AI Readiness & Data Governance:** Pre-model data hygiene, read-replica isolation, PII/rate-sheet governance, and 12-factor carrier AI readiness audits.

---

## Public Open-Source Repositories & Live Documentation Hubs (7 Repos · 6 Live `github.io` Sites)

| Repository | Live Web Explorer (`github.io`) | Description |
|---|---|---|
| **[`stc-freight-tools`](https://github.com/stjmelliott/stc-freight-tools)** | [Live Docs](https://stjmelliott.github.io/stc-freight-tools/) | Zero-dependency Node.js & Python engineering toolkit for ANSI X12 Freight EDI (`204`/`214`/`210`/`990`) validation, DOE/EIA diesel fuel surcharge peg-scale calculations, and trucking CPM / Operating Ratio analytics. |
| **[`strong-tower-freight-benchmarks`](https://github.com/stjmelliott/strong-tower-freight-benchmarks)** | [Benchmark Explorer](https://stjmelliott.github.io/strong-tower-freight-benchmarks/) | *2026 Freight TMS Architecture Monograph* and open 523-row U.S. EIA Form EIA-888 diesel retail benchmark dataset (`CSV` / `JSON`) for TMS fuel surcharge stress testing and SQL margin audits. |
| **[`freight-systems-architecture-guides`](https://github.com/stjmelliott/freight-systems-architecture-guides)** | [Architecture Guides](https://stjmelliott.github.io/freight-systems-architecture-guides/) | Empirical freight technology architecture guides and read-only ANSI SQL diagnostic blueprints covering 2026 EIA diesel FSC lag, freight AI data governance, and legacy TMS *Stabilize / Optimize / Exit* frameworks. |
| **[`freight-tms-sql-audit-queries`](https://github.com/stjmelliott/freight-tms-sql-audit-queries)** | [30-Script SQL Explorer](https://stjmelliott.github.io/freight-tms-sql-audit-queries/) | 30 production-safe, strictly read-only (`SELECT` / CTE only, `0` DDL/DML) freight TMS audit SQL scripts across 5 carrier dialects: SQL Server (T-SQL), PostgreSQL, MySQL 8.0+, SAP Sybase ASE, and IBM Db2 for i (AS400). |
| **[`fmcsa-2026-us-carrier-census`](https://github.com/stjmelliott/fmcsa-2026-us-carrier-census)** | [50-State Census Explorer](https://stjmelliott.github.io/fmcsa-2026-us-carrier-census/) | Verified 2026 U.S. 50-state + D.C. USDOT FMCSA Motor Carrier Census open dataset (`az4n-8mr2`: `2,221,528` active USDOT entities, `686,694` active interstate carriers, `146,196` hazmat entities, safety ratings) with CC-BY-4.0 CSV/JSON and zero-dependency Python CLI. |
| **[`freight-lane-margin-engine`](https://github.com/stjmelliott/freight-lane-margin-engine)** | [Lane Margin Sandbox](https://stjmelliott.github.io/freight-lane-margin-engine/) | Zero-dependency dual Node.js & Python `Decimal` Asset Carrier and Brokerage/3PL lane profitability engine with deadhead RPM drag, EIA Form EIA-888 Nov 30, 2026 diesel FSC (`$5.474/gal`), detention/layover/TONU/lumper accessorial sensitivity, QuickPay fees, Operating Ratio (OR), and break-even solvers. |
| **[`stjmelliott`](https://github.com/stjmelliott/stjmelliott)** | [GitHub Profile](https://github.com/stjmelliott) | Founder engineering profile, repository directory, and [10 public freight engineering Gists](https://gist.github.com/stjmelliott) (Python `Decimal` carrier OR & deadhead break-even model, ANSI X12 `204`/`214`/`210`/`997` error resolution, FMCSA 49 CFR 395.1(g) split-sleeper HOS & IFTA math, SQL audits, EIA FSC Python, FMCSA 50-state census, 12-factor AI governance, 16-gate TMS cutover checklist, and carrier KPI formulas). |

---

## Technical Engineering Gists (10 Public Gists)

Browse all 10 standalone scripts, checklists, and reference guides at **[gist.github.com/stjmelliott](https://gist.github.com/stjmelliott)**, including:

- **[`motor-carrier-operating-ratio-and-lane-profitability-model.py`](https://gist.github.com/stjmelliott/5dddb958e227c1de2622948aecdf04ab)** — Standalone zero-dep Python `Decimal` carrier lane margin, OR & deadhead break-even CLI model (`$5.474/gal` EIA Nov 30, 2026 benchmark).
- **[`fmcsa-split-sleeper-hos-and-ifta-tax-reference.md`](https://gist.github.com/stjmelliott/b7877b22cdb80a43f4404a19f8f73e73)** — FMCSA 49 CFR 395.1(g) `7/3` & `8/2` split-sleeper HOS and IFTA quarterly fuel tax reference.
- **[`edi-204-214-210-997-carrier-error-resolution-guide.md`](https://gist.github.com/stjmelliott/730c883ce31a93a0750c9f741d2867eb)** — ANSI X12 `204`/`214`/`210`/`997` syntax and rejection resolution guide.
- **[`freight-broker-carrier-detention-accessorial-kpi-formulas.md`](https://gist.github.com/stjmelliott/279e8d7da29a10514bd64b29675eb3cf)** — Carrier/broker Operating Ratio, CPM, detention leakage, and EIA FSC formulas.
- **[`truckmate-mcleod-legacy-tms-cutover-checklist.md`](https://gist.github.com/stjmelliott/c448b039f0d21b64308b787fcf0ecdd9)** — 16-gate legacy carrier TMS cutover & parallel-payroll protection checklist.
- Plus 5 foundational Gists covering 12-factor freight AI governance, 2026 FMCSA 50-state census CSV, Python EIA FSC peg-scale calculator, ANSI SQL TMS audit queries, and ANSI X12 `204`/`990`/`214`/`210` segment reference.

---

## Official Strong Tower Consulting Resources

- **Consulting Practice:** [Strong Tower Consulting, LLC — strongtoweronline.com](https://strongtoweronline.com/)
- **22 Free Interactive Freight Calculators & Validators:** [strongtoweronline.com/calculators](https://strongtoweronline.com/calculators) *(Freight Lane Margin & Accessorial Simulator, FMCSA 50-State Carrier Census Explorer, SQL Audit Sandbox, EDI `204`/`214`/`210` Validator & Error Translator, Split-Sleeper HOS Solver, IFTA Fuel Tax Estimator, Legacy TMS Cutover Checklist, 12-Factor AI Scorecard, EIA Diesel FSC Index, OR/CPM/Detention tools)*
- **Freight Lane Margin & Accessorial Simulator:** [strongtoweronline.com/calculators/freight-lane-margin-accessorial-simulator](https://strongtoweronline.com/calculators/freight-lane-margin-accessorial-simulator)
- **Open Freight Research & Federal Datasets:** [strongtoweronline.com/datasets](https://strongtoweronline.com/datasets)
- **Freight AI Consulting & Governance:** [strongtoweronline.com/ai-consulting](https://strongtoweronline.com/ai-consulting)
- **Client Reviews & Verified Feedback:** [strongtoweronline.com/reviews](https://strongtoweronline.com/reviews)
- **Press & 2026 Company Fact Sheet:** [strongtoweronline.com/press](https://strongtoweronline.com/press)
- **Entity Overview:** [strongtoweronline.com/strong-tower-consulting](https://strongtoweronline.com/strong-tower-consulting)
- **Freight TMS Software Platform:** [Exspeedite — exspeedite.com](https://exspeedite.com/)

---

*Entity Disambiguation: Strong Tower Consulting, LLC (Forest City, Iowa; Minnesota Business File `2948628-2`, formed July 29, 2008) and Exspeedite LLC are separate legal entities affiliated under common ownership (part of the same company, separate EINs), operating since 2008. Consulting engagements with Strong Tower Consulting, LLC are vendor-neutral and never require licensing or purchasing software.*
