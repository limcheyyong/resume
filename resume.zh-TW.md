# 林則勇 Lim Chey Yong

**資深前端工程師**

limcheyyong68777@gmail.com · +886 903 339 475 · 台灣 · 台灣永久居留

## 個人簡介

資深前端工程師，5 年以上金融、政府與工業領域的企業級應用開發經驗，專長 Angular、Nx 與可擴展的前端架構。擅長以 AI 輔助舊系統現代化：建立以 Claude Code 驅動的遷移流程，3 個月完成舊系統功能遷移，再用 2 個月產出完整的 unit 與 e2e 測試。具備 monorepo 架構、design system、CI/CD 自動化，以及推動跨團隊技術標準的經驗。

## 技術能力

| 領域 | 技術 |
| --- | --- |
| 前端 | Angular、TypeScript、RxJS、NgRx（Store、SignalStore）、Angular Material、Tailwind |
| 架構 | Nx monorepo、DDD、Design System、RESTful API、OpenAPI |
| AI 工程 | Claude Code、AI 輔助開發、Agentic workflow |
| 測試 | Vitest、Playwright、Mutation testing |
| DevOps | GitLab CI/CD、Git、Azure DevOps、Black Duck SCA、Phrase |
| 後端 | Spring Boot、Spring MVC、MyBatis、MySQL、DB2 |
| 視覺化 | Pixi.js、WebGL |

## 工作經歷

### 資深前端工程師 — Moxa Inc.（四零四科技）

2023/03 – 至今 · 到職一年晉升資深 · Angular、Nx monorepo、NgRx Store / SignalStore

**AI 工程與自動化**

- 設計以 Claude Code 驅動的遷移流程，3 個月完成舊 UI 的功能遷移，再用 2 個月產出完整的 unit 與 e2e 測試。
- 打造 30 多個可重複使用的 Claude Code skill，將團隊開發流程標準化與自動化，涵蓋舊頁面遷移到 design system（DDD + SignalStore）、新舊 UI 行為回歸分析、規格與畫面比對，以及測試產生。
- 端到端自動化 Jira／Git 流程：開工、依團隊格式 commit 與開 MR、cherry-pick 到 release branch、翻譯 key、結案與每週 release。
- 開發 Chrome DevTools 擴充功能：比對新舊 UI XHR／fetch payload 的 API diff 工具，以及 Base64 payload 解碼器。
- 籌備中：從 PM 的文字規格自動產生 UI wireframe，一路到開發與產品上線的一條龍全 AI 自動化流程。

**前端架構與 Design System**

- 獨力在公司的 Angular design system 上完成 130 頁的應用系統，並協助另外 3 個專案導入。
- 將 3 個產品從舊版 Angular UI 遷移到 design system 並補齊測試；另一個產品一季內完成 12 個功能、9 項 UI 重構、修正 93 個 bug。
- 將 3 個 repository 整併進同一個 Nx monorepo 並同步升級 Angular（包含一個應用從 12 升到 15），解決長期存在的 Nx affected build 問題。

**CI/CD 與開發效率**

- 把「手動 build 後寄信給後端」改為端到端自動化的 build 與交付流程；導入 Nx 與標準化工作流程，之後讓 3 個 design system monorepo 共用一套 CI。
- 在 Infra working group 中統一採用 trunk-based branching、集中管理各 repo 的 GitLab CI YAML，並開發 Nx plugin 統一 monorepo 管理方式。
- 在 CI 中自動化 Phrase 翻譯的 pull／push，省下大量手動截圖時間；負責 monorepo 維護與 Black Duck SCA 弱點修補。

**品質工程**

- 為 3 個產品建立測試：約 11,000 個 Vitest unit test，statement coverage 95%、branch coverage 92%，並建立 Playwright e2e 測試。
- 以舊版 validator 與 payload 為準驗證 unit test，並用 Stryker mutation testing 刪除低價值測試。

**技術領導與跨團隊協作**

- 在後端初期有阻力的情況下推動跨團隊採用 RESTful API 規範；導入 API contract review 與 payload 驗證，補齊所有 service／status API 文件，並負責審查所有 API 文件變更。
- 降低前端與後端內部實作的耦合，並主導遷移到 v2 OpenAPI 規範。
- 說服後端團隊以單一 UI 系統取代多套 UI：說明舊 UI 的老舊與資安風險、成立 UI working group，以開發速度與完整度作為決策依據。
- 透過 code review 指導新進工程師 Angular 寫法與 design system 架構。

**產品交付**

- 每季如期交付 router 平台 roadmap 的前端功能（2026 年 102 張 ticket），以及全球工業客戶的客製版本；2025 年參與 21 個專案、交付 17 個。
- 2026 年在 roadmap 開發之外修正 93 個 QA bug、支援另一產品 158 個 issue，並負責另外 2 個部門專案的前端開發。
- 以 Pixi.js（WebGL）完成網路拓樸（topology）工具，自動產生樹狀佈局，讓公司產品能快速呈現網路設備之間的連結關係，已有 2 個產品採用。

### 網頁開發工程師 — Duotify Inc.（多奇數位創意）

2021/04 – 2023/03 · 專案型軟體公司 · 金融業客戶

- 將銀行、證券、結算與基金申報系統從 JSP 與 PowerBuilder 現代化為 Angular（10–15），採用 Nx monorepo、standalone component，並依客戶設計規範建立共用元件庫；主導結算系統 PowerBuilder 轉 Angular 的前端開發。
- 以 Spring Boot、MyBatis 與 i-net Clear Reports 開發後端交易與報表。
- 為既有 Web API 設計 OpenAPI 授權機制，讓廠商能自動化串接。
- 以 lazy loading 與 dynamic import 縮短約 500 支交易的銀行銷售系統 build 與載入時間，並移除多餘的模組耦合。

### 全端軟體工程師（Web）— 原碼數位科技（Source Code Digital Technology Co., Ltd.）

2020/03 – 2021/03 · 專案型軟體公司 · 金融與政府客戶

- 將 JSP 與紙本作業的內部系統（人事差勤、教育訓練）遷移到 Angular 9、Spring MVC、MyBatis、i-net Clear Reports。
- 為市政府開發公開的通報與認養網站（Angular、Spring MVC、MyBatis）。

## 學歷

**國立暨南國際大學** — 資訊管理學系 學士（2016 – 2020）

- 畢業專題（佳作）：以穿戴式裝置提升長照品質（Android／App Inventor）。
- 馬來西亞同學會 公關。

## 證照

- Microsoft AZ-400：Designing and Implementing Microsoft DevOps Solutions
