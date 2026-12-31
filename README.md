# Stock Research Desktop

A planned Windows and macOS app for teams researching public companies. The goal is to keep business research, financial models and the evidence behind them in one shared workspace.

**Status: product planning.** This repository contains specifications, not a runnable application. C++ and React are confirmed; the desktop framework, storage and service providers are still open.

## How the workspace will work

Search by company name or ticker and see existing team research separately from financial data provider results. Open a shared company profile or start an unverified one if no match is available. When a company trades on multiple exchanges, keep the business research together and the listing details separate.

Teammates will save revisions and review conflicting edits before overwriting one another's work. A read-only AI panel will answer questions about the selected company with citations, without changing the research.

## Documentation

| Start here | What you will find |
|---|---|
| [Feature roadmap](docs/README.md) | All 24 specifications, grouped into foundations and five research areas, with review progress |
| [App foundations](docs/features/foundations/00-app-foundations.md) | Shell and navigation, accounts and teams, team service, sync, settings, updates, accessibility and performance |
| [Company workspace](docs/features/workspace/01-company-workspace.md) | The first approved workflow, including search examples, failure cases and acceptance criteria |
| [Team collaboration](docs/features/workspace/01a-team-collaboration.md) | Per-company permissions, who changed each field, conflict resolution, private drafts and discussions |
| [Guided research and progress](docs/features/workspace/02-guided-research-and-progress.md) | Topic statuses, how progress is calculated and how teammates resume and review research |
| [Sources and evidence](docs/features/workspace/03-sources-and-evidence.md) | Citations for every number, estimate and assumption labels, uploads and a starter directory of official sources |
| [Financial data providers](docs/features/workspace/03a-financial-data-providers.md) | Sourced provider comparison, license-aware imports, freshness and failure handling |
| [AI research chat](docs/features/workspace/03b-ai-research-chat.md) | Cited answers from team research and labeled web results, privacy rules and service requirements |
| [Data protection and recovery](docs/features/workspace/04-data-protection-and-recovery.md) | Encryption, offline limits, backups, deletion recovery and export |
| [Company and leadership profile](docs/features/business/05-company-and-leadership-profile.md) | Leaders, history, the shared product list, catalysts, trends and target markets |
| [Operations and supply chain](docs/features/business/06-operations-and-supply-chain.md) | Production, sales channels, supplier and commodity dependencies, R&D and IP |
| [Risk and disclosure review](docs/features/business/07-risk-and-disclosure-review.md) | Shared risk list, legal and regulatory risks, and side-by-side filing comparison |
| [Competition and strategy](docs/features/business/08-competition-and-strategy.md) | Linked competitors, comparison grids, Five Forces, life cycle, growth-share matrix, SWOT and acquisitions |
| [Market size and exposure](docs/features/measuring/09-market-size-and-exposure.md) | Market size, growth and share; revenue by country, industry, product and currency |
| [Unit economics and customers](docs/features/measuring/10-unit-economics-and-customers.md) | Price and volume, materials cost and margin, lifetime value and customer concentration |
| [Ownership and workforce](docs/features/measuring/11-ownership-and-workforce.md) | Shareholders, insider trades, headcount, turnover, hiring and employee ratings |
| [Operating trends and milestones](docs/features/measuring/12-operating-trends-and-milestones.md) | Operating metrics, economic indicators, long-term trends, social followers and milestones |
| [Stock details and peer comparison](docs/features/financial/13-stock-details-and-peer-comparison.md) | Dated stock figures, peer growth and margins, valuation multiples and median-based peer summaries |
| [Financial history and red flags](docs/features/financial/14-financial-history-and-red-flags.md) | Multi-year history, guidance track record, seasonality and accounting red flags |
| [Forecasts and linked statements](docs/features/financial/15-forecasts-and-linked-statements.md) | Driver-based linked forecasts, scenarios, reference versions and guidance comparison |
| [Earnings and revenue valuations](docs/features/financial/16-earnings-and-revenue-valuations.md) | Multiple-based scenario estimates with referenced multiples, discounted to today |
| [Discounted cash flow and sensitivity](docs/features/financial/17-discounted-cash-flow-and-sensitivity.md) | Discount rate, terminal value, cross-checks and sensitivity analysis |
| [Valuation comparison](docs/features/financial/18-valuation-comparison.md) | All methods against the current price, overall range, optional blend and snapshots |
| [Research dashboard and chart notes](docs/features/reviewing/19-research-dashboard-and-chart-notes.md) | Company dashboard, figure tracing, price chart overlays and chart notes |
| [Research reports](docs/features/reviewing/20-research-reports.md) | Executive summary, detailed report, review workflow and PDF and Word export |
| [Plan summary](docs/plan-summary.md) | The whole plan on one page: principles, features, how they connect, workbook coverage and open decisions |
| [Product decisions](docs/decisions.md) | Agreed requirements and questions still open before implementation |

The app is for research and analysis, not brokerage execution or investment recommendations.
