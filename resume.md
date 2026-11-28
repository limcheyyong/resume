# Lim Chey Yong (林則勇)

**Senior Frontend Engineer**

limcheyyong68777@gmail.com · +886 903 339 475 · Taiwan · Taiwan Permanent Resident

## Professional Summary

Senior Frontend Engineer with 5+ years of experience building enterprise applications across financial, government, and industrial domains. Specialising in Angular, Nx, and scalable frontend architecture.

Experienced in AI-assisted software migration, having developed a Claude Code-powered workflow to accelerate legacy system modernisation, automate development processes, and improve testing coverage. Strong background in monorepo architecture, design systems, CI/CD automation, and cross-team technical collaboration.

## Technical Skills

| Area | Technologies |
| --- | --- |
| Frontend | Angular, TypeScript, RxJS, NgRx (Store, SignalStore), Angular Material, Tailwind |
| Architecture | Nx monorepo, DDD, design systems, RESTful API, OpenAPI |
| AI Engineering | Claude Code, AI-assisted development, agentic workflows |
| Testing | Vitest, Playwright, mutation testing |
| DevOps | GitLab CI/CD, Git, Azure DevOps, Black Duck SCA, Phrase |
| Backend | Spring Boot, Spring MVC, MyBatis, MySQL, DB2 |
| Visualisation | Pixi.js, WebGL |

## Work Experience

### Senior Frontend Engineer — Moxa Inc.

Mar 2023 – Present · Promoted to Senior after year 1 · Angular, Nx monorepo, NgRx Store / SignalStore

**AI Engineering & Automation**

- Designed a Claude Code-powered migration workflow that migrated features from the legacy UI in 3 months, then generated the full unit and e2e test suite in 2 more.
- Engineered 30+ reusable Claude Code skills that standardise and automate the team's workflow, including legacy-to-design-system migration (DDD + SignalStore), behavioural regression analysis between the legacy and new UI, spec and visual diffing, and test generation.
- Automated the Jira/Git process end to end: starting tickets, commit/MR in team format, cherry-picks to release branches, translation keys, close-out and weekly release.
- Built Chrome DevTools extensions: an API diff that compares XHR/fetch payloads between the legacy and new UI, and a Base64 payload decoder.
- In progress: an end-to-end AI pipeline that takes a PM's written spec, generates the UI wireframe, and carries it through implementation to production release.

**Frontend Architecture & Design System**

- Independently built a 130-page application on the company's Angular design system, and helped 3 other projects adopt it.
- Migrated 3 products from a legacy Angular UI to the design system with full test coverage; on another product delivered 12 features, 9 UI refactors and 93 bug fixes in one quarter.
- Consolidated 3 repositories into one Nx monorepo, upgrading Angular along the way (including an app from 12 to 15), and fixed a long-standing Nx affected-build problem.

**CI/CD & Developer Productivity**

- Replaced manual builds emailed to the back end with an end-to-end automated build and delivery pipeline; introduced Nx and a standardised workflow, later sharing one CI across 3 design-system monorepos.
- In the Infra working group, unified branching on trunk-based development, centralised GitLab CI YAML across repos, and built an Nx plugin to standardise monorepo management.
- Automated Phrase translation pull/push in CI, removing hours of manual screenshotting; owned monorepo maintenance and Black Duck SCA remediation.

**Quality Engineering**

- Built the test suites for 3 products: ~11,000 Vitest unit tests reaching 95% statement and 92% branch coverage, plus Playwright e2e suites.
- Verified unit tests against the legacy validators and payloads, and used Stryker mutation testing to remove low-value tests.

**Technical Leadership & Cross-team Collaboration**

- Drove cross-team adoption of RESTful API standards despite initial back-end resistance; introduced API contract review and payload validation, documented every service/status API, and became the reviewer for all API-doc changes.
- Decoupled front ends from back-end internals and led their migration to a v2 OpenAPI spec.
- Won back-end buy-in to consolidate multiple UI systems into one: presented the legacy UI's age and security risk, set up a UI working group, and let development speed and completeness decide.
- Mentored a new engineer through code review on Angular patterns and design-system architecture.

**Product Delivery**

- Delivered the router platform's frontend roadmap every quarter (102 tickets in 2026) plus customer variants for global industrial clients; contributed to 21 projects in 2025 and delivered 17.
- Resolved 93 QA defects and supported 158 issues on another product in 2026 alongside roadmap work, and delivered the front end for 2 other department projects.
- Built a network topology tool with Pixi.js (WebGL) and automatic tree layout, letting company products quickly visualise how network devices are connected; adopted by 2 products.

### Web Development Engineer — Duotify Inc.

Apr 2021 – Mar 2023 · Project-based software company · Financial clients

- Modernised banking, securities, clearing and fund-filing systems from JSP and PowerBuilder to Angular (10–15), using Nx monorepos, standalone components and shared component libraries built to client design guidelines; led the front end of the PowerBuilder-to-Angular clearing-system migration.
- Built back-end transactions and reports with Spring Boot, MyBatis and i-net Clear Reports.
- Designed OpenAPI authorization for existing Web APIs so vendors could integrate automatically.
- Cut build and load time of a ~500-transaction bank sales app with lazy loading and dynamic imports, removing redundant module coupling.

### Full-Stack Software Engineer (Web) — Source Code Digital Technology Co., Ltd.

Mar 2020 – Mar 2021 · Project-based software company · Financial and government clients

- Migrated JSP and paper-based internal systems (HR attendance, training) to Angular 9, Spring MVC, MyBatis and i-net Clear Reports.
- Built a public reporting and adoption website for a city government (Angular, Spring MVC, MyBatis).

## Education

**National Chi Nan University** — B.S., Information Management (2016 – 2020)

- Capstone (Honorable Mention): improving elderly care quality with wearable devices (Android / App Inventor).
- Public Relations Officer, Malaysian Students' Association.

## Certifications

- Microsoft AZ-400: Designing and Implementing Microsoft DevOps Solutions
