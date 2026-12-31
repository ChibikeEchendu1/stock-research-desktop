# 19 | Research dashboard and chart notes

**Approved · Windows and macOS · Progress from** [**02**](../workspace/02-guided-research-and-progress.md) **· Sources from** [**03**](../workspace/03-sources-and-evidence.md) **· Price data from** [**03A**](../workspace/03a-financial-data-providers.md) **· Flags from** [**14**](../financial/14-financial-history-and-red-flags.md) **· Valuation range from** [**18**](../financial/18-valuation-comparison.md)

## Purpose

Give each company one page that shows where the research stands and what it says, with charts the team can explore and trace back to their inputs. Add a price chart where teammates record dated observations. The dashboard summarizes research; it does not give signals, ratings or recommendations.

**Confirmed:** Each company has a default dashboard with a summary, progress, the valuation range, flags and key charts, and each teammate can pin, hide and reorder charts for themselves. The price chart uses provider data and shows 50- and 200-day moving averages, the 52-week high and low, and volume, labeled as calculations the app adds rather than workbook features. Teammates pin dated notes to points or ranges on the chart and answer a short structured checklist. Stop-loss and exit-timing prompts are dropped; liquidity is shown as facts, such as daily dollar volume. The dashboard has a "Since your last visit" panel. Chart notes are shared with the team as soon as they are saved.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03.

| Topic | Captures | Adapted from step |
|---|---|---|
| Research dashboard | One-page summary of the company's research, with explorable charts | 3 |
| Price chart and notes | Price history with simple overlays, dated notes and a checklist | 99 |

## Dashboard

The default dashboard has five sections:

| Section | Shows |
|---|---|
| Summary | Name, ticker, price with date and stale label (13), market value, and the latest valuation snapshot's name and date (18) |
| Progress | Research progress from 02, with topics in progress and topics edited since complete |
| Valuation range | The range chart from 18 for the latest snapshot, and a note when the live view differs from it |
| Flags | Open red flags from 14, ownership and insider flags from 11, guidance flags from 15, and valuation warnings from 16, 17 and 18, each linking to its source |
| Key charts | Revenue and margins history (14), forecast by scenario (15), revenue mix (09), ownership (11) and the price chart |

**Since your last visit.** A panel at the top lists what changed for this company since the teammate last opened its dashboard: changed fields with who changed them (01A), new or reopened flags, new filing alerts and insider trades, new valuation snapshots and new comments that mention them. Each item links to where it happened. The teammate can mark the list as seen; it is empty on a first visit.

**Personal layout.** Any chart in the app can be pinned to the dashboard. Each teammate can pin, hide and reorder charts and sections; the layout is saved for them only and works on every company. "Reset to default" restores the default layout. Viewers can arrange their own layout too.

**Exploring charts.** Every chart can change its period and switch between amounts and growth or share where both make sense. Hovering shows the value, its date and its evidence label (03). Charts follow the same not-meaningful and missing-value rules as the feature they come from, and never draw missing values as zero.

## Tracing figures

Selecting any figure on the dashboard, or in any chart or table, opens an **inputs panel**:

- the figure's evidence label and source (03);
- for a calculated figure, its formula with the actual inputs filled in, each of which can be opened in turn, down to the sourced numbers;
- who last changed each input and when (01A);
- a link to the place where each input is entered.

> Example: selecting a discounted cash flow value per share of 18.50 (17) shows equity value ÷ shares; opening equity value shows enterprise value − debt + cash; opening enterprise value shows the present values of the cash flows and the terminal value, and so on to the forecast drivers in 15 and their evidence.

## Price chart

Daily prices and volume come from the team's provider where its terms allow (03A). Where terms allow caching but not saving, the chart refreshes rather than storing history, and when offline it shows the last cached data with its date. Prices are adjusted for splits when the provider supplies adjusted prices, and the chart says whether they are adjusted.

| Overlay | Definition |
|---|---|
| 50-day moving average | Average of the last 50 daily closing prices |
| 200-day moving average | Average of the last 200 daily closing prices |
| 52-week high and low | Highest and lowest daily close over the last 365 calendar days, with their dates |
| Volume | Daily shares traded, with the average daily dollar volume from 13 |

> Example: a 5-day average of closes of 10, 11, 12, 13 and 14 is 12. A 50-day average works the same way over 50 closes.

An average is shown only from the first day with enough history; it is never calculated from fewer closes. These overlays are labeled "Calculated by the app" and are descriptive only: the app does not draw buy or sell signals, trend lines or patterns.

Periods: 1 month, 6 months, 1 year (default), 5 years and all available.

## Chart notes

A teammate can pin a note to a date or a date range on the price chart:

| Field | Notes |
|---|---|
| Date or range | Where the note appears |
| Note | The observation, in the teammate's own words |
| Link | Optional link to a source, event, catalyst (05), milestone (12), filing alert (14) or insider trade (11) |
| Author and time | Recorded automatically |

Notes are shared with everyone who has access to the company as soon as they are saved, and appear as markers on the chart and in a list beside it. They follow the comment and history rules in 01A.

**Checklist.** A short structured checklist, each item answered Yes, No or Not checked, with a note:

- Is the price above or below its 50-day and 200-day moving averages?
- Is the price near its 52-week high or low?
- Has volume been unusually high recently, and why?
- How has the price reacted to recent news, results or filings?
- Any other observations about the chart?

The checklist describes the chart; it does not ask for or produce trading decisions.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Not enough price history for an average | The average starts from the first day with enough closes |
| Provider terms do not allow price history | The chart is unavailable, with the reason; notes and the checklist still work |
| Company is not publicly traded | No price chart; the rest of the dashboard works |
| Stock split and prices not adjusted | Warning that the chart and averages may be distorted around the split date |
| Note dated outside the chart period | Listed beside the chart, and the period can be widened to show it |
| A pinned chart's feature has no data | The chart shows "No data yet" with a link to where data is entered |
| Viewer | Can explore, trace and arrange their own layout; cannot add notes or answer the checklist, but can comment |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 3 · Investment dashboard | A summary sheet that gathers figures and charts from the other steps | A default dashboard with personal layouts, explorable charts and an inputs panel that traces every figure. |
| 99 · Technical analysis | A pasted price chart and questions on moving averages, highs and lows, volume and price reaction | A live price chart with labeled overlays the app calculates, dated chart notes and a short checklist. RSI, short interest, chart patterns, stop-loss and exit-timing prompts are not included. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| B1 | Each company's default dashboard shows the summary, progress, valuation range, flags and key charts |
| B2 | A teammate can pin any chart, and hide and reorder sections, without changing anyone else's layout |
| B3 | Reset to default restores the default layout |
| B4 | Selecting any figure opens its inputs panel with evidence, formula with values, last change and a link to where it is entered |
| B5 | Inputs in the panel can be opened in turn down to sourced numbers |
| B6 | Missing values are never drawn as zero |
| B7 | The 50- and 200-day averages use exactly 50 and 200 closes and are not shown before enough history exists |
| B8 | The 52-week high and low show their dates |
| B9 | Overlays are labeled "Calculated by the app", and no buy or sell signals are drawn |
| B10 | Notes can be pinned to a date or range and appear as markers and in a list |
| B11 | Checklist items take Yes, No or Not checked with a note |
| B12 | When price history is unavailable, the chart says why and notes still work |
| B13 | No stop-loss or exit-timing prompts appear anywhere in the app |
| B14 | "Since your last visit" lists changed fields, new flags, filing alerts, insider trades, snapshots and mentions since the teammate's last visit, each linked |
| B15 | Chart notes are visible to everyone with access to the company once saved |

## Open questions for related features

- 20 Research reports: which dashboard charts appear in reports.
- 03B AI chat: the AI may read chart notes under its existing rules.
