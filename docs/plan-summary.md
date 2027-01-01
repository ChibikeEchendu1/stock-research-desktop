# MillsWay Analyst: plan summary

[Project overview](../README.md) · [Feature roadmap](README.md) · [Product decisions](decisions.md)

**Status:** All 24 specifications are approved, including [00 App foundations](features/foundations/00-app-foundations.md). No implementation has started. Each feature is built only once it has both an approved specification and an approved design.

## What the app is

A desktop app for Windows and macOS, to be built with C++ and React, where a team researches public companies together. It guides the team through a structured research process inspired by a 100-step research workbook, keeps every number tied to its evidence, imports public data where free terms allow, and turns the research into forecasts, scenario valuations, a dashboard and reports.

The app is for research and analysis. It does not connect to brokers, place trades, or give price targets, ratings or recommendations.

## Principles that apply everywhere

| Principle | Where it is defined |
|---|---|
| One shared, searchable team library of company profiles; access is granted per company with Owner, Editor and Viewer roles | [01](features/workspace/01-company-workspace.md), [01A](features/workspace/01a-team-collaboration.md) |
| Every change is attributed, with history, comments and private offline drafts | [01A](features/workspace/01a-team-collaboration.md) |
| Research is organized in topics with statuses and progress that never block work | [02](features/workspace/02-guided-research-and-progress.md) |
| Every number is labeled Sourced, Estimate, Assumption or Calculated; missing evidence warns but never blocks | [03](features/workspace/03-sources-and-evidence.md) |
| Free public sources first (SEC EDGAR, OpenFIGI, World Bank, U.S. Treasury); provider data is saved only where its terms allow | [03A](features/workspace/03a-financial-data-providers.md), [09](features/measuring/09-market-size-and-exposure.md), [17](features/financial/17-discounted-cash-flow-and-sensitivity.md) |
| AI answers cite saved research and labeled web results, follow provider terms and never recommend trades | [03B](features/workspace/03b-ai-research-chat.md) |
| Encrypted data, backups, recovery windows, retention limits and export rules | [04](features/workspace/04-data-protection-and-recovery.md) |
| Ratios that would mislead are shown as n/m with a reason, never as zero, and are left out of averages and medians | [13](features/financial/13-stock-details-and-peer-comparison.md) |
| Flags and warnings prompt review; they never change figures or block work | [14](features/financial/14-financial-history-and-red-flags.md) and others |
| Results are scenario estimates, and gaps to the price are called "difference from current price" | [16](features/financial/16-earnings-and-revenue-valuations.md), [17](features/financial/17-discounted-cash-flow-and-sensitivity.md), [18](features/financial/18-valuation-comparison.md) |
| Limits that trigger flags and warnings can be changed by Owners for the team | Each feature's rules |

## Features

### Workspace and shared tools

| Doc | Feature | In one line |
|---|---|---|
| [01](features/workspace/01-company-workspace.md) | Company workspace | Find or create a company by name or ticker; one shared profile across its listings |
| [01A](features/workspace/01a-team-collaboration.md) | Team collaboration | Per-company roles, attribution, restore with reason, private drafts and comments |
| [02](features/workspace/02-guided-research-and-progress.md) | Guided research and progress | Topic statuses, progress that excludes Not applicable, and an "edited since complete" flag |
| [03](features/workspace/03-sources-and-evidence.md) | Sources and evidence | Evidence labels, links and uploads, and a directory of official sources |
| [03A](features/workspace/03a-financial-data-providers.md) | Financial data providers | SEC EDGAR and OpenFIGI first, a shortlist for global data, and a shared team service holding keys |
| [03B](features/workspace/03b-ai-research-chat.md) | AI research chat | Cited answers from team research and labeled web search, private by default |
| [04](features/workspace/04-data-protection-and-recovery.md) | Data protection and recovery | Backups, 30-day recovery, offline limits, two-step verification and export |

### Understanding the business

| Doc | Feature | In one line |
|---|---|---|
| [05](features/business/05-company-and-leadership-profile.md) | Company and leadership profile | Leaders, history, one shared product list and dated catalysts |
| [06](features/business/06-operations-and-supply-chain.md) | Operations and supply chain | Production, sales channels, suppliers with dependency levels, research and IP |
| [07](features/business/07-risk-and-disclosure-review.md) | Risk and disclosure review | One risk list with severity and likelihood, and side-by-side filing comparison |
| [08](features/business/08-competition-and-strategy.md) | Competition and strategy | Linked competitor profiles, comparison grids and structured strategy frameworks |

### Measuring the business

| Doc | Feature | In one line |
|---|---|---|
| [09](features/measuring/09-market-size-and-exposure.md) | Market size and exposure | Dated market-size estimates, revenue mix by country, industry, product and currency, and World Bank data |
| [10](features/measuring/10-unit-economics-and-customers.md) | Unit economics and customers | Price and volume checks, bill of materials, customer lifetime value and concentration |
| [11](features/measuring/11-ownership-and-workforce.md) | Ownership and workforce | Shareholders and 13F holdings, Form 4 insider trades, headcount, turnover and employee ratings |
| [12](features/measuring/12-operating-trends-and-milestones.md) | Operating trends and milestones | A metric tracker, economic indicators, long-term trends, followers and milestones |

### Financial analysis and valuation

| Doc | Feature | In one line |
|---|---|---|
| [13](features/financial/13-stock-details-and-peer-comparison.md) | Stock details and peer comparison | Dated stock figures, seven multiples and median-led peer summaries |
| [14](features/financial/14-financial-history-and-red-flags.md) | Financial history and red flags | Ten years and twelve quarters of history, guidance record, seasonality and red flags |
| [15](features/financial/15-forecasts-and-linked-statements.md) | Forecasts and linked statements | Driver-based linked statements with scenarios and a versioned team reference model |
| [16](features/financial/16-earnings-and-revenue-valuations.md) | Earnings and revenue valuations | Five multiple-based methods with referenced low, middle and high multiples |
| [17](features/financial/17-discounted-cash-flow-and-sensitivity.md) | Discounted cash flow and sensitivity | Calculated discount rate, two terminal methods, cross-checks and sensitivity |
| [18](features/financial/18-valuation-comparison.md) | Valuation comparison | All methods as a range against the price, optional weighted blend and frozen snapshots |

### Reviewing and sharing research

| Doc | Feature | In one line |
|---|---|---|
| [19](features/reviewing/19-research-dashboard-and-chart-notes.md) | Research dashboard and chart notes | Company dashboard, figure tracing, price chart overlays and chart notes |
| [20](features/reviewing/20-research-reports.md) | Research reports | Executive summary and detailed reports with review, publishing and PDF or Word export |

## How the features connect

1. **Collect.** Teams find a company (01), work through research topics (02, 05 to 12) and attach evidence (03), with public data imported where terms allow (03A).
2. **Measure.** Stock figures and peers (13) and history (14) establish the starting point and flag concerns.
3. **Forecast.** A linked model (15) turns history and research drivers into scenarios.
4. **Value.** Multiples (16) and discounted cash flow (17) value each scenario, and the comparison (18) brings them together in a saved snapshot.
5. **Share.** The dashboard (19) summarizes the work, and reports (20) publish it from a snapshot.

## Workbook coverage

All 100 workbook steps are covered by a feature document; the roadmap lists the steps behind each. Three features are new and were requested by the user: team collaboration (01A), data providers (03A) and the AI chat (03B).

Deliberate departures from the workbook:

- Single "price target" figures and plain averages are replaced by ranges, medians and optional stated weights.
- Fixed multiples (such as PEG 1, 1.5 and 2, or 5×, 7.5× and 10× revenue) become team choices with references.
- Formula problems are corrected: terminal-value discounting, cash in equity value, depreciation in cash flow, and growth from negative bases.
- Trading-oriented prompts (stop loss, exit timing) and unsupported indicators (RSI, short interest, chart patterns) are left out; simple chart overlays are labeled as app calculations.
- Branding, course text and videos are not used; the external Word report was not inspected, and the detailed report is original.

## Decisions still open before building

These are listed in [Product decisions](decisions.md#open-decisions):

| Decision | What is needed |
|---|---|
| Global data provider | Choose Twelve Data or EODHD after confirming seats, storage, attribution, exchange fees and distribution rights in writing |
| AI and web search services | Choose services meeting the 03B requirements |
| Technical approach | Selected in the approved [design 00](designs/foundations/00-app-foundations.md): a shared C++ core with React and TypeScript in WebView2 on Windows and WKWebView on macOS, SQLCipher locally, and an ASP.NET Core 10 and PostgreSQL 18 team service. Still open: the hosting provider and data region, which must be approved before any real deployment |
| First release | Choose the smallest useful set of features and the later phases |

## Next step

The documentation plan is finished. Building starts only when the team chooses to, beginning with the open decisions above.
