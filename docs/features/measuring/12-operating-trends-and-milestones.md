# 12 | Operating trends and milestones

**Approved · Windows and macOS · Countries and revenue mix from** [**09**](09-market-size-and-exposure.md) **· Products from** [**05**](../business/05-company-and-leadership-profile.md) **· Competitors from** [**08**](../business/08-competition-and-strategy.md) **· Evidence rules in** [**03**](../workspace/03-sources-and-evidence.md)

## Purpose

Track the numbers that show how the business and its surroundings are moving, beyond the financial statements: the economies it operates in, long-term trends in its markets, how many people use its products, how its audience grows on social media, and the milestones it reaches. One flexible metric tracker holds the company's operating figures so teams are not limited to the metrics the workbook happened to list.

**Confirmed:** One metric tracker with presets (daily and monthly active users, followers, customers, units sold) plus metrics the team defines. The app shows World Bank GDP growth, inflation and unemployment for the company's countries, alongside team notes on cyclical and long-term trends. Teammates record social media follower counts by hand per platform with a date and source; the app does not scrape any site. Milestones have a target and an achieved date and link to a metric when possible. The economy view also shows GDP growth and inflation weighted by the country revenue mix. Editors and Owners can share metric templates with the whole team.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced, an estimate, an assumption or calculated). The shared rules for units, periods and missing values in 09 apply here too.

| Topic | Captures | Adapted from step |
|---|---|---|
| Economic cycles | Economic conditions in the company's countries, and how the business responds to them | 62 |
| Long-term trends | Structural growth or decline in the company's markets | 63 |
| Active users | Daily and monthly active users and engagement | 64 |
| Social media audience | Followers per platform over time | 65-68 |
| Milestones | Targets and achievements such as customers or units reached | 69 |
| Other figures | Any other numbers about the company, competitors or market | 70 |

## Metric tracker

A metric is a named series of dated values for the company.

| Field | Notes |
|---|---|
| Name | From a preset or defined by the team |
| Definition | What is counted, in the company's words when available |
| Unit | Count, currency, percent or a custom unit |
| Period | Point in time (for example followers on a date) or a period (for example users in a quarter) |
| Scope | Optional: whole company, a product from 05, or a country from 09 |
| Values | Date or period, value, and evidence label and source under 03 |

**Presets.** Daily active users, monthly active users, paying customers, total customers, units sold, subscribers, and followers per platform. A preset fills in name, unit and a suggested definition, which the team can edit.

**Team metrics.** Editors and Owners can define any other metric, such as stores open, deliveries or gross merchandise value. Editors and Owners can save a metric as a template shared with the whole team and reuse it on other companies. Changing a template does not change metrics already created from it.

**Calculated views for every metric**

- Change from the previous value, in units and percent.
- Compound annual growth between two chosen dates, using the formula in 09.
- A chart over time, with milestones marked on it.

> Example: 100 million users rising to 161.05 million over five years is a compound annual growth rate of 10.00%.

Growth is not calculated across a change of definition, unit or scope (see Rules).

## Economic cycles

For each country in the company's country mix from 09, the app shows these World Bank indicators by year:

| Indicator | Code |
|---|---|
| GDP growth (annual %) | NY.GDP.MKTP.KD.ZG |
| Inflation, consumer prices (annual %) | FP.CPI.TOTL.ZG |
| Unemployment, total (% of labor force, modeled ILO estimate) | SL.UEM.TOTL.ZS |

They use the same World Bank access, licence (CC BY 4.0) and attribution as 09. Each value shows its year, and the app says when the latest year is missing for a country. **Weighted view.** Beside each country, the app shows one GDP growth and one inflation figure for the company per year, weighted by the country revenue mix in 09 for the matching fiscal year. Only countries with both a revenue share and a value for that year are included, the weights are rescaled over them, and the app shows what share of revenue is covered. Unemployment is not weighted.

> Example: 60% of revenue in a country with 2% GDP growth and 40% in one with 5% gives weighted growth of 0.6 × 2% + 0.4 × 5% = 3.2%, covering 100% of revenue.

Recessions are not detected automatically; teammates describe cycles in notes.

Teammates record how the company responds to cycles: whether demand rises or falls with the economy, interest rates or commodity prices, with examples from past downturns. Each note can link to the metric or indicator it refers to.

## Long-term trends

A list of long-term (secular) trends affecting the company's markets, such as an ageing population or a shift to online sales:

| Field | Notes |
|---|---|
| Trend | Short name |
| Direction | Tailwind, headwind or mixed for the company |
| Evidence | Linked metrics, World Bank indicators, market-size estimates from 09, or sources under 03 |
| Affected | Optional products, countries or competitors |
| Notes | The teammate's reasoning |

Direction is the teammate's judgement and is labeled as such.

## Active users

Daily and monthly active users are presets in the tracker. When both are recorded for the same period and definition, the app calculates **engagement** = daily active users ÷ monthly active users.

> Example: 30 million daily and 100 million monthly active users give engagement of 30%.

The workbook asked for this year and the previous five; the tracker keeps any number of periods. If a company stops reporting a metric, the series simply ends, and a note can record why.

## Social media audience

One follower metric per platform, with presets for X (formerly Twitter), YouTube, LinkedIn, Instagram, TikTok and Facebook, and any other platform the team adds. Each value records:

- the account name or link, because companies often have several accounts;
- the follower or subscriber count and the date it was read;
- the source, such as the platform page or a third-party statistics site.

The app does not scrape, log in to or call social media platforms. Platform-wide totals across accounts are shown only when each account has a value for the same date. A chart compares platforms over time.

## Milestones

| Field | Notes |
|---|---|
| Milestone | For example "1 million customers" or "first factory in Mexico" |
| Linked metric and target value | Optional; for example total customers, 1,000,000 |
| Target date | When the company said it would get there, with source |
| Status | Planned, Achieved, Missed or Withdrawn |
| Achieved date | With source |
| Notes | Context and reasons for any delay |

When a milestone is linked to a metric and a recorded value reaches the target, the app suggests marking it Achieved, but a teammate confirms it. A planned milestone past its target date is shown as Overdue until someone updates it. Milestones appear on the linked metric's chart and can be linked to catalysts in 05.

## Other figures

Free notes on other numbers about the company, its competitors and its market, each optionally linked to a metric, competitor from 08 or market from 09. Any figure that should be tracked over time can be turned into a metric.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Metric definition changes | The new values start a new segment; growth is not calculated across the change, and the chart shows a break |
| Different units or scopes | Never combined or compared in one calculation |
| Daily and monthly active users for different periods or definitions | Engagement is not calculated |
| World Bank data missing for a country or year | Shown as missing, never filled in |
| Country only in revenue mix, not in staff or operations | Still shown, because indicators follow the country mix in 09 |
| Several accounts on one platform | Kept separately; a total needs values for all accounts on the same date |
| Follower count from a third-party site | Labeled with that site as the source |
| Milestone target reached by an estimate | The app does not suggest Achieved from estimates or assumptions |
| Two values for the same metric and date | Both are kept; the chart uses the one marked as preferred and shows a conflict until one is chosen |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 62 · Cyclical trends | Comments on the economies the company operates in | World Bank GDP growth, inflation and unemployment per country, alongside notes. |
| 63 · Secular trends | Comments on market growth or decline | A trend list with direction, evidence links and affected areas. |
| 64 · DAU and MAU | Daily and monthly users for this year and the previous five | Tracker presets with any number of periods and an engagement ratio. |
| 65-68 · Social media subscribers | Follower counts and trends per platform | One metric per platform and account, recorded by hand; no scraping. The workbook's suggested statistics site is not required. |
| 69 · Customer milestones | Comments on products sold, customer numbers and similar | Milestones with targets, dates, status and linked metrics. |
| 70 · Other quantitative | Further numbers on the company, competitors and market | Notes that can become tracked metrics. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| K1 | Editors and Owners can create a metric from a preset or define their own, with name, definition, unit and period type |
| K2 | An Editor or Owner can save a metric as a team-wide template and add it to another company |
| K3 | Each metric shows the change from the previous value and a chart over time |
| K4 | Compound growth from 100 to 161.05 over five years shows 10.00% |
| K5 | Growth is not calculated across a definition, unit or scope change, and the chart shows a break |
| K6 | Engagement of 30 million daily over 100 million monthly active users shows 30%, and is not calculated when periods or definitions differ |
| K7 | For each country in the 09 country mix, GDP growth, inflation and unemployment are shown by year with World Bank attribution |
| K8 | Missing World Bank values are shown as missing |
| K9 | Follower counts are entered by hand per platform and account with a date and source; the app makes no requests to social media platforms |
| K10 | Milestones record target, target date, status and achieved date, and show on the linked metric's chart |
| K11 | A linked milestone whose target is reached by a sourced value is suggested as Achieved, and a teammate must confirm |
| K12 | A Planned milestone past its target date is shown as Overdue |
| K13 | Long-term trends record direction as a labeled judgement with linked evidence |
| K14 | Weighted GDP growth with 60% at 2% and 40% at 5% shows 3.2%, with the share of revenue covered |
| K15 | Templates shared by an Editor or Owner are available to the whole team, and editing a template leaves existing metrics unchanged |

## Open questions for related features

- 13 Stock details: whether user and customer metrics appear next to valuation ratios such as value per user.
- 15 Forecasts: whether tracked metrics such as units or users can drive revenue forecasts.
- 19 Dashboard: which metrics and milestones appear on the company dashboard.
