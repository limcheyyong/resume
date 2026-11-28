# Resume (English) – Draft 1

**Lim Chey Yong (林則勇)** — Senior Frontend Engineer

limcheyyong68777@gmail.com · +886 903 339 475 · Taiwan · Portfolio: [oldtree.tainan.gov.tw](https://oldtree.tainan.gov.tw/) · [krabbit.tw](https://krabbit.tw/)

## Professional Summary

Senior front-end engineer (Angular, NX, NgRx) with 5+ years in financial, government and industrial software, specialising in AI-driven delivery: built a Claude Code migration flow that moved features in 3 months and completed all unit and e2e tests in 2 more. Also builds the foundation around it: monorepos, shared CI, design systems, and cross-team alignment on RESTful APIs and a unified UI.

## Work Experience

### Senior Frontend Engineer — Moxa Inc.

Mar 2023 – Present · Promoted to Senior after year 1 · Angular, NX monorepo, NgRx Store / SignalStore

**AI-driven development workflow (Claude Code)**

- Designed a Claude Code migration flow that migrated features in 3 months, then produced the full unit and e2e test suite in 2 months.
- Encoded the team's daily workflow as 30+ Claude Code skills: legacy-to-One-UI page migration (DDD + SignalStore), legacy-vs-new behaviour, spec and visual diffing, unit tests verified against legacy validators and payloads, and Stryker mutation testing to prune low-value tests.
- Automated the Jira/Git process end to end (start ticket, commit/MR in team format, cherry-pick to release branches, Phrase keys, close-out, weekly release) and wrapped it in an Electron desktop app.
- Built Chrome DevTools extensions: an API Diff that compares XHR/fetch payloads between the legacy and new UI, and a Base64 payload decoder.

**One UI design system**

- Built a 130-page system on One UI single-handedly, and helped 3 other projects migrate onto it.
- Migrated all three router products (MX-ROS, Janus, Zeus) to One UI with unit and e2e coverage.
- Helped NOS 6.0 move to One UI: 12 features, 9 UI refactors, 93 bug fixes in one quarter; mentored a new engineer through code review on MXSecurity 3.0.
- Won back-end buy-in to replace multiple UI systems with one: presented the age and security risk of the legacy UI, set up a UI working group, and let development speed and completeness decide.

**Monorepo, CI and delivery pipeline**

- Replaced manual builds emailed to the back end with an end-to-end automated build and delivery flow.
- Introduced an NX monorepo and standardised workflow; later shared one CI across 3 design-system monorepos while also delivering front end for 2 other department projects.
- Consolidated three router repositories into the networking monorepo and upgraded Angular along the way; fixed a long-standing NX affected-build problem.
- In the Infra working group: unified branching on trunk-based development, centralised CI YAML across repos, and built an NX plugin to standardise monorepo management.
- Automated translation (Phrase) pull/push in CI on main, removing hours of manual screenshotting; owned monorepo maintenance and Black Duck SCA remediation.
- Built ~11,000 unit tests across the three router products, reaching 95% statement and 92% branch coverage, plus Playwright e2e suites.

**RESTful API adoption across teams**

- Drove RESTful API development between front end and back end despite back-end resistance; sustained communication got the standard adopted.
- Introduced API contract review and payload validation (adopted by the MX-ROS team); documented every MX-ROS service/status API and became the reviewer for all API-doc changes.
- Decoupled Janus and Zeus front ends from back-end internals, then led their migration to the v2 OpenAPI spec.

**Product delivery**

- Delivered front end for the MX-ROS router roadmap every quarter (102 tickets in 2026) plus customer variants for global industrial clients; shipped 17 of 21 projects in 2025.
- Fixed 93 QA bugs and supported 158 MXview issues in 2026 alongside roadmap work.
- Built a new Pixi.js network topology (with tree-layout generation) shared by two industrial networking products; upgraded MXSecurity from Angular 12 to 15.

### Web Development Engineer — Duoqi Digital Creative Co., Ltd.

Apr 2021 – Mar 2023 · Project-based software company

**CTBC Bank — Sales Platform Front-End Refactor** · Angular

- Cut build and load time of a ~500-transaction app with lazy loading and dynamic imports; removed ModuleConcatenationPlugin and redundant module coupling.

**TDCC — Offshore Structured Products Platform** · Angular 15, NX, Tailwind, Angular Material

- Replaced JSP with standalone components in an NX monorepo serving two systems; built the shared component library to the client's design guideline.

**TDCC — Futures Clearing System** · Angular 14, Spring Boot, MyBatis, i-net Clear Reports

- Led front end of the PowerBuilder-to-Angular migration; built the Angular Material shared components, back-end transactions and reports.

**TDCC — Offshore Fund Filing Platform** · Angular 10/11, Spring Boot, MyBatis, AG Grid

- Migrated JSP to Angular; designed OpenAPI authorization on existing Web APIs so vendors can integrate automatically.

### Full-Stack Software Engineer (Web) — Yuanma Digital Technology Co., Ltd.

Mar 2020 – Mar 2021 · Project-based software company

- **TDCC HR Attendance & Rewards** — migrated JSP and a paper process to Angular 9, Spring MVC, MyBatis, i-net Clear Reports.
- **TDCC Internal Training System** — JSP to Angular 9 on the same stack.
- **Tainan City Government Old Tree Platform** — public tree reporting and adoption site (Angular, Spring MVC, MyBatis).

## Education

**National Chi Nan University** — B.S., Information Management (2016 – 2020)

- Capstone (Honorable Mention): improving elderly care quality with wearable devices (Android / App Inventor).
- Public Relations Officer, Malaysian Students' Association.

## Skills

| Area | Technologies |
| --- | --- |
| Front end | Angular, TypeScript, RxJS, NgRx (Store, SignalStore), NX, Angular Material, Tailwind, AG Grid, Pixi.js, Electron, React, Flutter |
| Back end | Spring Boot, Spring MVC, MyBatis, MySQL, DB2 |
| Tools | Git, GitLab CI, Docker, Playwright, Vitest, Stryker, OpenAPI, Phrase, Black Duck, i-net Clear Reports, PowerBuilder (legacy migration) |
| Project management | Jira, Confluence, Azure DevOps, Microsoft Teams |
| Engineering practices | Monorepo, CI, design systems, unit and e2e testing, RESTful API design, AI-assisted development (Claude Code) |
