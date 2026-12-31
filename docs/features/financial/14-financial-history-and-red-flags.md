# 14 | Financial history and red flags

**Approved · Windows and macOS · Annual figures and multiples from** [**13**](13-stock-details-and-peer-comparison.md) **· Leaders from** [**05**](../business/05-company-and-leadership-profile.md) **· Market size from** [**09**](../measuring/09-market-size-and-exposure.md) **· Bookings and other metrics from** [**12**](../measuring/12-operating-trends-and-milestones.md) **· SEC EDGAR access in** [**03A**](../workspace/03a-financial-data-providers.md)

## Purpose

Show how the company and its peers have performed over time, whether the company's guidance tends to be conservative, how its results move through the year, and whether anything in its accounting or leadership deserves a closer look. Red flags are prompts for review, not conclusions: the app points to a pattern and a teammate decides whether it matters.

**Confirmed:** History covers up to 10 fiscal years and 12 quarters for the company and its peers. Each guidance range is recorded with its date and compared with actual results as Beat, In range or Missed. Seasonality is calculated as each quarter's average share of annual revenue and earnings. Red flags combine automatic checks with thresholds, filing alerts for auditor changes, restatements and executive departures, and a team checklist. Owners can change the check thresholds for the team. A "Usually beats guidance" label appears when the beat rate is 75% or more.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced, an estimate, an assumption or calculated). The shared rules for units, periods and missing values in 09 apply here too.

| Topic | Captures | Adapted from step |
|---|---|---|
| Guidance record | Company guidance and how results compared | 73 |
| Revenue history | Revenue and growth for the company and peers | 79, 80 |
| Income statement history | Earnings, earnings growth and margins over time | 81-84 |
| Valuation history | Multiples at past fiscal year ends | 85 |
| Seasonality | How revenue and earnings spread across the quarters | 86 |
| Red flags | Accounting, audit and leadership warning signs | 98 |
| Other financial notes | Further financial comments on the company, peers and market | 100 |

## Financial history

The annual figures in 13 extend into a history of up to 10 fiscal years and 12 quarters for the company and each peer:

| Field | Notes |
|---|---|
| Revenue | |
| Cost of goods sold and gross profit | Optional for industries that do not report them |
| Operating income and net income | |
| Diluted earnings per share | GAAP or the local equivalent |
| Adjusted (non-GAAP) earnings per share | Optional, as the company reports it |
| Accounts receivable and inventory | Period end |
| Shares outstanding | Period end |

Figures come from the provider or SEC filings where allowed (03A), or are entered by hand with a source. When a company restates a period, both the original and restated figures are kept, and the restated one is used in calculations.

**Views**

- Tables and charts of each figure over time, for the company alone or beside the included peers.
- Revenue growth, earnings growth, gross margin and operating margin per year and per quarter, using the formulas and the not-meaningful rules in 13.
- Compound annual growth over any span of years, using the formula in 09.
- Quarterly growth compared with the same quarter a year earlier, so seasonal swings are not mistaken for growth.

## Valuation history

For each past fiscal year end, the app calculates price/earnings, PEG, price/sales and the other multiples in 13, using the closing price on the fiscal year end date and that year's figures. Price history comes from the provider where terms allow, or the teammate enters the year-end price with a source. The chart shows the company's multiple over time with the peer median for each year when available.

## Guidance record

For each period the company gives guidance on:

| Field | Notes |
|---|---|
| Metric | Revenue, earnings per share, operating margin or another metric |
| Period | The quarter or fiscal year the guidance is for |
| Low and high | A single figure is stored as low = high |
| Date given | Guidance can be updated during the period; each update is a separate entry |
| Actual | Taken from the history once reported, or entered |
| Source | Earnings release, call or filing under 03 |

**Result.** Beat when the actual is above the high end, In range when it is between low and high, and Missed when it is below the low end. For metrics where lower is better, such as costs, the team marks the metric so that the comparison is reversed.

**Track record.** For each metric, the app shows how many of the last 8 periods were Beat, In range and Missed, measured against the latest guidance given before the period ended. Example: 6 beats, 1 in range and 1 miss in 8 periods is a 75% beat rate. When the beat rate is 75% or more over at least 4 periods, the app adds the label "Usually beats guidance"; when misses are 50% or more, it adds "Often misses guidance". Labels describe the record and are not predictions.

## Seasonality

For each complete fiscal year with all four quarters reported, each quarter's share is its value ÷ the fiscal year total. The app averages these shares across the years available, for revenue and for earnings, and shows the range.

> Example: if the fourth quarter brought 35% of revenue one year and 37% the next, its average share is 36%.

Years with a net loss are left out of the earnings seasonality, because shares of a negative total are meaningless. Fiscal quarters follow the company's own calendar.

## Red flags

Red flags come from three places. Each flag has a status of Open, Reviewed with no concern, or Concern confirmed, with notes and sources. A flag never changes any figure and never blocks work. When the underlying figures change, the app checks again and reopens the flag if it still applies.

**Automatic checks**, run on the latest fiscal year when the figures exist. Owners can change each limit for the team; the current limit is shown beside every flag.

| Check | Flagged when (default) |
|---|---|
| Receivables growing faster than revenue | Receivables growth exceeds revenue growth by more than 10 percentage points |
| Inventory growing faster than cost of goods sold | Inventory growth exceeds cost of goods sold growth by more than 10 points |
| Revenue growing faster than bookings | Revenue growth exceeds bookings growth by more than 10 points, when bookings are tracked in 12 |
| Adjusted earnings moving away from reported earnings | The gap (adjusted − reported) ÷ the absolute value of reported earnings per share widens by more than 20 points from the prior year |
| Forecast above the market | Forecast revenue in 15 exceeds the reference market-size estimate in 09 for the same year |
| Less revenue detail | The company reports fewer revenue lines in the revenue mix in 09 than the year before |

> Example: receivables up 30% while revenue rises 10% is a 20-point gap, so it is flagged. Days sales outstanding (receivables ÷ revenue × 365) is shown beside it; $15 of receivables on $100 of revenue is 54.75 days.
>
> Example: adjusted EPS of $2.40 against reported EPS of $2.00 is a 20% gap. If reported EPS falls to $1.50 while adjusted stays at $2.40, the gap is 60%, which is 40 points wider, so it is flagged.

**Filing alerts (U.S. companies).** The app watches the company's Form 8-K filings on EDGAR (03A) and raises a flag for:

| Item | Meaning |
|---|---|
| 4.01 | Change of the company's auditor |
| 4.02 | Previously issued financial statements should no longer be relied on, usually ahead of a restatement |
| 5.02 | Departure or appointment of directors or certain officers, such as the chief executive or chief financial officer |

Each alert links to the filing. Departures are matched to the leader list in 05 when names match.

**Team checklist.** These need judgement, so the team answers them as Not checked, No concern, Concern or Not applicable:

- Who is the auditor, and has it changed recently? Why?
- Has the chief executive, chief financial officer or head of sales left recently? Is a new finance chief conservative with guidance?
- Has the company restated results?
- Has it changed how it depreciates assets?
- Has it changed how it recognizes revenue, for example moving to subscriptions?
- Has it taken a large one-time charge?
- Is organic growth slowing while acquisitions hide it? (Teammates can enter acquired revenue to show organic growth = total growth − growth from acquisitions.)
- Any other accounting concerns.

Checklist items answered by an automatic check or filing alert show that flag beside them.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Fewer than two years of figures | Growth and automatic checks are not run, and the app says why |
| Restated figures | Both versions kept; calculations use the restated one and mark it |
| Fiscal year change (for example from December to June) | The transition period is labeled and left out of growth and seasonality |
| Incomplete fiscal year in quarters | Left out of seasonality |
| Negative or zero base values | Growth follows the loss-aware labels in 13 |
| Guidance withdrawn | Recorded as Withdrawn and left out of the track record |
| Guidance given after the period ended | Not used for the track record |
| Non-U.S. company | No filing alerts; checks and checklist still apply |
| Peer history in another currency | Compared as growth rates and margins only, never as amounts |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 73 · Conservative or not | Whether guidance tends to be conservative | A dated guidance record compared with actuals, and a beat rate. |
| 79-80 · Historical revenue and growth | Five years of revenue and growth, with two years for competitors | Up to 10 years and 12 quarters for the company and every peer. |
| 81 · Historical income statement | Commentary on the income statement against peers | Charts and tables of each line over time, beside peers. |
| 82-84 · Historical EPS growth and margins | Five years of EPS growth and margins | Same span as revenue, with loss-aware growth. |
| 85 · Historical valuation | Commentary on past P/E, PEG and price/revenue | Calculated multiples at each fiscal year end, with the peer median. |
| 86 · Seasonality | Commentary on seasonality | Average quarterly shares of revenue and earnings. |
| 98 · Auditor and red flags | Seventeen questions on auditors, departures and accounting | Automatic checks with thresholds, 8-K filing alerts and a checklist with statuses. |
| 100 · Other financials | Further comments on the company, competitors and market | Notes, linked to any figure. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| F1 | History holds up to 10 fiscal years and 12 quarters for the company and each peer |
| F2 | Restated periods keep both versions, and calculations use the restated one |
| F3 | Quarterly growth is compared with the same quarter a year earlier |
| F4 | Valuation history calculates multiples at each fiscal year end and shows the peer median |
| F5 | Guidance results are Beat above the high end, In range between low and high, and Missed below the low end, reversed for lower-is-better metrics |
| F6 | The track record counts the last 8 periods, using the latest guidance before each period ended |
| F7 | Quarter shares of 35% and 37% average to 36%, and loss years are left out of earnings seasonality |
| F8 | Receivables growth of 30% against revenue growth of 10% raises a flag |
| F9 | An adjusted-to-reported gap that widens from 20% to 60% raises a flag |
| F10 | For a U.S. company, 8-K filings with Items 4.01, 4.02 or 5.02 raise flags linked to the filing |
| F11 | Every flag has a status of Open, Reviewed with no concern, or Concern confirmed, and never changes figures |
| F12 | A reviewed flag reopens when changed figures still trigger it |
| F13 | Checklist items take Not checked, No concern, Concern or Not applicable, with notes and sources |
| F14 | Growth and checks are not run with fewer than two years of figures, and the app says why |
| F15 | Owners can change each automatic-check limit, and flags show the limit in use |
| F16 | A beat rate of 75% or more over at least 4 periods shows "Usually beats guidance" |

## Open questions for related features

- 15 Forecasts: uses this history as its starting point, and its revenue forecast feeds the market-size check.
- 19 Dashboard: which flags and history charts appear on the company dashboard.
- 20 Research reports: whether open and confirmed flags are listed in reports.
