# 11 | Ownership and workforce

**Approved · Windows and macOS · Leaders from** [**05**](../business/05-company-and-leadership-profile.md) **· Countries from** [**09**](09-market-size-and-exposure.md) **· SEC EDGAR access in** [**03A**](../workspace/03a-financial-data-providers.md) **· Evidence rules in** [**03**](../workspace/03-sources-and-evidence.md)

## Purpose

Show who owns the company and who works there: the largest shareholders and how their stakes change, what insiders buy and sell, how many people the company employs and where, how many leave and join each year, and how employees rate their leadership. Filing data is imported where the app can get it for free, and everything else is recorded by the team with a date and a source.

**Confirmed:** Teammates record shareholders with dates and sources; for U.S. companies the app also lists institutional holdings reported on SEC Form 13F. Insider trades are imported from SEC Form 4 filings on EDGAR for U.S. companies, and teammates add others by hand. Headcount, staff by country, turnover and hiring are recorded per fiscal year and charted. Employee ratings of leadership are recorded by hand with the site, date and number of reviews. The app flags insider buying clusters and concentrated ownership, with Owner-adjustable limits.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced, an estimate, an assumption or calculated). The shared rules for units, periods and missing values in 09 apply here too.

| Topic | Captures | Adapted from step |
|---|---|---|
| Shareholders | Largest holders, their stakes, style and location, and changes over time | 55 |
| Headcount | Total, full-time and temporary or outsourced staff per fiscal year | 56 |
| Staff by country | Full-time employees per country per fiscal year | 57 |
| Turnover and training | Departures, turnover rate and training spend | 58 |
| Hiring | New hires per year by level, and notable roles | 59 |
| Insider trades | Purchases and sales by directors, officers and large holders | 60 |
| Employee ratings | Ratings employees give leadership on review sites, over time | 61 |

## Shareholders

A shareholder list per company, with one dated entry per holder per "as of" date:

| Field | Notes |
|---|---|
| Holder | Name, with type: institution, fund, individual, insider, government, employee plan or other |
| As of | The date the holding was reported, not the date it was entered |
| Shares held | Number of shares, per share class when the company has more than one |
| Percent held | Entered from the source, or calculated as shares held ÷ shares outstanding |
| Investment style | Optional: growth, value, blend, index, activist, strategic or unknown |
| Location | Optional country from the shared list in 09 |
| Source | Filing, company report, provider or other source under 03 |

**Calculated views**

- **Top holders.** The largest holders at a chosen date, ranked by percent held, with the top holder's share and the top ten combined.
- **Changes.** For each holder seen on two dates, the change in shares and in percent, marked New, Increased, Reduced, Unchanged or Exited.
- **Mix.** Shares of the top-holder total by holder type, style and country, shown as charts.
- **Concentration flag.** The app flags concentrated ownership when the top holder has more than 20% or the top ten together have more than 50%. Owners can change both limits for the team. The flag is informational and never blocks work.
- **Insider and employee ownership.** The combined percent held by holders typed as insider or employee plan, when recorded.

**SEC Form 13F holdings (U.S. companies).** Investment managers with at least $100 million in U.S.-listed equities report their holdings on Form 13F within 45 days after each quarter ends ([SEC Form 13F FAQ](https://www.sec.gov/rules-regulations/staff-guidance/frequently-asked-questions-about-form-13f)). The app lists these reported holdings for the company's stock, through the same EDGAR access as 03A, labeled with the quarter and filing date. A teammate can promote a listed holding into the shareholder list in one step, keeping the filing as its source. The app explains that 13F data is up to 45 days old at filing, covers only managers above the threshold and only long positions, and is not a complete ownership record.

**Percent calculation.** When percent held is calculated, the shares-outstanding figure and its date are shown beside it. If the shares-outstanding date is more than 90 days from the holding's "as of" date, the app warns that the percentage may be off.

## Headcount

Per fiscal year (or quarter when reported):

| Field | Notes |
|---|---|
| Total employees | As reported, with the definition the company uses when stated |
| Full-time | Optional |
| Part-time | Optional |
| Temporary or contract | Optional, including outsourced work the company quantifies |
| Notes | Changes in definition, acquisitions, layoffs |

A chart shows headcount over time, stacked by type when the parts are recorded. If full-time, part-time and temporary are all recorded and their sum differs from the reported total, the app shows the gap without changing either figure, because companies often count these groups differently.

## Staff by country

Per fiscal year, any number of rows of country and full-time employees, using the country list from 09 (the workbook limited this to ten). The app shows:

- each country's share of the recorded total;
- an "Other or unspecified" remainder when the country rows add up to less than total employees;
- a warning when the country rows add up to more than total employees;
- a chart of the largest countries over time.

Regions (such as "Europe") are allowed as rows when the company reports only by region, and are labeled as regions.

## Turnover and training

Per fiscal year:

| Field | Notes |
|---|---|
| Departures | Employees who left, voluntary and involuntary when reported |
| Headcount at start and end of year | Taken from Headcount when present |
| Turnover rate | Calculated, or entered as reported by the company |
| Turnover by country | Optional rate per country |
| Training cost | Total spend, with currency |
| Training hours | Total or per employee, as reported |

**Turnover rate** = departures ÷ average headcount, where average headcount = (start + end) ÷ 2.

> Example: 1,000 employees at the start of the year, 1,100 at the end, 150 departures. Average headcount is 1,050, so turnover is 150 ÷ 1,050 = 14.29%.

When the company reports its own turnover rate, the app shows it as reported and does not replace it, since company definitions vary. **Training cost per employee** is training cost ÷ average headcount.

## Hiring

Per fiscal year:

| Field | Notes |
|---|---|
| Total hires | As reported or estimated |
| Hires by level | Optional counts for entry, professional, manager, executive and unknown |
| Notable roles | A list of titles, with date, location and source (for example a new chief technology officer, or a large engineering hiring push) |

**Headcount check.** When start headcount, hires, departures and end headcount are all recorded, the app compares start + hires − departures with the end figure and shows the difference. Example: 1,000 + 250 − 150 = 1,100. A difference is not an error in itself (acquisitions, divestitures and definitions change counts), so the app shows it with a note field rather than a warning.

Senior appointments can be linked to the leader list in 05.

## Insider trades

A list of trades by directors, officers, large holders and other insiders:

| Field | Notes |
|---|---|
| Insider | Name and role, linked to the leader list in 05 when they match |
| Transaction date and filing date | Both are kept |
| Type | Purchase, sale, grant or award, option exercise, tax withholding, gift or other |
| Shares and price | With currency |
| Value | Calculated as shares × price |
| Shares held after | When reported |
| Planned trade | Marked when the filing says it was made under a pre-arranged trading plan |
| Source | Filing or other source under 03 |

**SEC Form 4 import (U.S. companies).** Directors, officers and holders of more than 10% must report changes in their holdings on Form 4 within two business days of the trade ([Investor.gov bulletin on Forms 3, 4 and 5](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-69)). The app imports these filings from EDGAR through the team service in 03A, maps each filing's transaction code to the types above, and links each trade to its filing. Imported trades are read-only; a teammate can add a note or comment but not change the filed figures. If a filing is amended, the app shows the amended version and keeps the original visible.

**Manual trades.** For companies outside the U.S., or trades the import missed, Editors and Owners add trades by hand with a source.

**Summary.** For a chosen period, the app shows open-market purchases and open-market sales separately, with counts, shares and values, and lists the largest by value. Grants, option exercises, tax withholding and gifts are shown in their own group, because they usually do not reflect an insider choosing to buy or sell. **Buying clusters.** The app flags a cluster when three or more different insiders make open-market purchases within any 30-day window, and lists the trades involved. Planned trades are included but marked. The flag is informational, not a signal to trade.

A chart plots purchases and sales over time against the stock price when 13 provides it.

## Employee ratings

A dated list of ratings:

| Field | Notes |
|---|---|
| Site | Name and link of the review site |
| Date checked | When the teammate read the rating |
| Overall rating | Value and scale (for example 3.9 out of 5) |
| Leadership rating | Optional, such as a chief executive approval rate when the site shows one |
| Number of reviews | As shown by the site |
| Notes | Themes summarized in the teammate's own words |

A chart shows each site's rating over time. Ratings from different sites or scales are never averaged together. The app does not scrape or import review sites, and notes should summarize rather than copy review text. A rating based on fewer than 25 reviews is labeled as a small sample.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Several share classes | Holdings, percentages and insider trades are kept per class, and totals say which classes they include |
| Holder appears under different names | Teammates can merge holder entries; the merge is recorded in history under 01A |
| 13F or Form 4 data unavailable | The rest of the feature works; the app says the import is unavailable and when it last succeeded |
| Company is not U.S.-listed | No 13F or Form 4 import; all entries are manual |
| Stock split between dates | Share counts are compared only when the split is recorded; otherwise the change view warns that a split may distort it |
| Turnover reported by the company | Shown as reported next to any calculated rate, never replaced |
| Average headcount is zero or missing | Turnover and training per employee are not calculated |
| Country rows exceed total employees | Warning, figures kept as entered |
| Review site changes its scale | Each entry keeps its own scale, and the chart starts a new line for a new scale |
| Insider is also a large holder | The trade is linked to both the leader and the shareholder entry |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 55 · Shareholder concentration | Top ten holders with percentages, style and location comments | Dated holders with change tracking, mix charts and listed 13F holdings for U.S. companies. |
| 56 · Number of employees | Total and temporary employees | Full-time, part-time and temporary per fiscal year with a chart. |
| 57 · Employees per location | Up to ten countries | Any number of countries or regions per year, with share, remainder and warnings. |
| 58 · Employee turnover | Turnover, training cost and time commentary | A stated turnover formula, training per employee and per-country rates. |
| 59 · Hiring numbers and titles | Hiring trends and levels | Hires by level, notable roles and a headcount check. |
| 60 · Employee buys or sells | Commentary on insider purchases and sales | Imported Form 4 trades for U.S. companies, manual trades elsewhere, and a purchases-versus-sales summary. Employee ownership is recorded through holder types. |
| 61 · Boss scoring | A leadership score from employee review sites | Dated ratings per site with scale and review count, charted over time. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| H1 | A holder entry needs a name, an "as of" date and either shares or percent held |
| H2 | Calculated percent held shows the shares-outstanding figure and date, and warns when the dates are more than 90 days apart |
| H3 | The top-holders view shows the top holder's share and the top ten combined at a chosen date |
| H4 | The changes view marks each holder New, Increased, Reduced, Unchanged or Exited between two dates |
| H5 | For a U.S. company, reported 13F holdings are listed with quarter and filing date, and can be promoted to the shareholder list with the filing as source |
| H6 | The 13F list states its threshold, delay and coverage limits |
| H7 | Headcount is charted per fiscal year, and a gap between the parts and the total is shown without changing either |
| H8 | Staff by country accepts any number of rows, shows an unspecified remainder and warns when rows exceed the total |
| H9 | Turnover with start 1,000, end 1,100 and 150 departures shows 14.29% |
| H10 | A company-reported turnover rate is shown as reported next to any calculated rate |
| H11 | The headcount check shows start + hires − departures against the end figure |
| H12 | For a U.S. company, Form 4 trades are imported with transaction and filing dates, type and a link to the filing, and cannot be edited |
| H13 | The insider summary separates open-market purchases and sales from grants, exercises, tax withholding and gifts |
| H14 | Editors and Owners can add manual insider trades with a source; Viewers cannot |
| H15 | Ratings record site, date, value with scale and review count, and ratings on different scales are never averaged |
| H16 | Ratings with fewer than 25 reviews are labeled as a small sample |
| H17 | Ownership is flagged as concentrated when the top holder exceeds 20% or the top ten exceed 50%, and Owners can change both limits |
| H18 | Three or more different insiders making open-market purchases within 30 days are flagged as a cluster, with the trades listed |

## Open questions for related features

- 13 Stock details: shares outstanding and price history used here for percentages and the insider chart.
- 19 Dashboard: which ownership and workforce charts appear on the company dashboard.
- 03B AI chat: the AI may read these records under its existing rules; Form 4 and 13F data come from public filings.
