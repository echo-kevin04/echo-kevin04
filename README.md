# echo-kevin04

Software QA Engineer & Test Automation Builder | Focused on **reproducible test engines, API & UI automation, database verification, mobile static analysis, and grounded AI-assisted testing**.

> All featured QA repositories default to **English** and include **Chinese documentation / live `EN / 中文` UI toggles**.

---

## Core QA Engineering Stack

- **Test Design & Management**: Equivalence Partitioning, Boundary Value Analysis, State Transition, Requirements Traceability Matrix (RTM), ZenTao / MeterSphere-compatible Excel matrices
- **API & Contract Automation**: `Python`, `Pytest`, `Requests`, data-driven JSON fixtures, strict schema & status validation, `xfail` defect tracking
- **UI End-to-End Automation**: `Playwright` (Page Object Model, automatic failure screenshots, headless Chrome/Edge/Chromium fallback)
- **Database Verification**: `SQLite`, SQL dialect normalization (`MySQL` / `PostgreSQL` dumps), `EXPLAIN QUERY PLAN` analysis, orphan FK & dirty-data audits
- **Mobile Static Analysis**: Pure-Python Android Binary XML (`AXML`) parser, exported component & permission auditing, DEX hardcoded URL/IP/secret scanning
- **Performance & Security Baselines**: Multi-threaded HTTP load testing (`QPS`, `P50/P95/P99`, error rate), OWASP baseline checks (SQLi, IDOR, mass assignment, CORS, CSP, headers)

---

## Featured Repositories

| Repository | Type | What It Demonstrates | Tech Stack |
| :--- | :--- | :--- | :--- |
| [**AutoQAScan**](https://github.com/echo-kevin04/AutoQAScan) | QA Platform | Real headless Playwright 6-dimension Web crawler + pure-Python binary APK static security analyzer, SQLite regression diff, Excel/HTML/Pytest export, optional BYO AI root-cause analysis | Python · Playwright · SQLite · Pytest |
| [**SQLPilot**](https://github.com/echo-kevin04/SQLPilot) | DB & QA Tool | Local-first schema inspector (`.db`/`.sql`/`.csv`/`.xlsx`), ER visualizer, 5-category SQL snippet generator, destructive-SQL guardrails, `EXPLAIN QUERY PLAN`, automated QA data audit, optional NL2SQL self-correction | Python · SQLite · openpyxl · Pytest |
| [**QA-Engineering-Portfolio**](https://github.com/echo-kevin04/QA-Engineering-Portfolio) | Blind QA Campaign | End-to-end blind black-box testing of `OWASP Juice Shop v20.5.0` & `Restful-Booker`: test plan, RTM, 39 bilingual Excel cases, API/UI POM suites, 12-worker load test, OWASP audit, 13 verified bug reports | Pytest · Requests · Playwright POM |
| [**CoupleBase**](https://github.com/echo-kevin04/CoupleBase) | Full-Stack App | Open-source, privacy-first bilingual couple app (Android Kotlin + Jetpack Compose + interactive 3D web demo & Config Studio) | Kotlin · Compose · Three.js |

---

## Selected Verified Campaign Highlights (`QA-Engineering-Portfolio`)

- **API Automation**: `12 passed`, `11 xfailed` (real live target bugs), `0 failed` (`2.02s`)
- **UI E2E (Playwright + POM)**: `3 passed`, `0 failed` (`11.69s`)
- **Load Benchmark (`12` concurrent workers, `480` total requests)**: `0.0%` error rate (`Restful-Booker` up to `672.37 QPS`; identified `Juice Shop` product search bottleneck at `P95 = 654.23 ms`)
- **Blind-Discovered Defects**: `13` verified tickets (`3 S1`, `6 S2`, `4 S3`) with verbatim HTTP transcripts and UI screenshots
