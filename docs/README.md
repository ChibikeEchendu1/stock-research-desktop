# Millsway Analyst: feature roadmap

[Project overview](../README.md) · [Plan summary](plan-summary.md) · [Product decisions](decisions.md) · [First approved specification](features/workspace/01-company-workspace.md)

**All 24 specifications approved.** See the [plan summary](plan-summary.md). Each feature is built only once it has both an approved specification and an approved design. This is the documentation order, not a release schedule. Approval concerns the specification, not the implementation.

## Research areas

| Area | Coverage |
|---|---|
| [Foundations](#foundations) | 00 |
| [Workspace and shared tools](#workspace-and-shared-tools) | 01-04, including 01A, 03A and 03B |
| [Understanding the business](#understanding-the-business) | 05-08 |
| [Measuring the business](#measuring-the-business) | 09-12 |
| [Financial analysis and valuation](#financial-analysis-and-valuation) | 13-18 |
| [Reviewing and sharing research](#reviewing-and-sharing-research) | 19-20 |

The original research workflow has 100 steps, not 100 engineering tasks. The **Steps** column maps them to 20 features. Three additions marked **New** cover team collaboration, financial data providers and AI research chat. Unlinked features are planned, not yet documented.

## Foundations

| ID | Feature | What the researcher can do | Steps |
|---|---|---|---|
| 00 | [App foundations](features/foundations/00-app-foundations.md) | App shell and navigation, supported systems, accounts and teams, sign-in, team service, sync, settings and team limits, errors and diagnostics, installation and updates, accessibility, formats and performance. **Approved.** | New |

## Workspace and shared tools

| ID | Feature | What the researcher can do | Steps |
|---|---|---|---|
| 01 | [Company workspace](features/workspace/01-company-workspace.md) | Find, open and add companies; maintain company identity, listings, currency, markets and peers. **Approved.** | 1, 4 |
| 01A | [Team collaboration](features/workspace/01a-team-collaboration.md) | Review attributed changes, resolve conflicts, discuss records and share offline drafts. **Approved.** | New |
| 02 | [Guided research and progress](features/workspace/02-guided-research-and-progress.md) | Navigate topics, track shared status, measure progress by area and resume where you left off. **Approved.** | 2, 8-10 |
| 03 | [Sources and evidence](features/workspace/03-sources-and-evidence.md) | Cite dated sources for each number and note, label estimates and assumptions, and find places to look. **Approved.** | 11, 41, 71 |
| 03A | [Financial data providers](features/workspace/03a-financial-data-providers.md) | Compare providers, import with previews, enforce license terms, and handle freshness, conflicts and outages. **Approved.** | New |
| 03B | [AI research chat](features/workspace/03b-ai-research-chat.md) | Ask cited questions about the open company, with labeled web results and no edits to research. **Approved.** | New |
| 04 | [Data protection and recovery](features/workspace/04-data-protection-and-recovery.md) | Encryption, sign-in, offline limits, access removal, deletion recovery, backups and export. **Approved.** | 7 |

## Understanding the business

| ID | Feature | What the researcher can do | Steps |
|---|---|---|---|
| 05 | [Company and leadership profile](features/business/05-company-and-leadership-profile.md) | Leaders and board, history timeline, shared product list, catalysts with outcomes, trends and target markets. **Approved.** | 12-17 |
| 06 | [Operations and supply chain](features/business/06-operations-and-supply-chain.md) | Production, sales channels, shared supplier list with dependency levels, commodities, R&D and IP notes. **Approved.** | 19-23 |
| 07 | [Risk and disclosure review](features/business/07-risk-and-disclosure-review.md) | Shared risk list with severity and likelihood; legal, regulatory and ethics risks; side-by-side SEC filing comparison. **Approved.** | 24-27 |
| 08 | [Competition and strategy](features/business/08-competition-and-strategy.md) | Linked competitor profiles, comparison grids, structured frameworks, acquisitions and strategy notes. **Approved.** | 18, 28-40 |

## Measuring the business

| ID | Feature | What the researcher can do | Steps |
|---|---|---|---|
| 09 | [Market size and exposure](features/measuring/09-market-size-and-exposure.md) | Dated market-size ranges, growth, share, yearly revenue mix, World Bank country context and currency exposure. **Approved.** | 42-48 |
| 10 | [Unit economics and customers](features/measuring/10-unit-economics-and-customers.md) | Price and volume checks, bill of materials and materials margin, inventory, incentives, lifetime value and customer concentration. **Approved.** | 49-54 |
| 11 | [Ownership and workforce](features/measuring/11-ownership-and-workforce.md) | Shareholders and 13F holdings, concentration flag, headcount, staff by country, turnover, hiring, Form 4 insider trades with cluster flag, and employee ratings. **Approved.** | 55-61 |
| 12 | [Operating trends and milestones](features/measuring/12-operating-trends-and-milestones.md) | Metric tracker, economy indicators with a revenue-weighted view, long-term trends, active users, social followers and milestones. **Approved.** | 62-70 |

## Financial analysis and valuation

| ID | Feature | What the researcher can do | Steps |
|---|---|---|---|
| 13 | [Stock details and peer comparison](features/financial/13-stock-details-and-peer-comparison.md) | Dated stock figures and enterprise value, peer growth and margins, seven valuation multiples with not-meaningful rules, and median-headline peer summaries. **Approved.** | 72, 74-78 |
| 14 | [Financial history and red flags](features/financial/14-financial-history-and-red-flags.md) | Ten-year and twelve-quarter history, guidance track record, valuation history, seasonality, automatic checks, 8-K alerts and a red-flag checklist. **Approved.** | 73, 79-86, 98, 100 |
| 15 | [Forecasts and linked statements](features/financial/15-forecasts-and-linked-statements.md) | Driver-based five-year model with quarters, linked statements and checks, scenarios, a versioned team reference and guidance comparison. **Approved.** | 87-92 |
| 16 | [Earnings and revenue valuations](features/financial/16-earnings-and-revenue-valuations.md) | Five multiple-based methods with referenced low, middle and high multiples, scenario pairs, discounting to today and a stretch warning. **Approved.** | 93-94 |
| 17 | [Discounted cash flow and sensitivity](features/financial/17-discounted-cash-flow-and-sensitivity.md) | Calculated discount rate, growth and exit-multiple terminal values with cross-checks, a sensitivity grid and a ranked input chart. **Approved.** | 95, 97 |
| 18 | [Valuation comparison](features/financial/18-valuation-comparison.md) | Range chart of seven methods against the dated price, n/m reasons, optional weighted blend, spread warning and frozen snapshots. **Approved.** | 96 |

## Reviewing and sharing research

| ID | Feature | What the researcher can do | Steps |
|---|---|---|---|
| 19 | [Research dashboard and chart notes](features/reviewing/19-research-dashboard-and-chart-notes.md) | Default dashboard with personal layouts, figure tracing, a since-last-visit panel, a price chart with labeled overlays, and dated chart notes. **Approved.** | 3, 99 |
| 20 | [Research reports](features/reviewing/20-research-reports.md) | Executive summary and chosen-section detailed report from a frozen snapshot, review and publish workflow, PDF and Word export, fixed statement and labeled AI drafting. **Approved.** | 5-6 |

## Review standard

Each feature document covers purpose, workflow, inputs, outputs, required data, rules or calculations, source-step adaptations, edge cases, testable acceptance criteria and open questions. Review one feature at a time. Link approved specifications here and update the [decision record](decisions.md).

Keep unknown values distinct from zero, actuals separate from forecasts, and periods, units, currencies and sources visible. Define calculations independently. Verify current regulatory and licensing requirements against primary sources before relying on them.

With all feature reviews complete, the shared rules, connections, workbook coverage and remaining decisions are reconciled in the [plan summary](plan-summary.md). Implementation has not begun.
