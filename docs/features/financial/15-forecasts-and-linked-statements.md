# 15 | Forecasts and linked statements

**Approved · Windows and macOS · History and seasonality from** [**14**](14-financial-history-and-red-flags.md) **· Price and volume from** [**10**](../measuring/10-unit-economics-and-customers.md) **· Metrics from** [**12**](../measuring/12-operating-trends-and-milestones.md) **· Market size from** [**09**](../measuring/09-market-size-and-exposure.md) **· Evidence rules in** [**03**](../workspace/03-sources-and-evidence.md)

## Purpose

Let the team build a forecast of the company's income statement, balance sheet and cash flow statement from a few clear assumptions, with the three statements linked so they always agree. Every forecast figure traces back to a driver and the evidence for it. Forecasts are the team's estimates, labeled as such, and are not predictions or recommendations.

**Confirmed:** Forecasts cover 5 fiscal years, with quarters for the first 2. Revenue is forecast by line, optionally from price × volume (10) or tracked metrics (12). Costs and balance-sheet items are set as a percent of revenue or a growth rate. Each model has base, upside and downside scenarios. A company can have several models, and an Editor or Owner marks one as the team reference. Each change to the reference keeps a saved version of the previous one. The base forecast shows the company's latest guidance beside it and flags years outside the range.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03. Every driver is an assumption or estimate under 03, and every forecast figure is labeled Calculated.

| Topic | Captures | Adapted from step |
|---|---|---|
| Revenue forecast | Revenue by line, by year and quarter | 87 |
| Income statement | Costs, profit, tax and earnings per share | 88 |
| Balance sheet | Working capital, equipment, debt and equity | 89 |
| Cash and use of cash | Cash balance, debt and how cash is used | 90 |
| Deferred revenue and bookings | Deferred revenue and bookings trends | 91 |
| Cash flow statement | Operating, investing and financing cash flows and free cash flow | 92 |

## Models

| Field | Notes |
|---|---|
| Name and author | For example "Base case after Q3 results" |
| Status | Draft (only the author sees it) or Shared (everyone with access to the company sees it) |
| Team reference | One shared model per company can be marked by an Editor or Owner; 16, 17 and 18 use it by default |
| Starting point | The latest reported fiscal year and quarters from 14 |
| Currency and units | The company's reporting currency; units such as thousands or millions are shown on every table |

**Reference versions.** Whenever the team reference is changed and saved, the app keeps the previous reference as a read-only version with its date and author. Reports and valuations record which version they used, and any two versions can be compared driver by driver and figure by figure. Versions follow the retention rules in 04.

A new model can start from scratch, from a copy of another model, or from the team reference. Editing a model never changes another model.

## Drivers

**Revenue lines.** Each model has any number of revenue lines, usually the products or segments in the revenue mix in 09. Each line is forecast in one of three ways:

| Method | Forecast |
|---|---|
| Growth rate | Prior year × (1 + growth) |
| Price × volume | Average price × units, both forecast per year, using the per-product history in 10 |
| Metric-based | A tracked metric from 12 × revenue per unit of that metric, for example paying customers × revenue per customer |

Total revenue is the sum of the lines.

**Costs and balance-sheet items.** Each of these is set per year as a percent of revenue, a growth rate or a fixed amount:

| Statement | Items |
|---|---|
| Income statement | Cost of goods sold, sales and marketing, research and development, general and administrative, depreciation, other income or expense |
| Balance sheet | Accounts receivable, inventory, accounts payable, deferred revenue, capital expenditure, debt issued or repaid, shares issued or bought back, dividends |
| Other | Interest rate on debt, tax rate, diluted share count |

Each driver shows its historical values from 14 beside the forecast, so the team can see when an assumption departs from the past. A driver can link to evidence under 03, such as guidance in 14 or a market estimate in 09.

## Linked statements

The statements are calculated in this order every time a driver changes:

1. **Income statement.** Revenue − cost of goods sold = gross profit. Gross profit − operating expenses − depreciation = operating income. Operating income − interest + other income = pre-tax income. Pre-tax income − tax = net income. Net income ÷ diluted shares = earnings per share.
2. **Balance sheet**, except cash. Receivables, inventory, payables and deferred revenue follow their drivers. Equipment = prior equipment + capital expenditure − depreciation. Debt = prior debt + debt issued − debt repaid. Equity = prior equity + net income − dividends + shares issued − buybacks.
3. **Cash flow statement.** Operating cash flow = net income + depreciation − increase in receivables − increase in inventory + increase in payables + increase in deferred revenue. Investing cash flow = − capital expenditure. Financing cash flow = debt issued − debt repaid + shares issued − buybacks − dividends.
4. **Cash.** Ending cash = beginning cash + operating + investing + financing cash flow. This becomes the balance-sheet cash.
5. **Checks.** Assets must equal liabilities plus equity, and balance-sheet cash must equal the cash flow statement's ending cash. Any difference is shown on every affected table and blocks marking the model as the team reference.

**Free cash flow** = operating cash flow − capital expenditure. **Bookings** = revenue + the increase in deferred revenue.

Interest is calculated on debt at the start of each period, so the statements do not depend on themselves in a loop.

> Example: revenue of 100 growing 10% gives 110. At 60% cost of goods sold, gross profit is 44. Sales and marketing at 15%, research at 10%, administration at 5% and depreciation at 4% of revenue leave operating income of 6.6. Interest of 5% on 20 of debt is 1.0, so pre-tax income is 5.6. Tax at 21% is 1.176, net income is 4.424, and with 10 shares earnings per share is 0.4424.
>
> If receivables rise by 1.5, inventory by 1.0 and payables by 0.8, operating cash flow is 4.424 + 4.4 − 1.5 − 1.0 + 0.8 = 7.124. With capital expenditure of 5.5, free cash flow is 1.624.
>
> Revenue of 110 with deferred revenue rising from 20 to 23 gives bookings of 113.

## Guidance comparison

For each metric the company guides on (14), the base scenario shows the latest guidance range given before the period beside the forecast figure. A forecast below the low end or above the high end is flagged as "Outside guidance", with the difference. The flag is informational: teams may disagree with guidance on purpose and can add a note. Upside and downside scenarios show the guidance range without flags.

## Quarters and years

For the first 2 forecast years, the model also has quarters.

- If the team enters quarterly drivers, each annual income and cash flow figure is the sum of its quarters, and the annual balance sheet equals the fourth quarter.
- If the team enters only annual drivers, the app spreads annual revenue across quarters using the average seasonality shares in 14, and spreads costs the same way unless they are set separately.
- Annual earnings per share is calculated from annual net income and the year's average share count, not by adding quarterly earnings per share.

The app shows any difference between the quarters and the year, which can only arise from a manual override, and the model cannot become the reference until it is resolved.

## Scenarios

Each model has base, upside and downside scenarios. The upside and downside scenarios start as copies of the base and change only the drivers the team overrides; every other driver follows the base. Overridden drivers are highlighted, and a comparison table shows revenue, operating income, earnings per share and free cash flow for each scenario side by side.

> Example: if base growth is 10% and the upside overrides it to 15%, upside revenue on 100 is 115, while every other driver stays the same as the base.

## Cash, use of cash and deferred revenue

These topics combine the forecast with history from 14:

- cash, debt and net cash (cash − debt) over time;
- how cash was used, as shares of operating cash flow spent on capital expenditure, acquisitions, dividends, buybacks and debt repayment;
- deferred revenue and bookings over time, with bookings growth beside revenue growth, which also feeds the bookings check in 14.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Statements do not balance | Difference shown; the model cannot become the reference |
| Ending cash below zero | Warning that the model implies new funding; the team adds debt or shares, or accepts it with a note |
| Pre-tax loss | Tax is zero unless the team sets a tax benefit |
| Fewer than two years of history | The model can still be built, but historical comparisons are missing |
| Revenue line from price × volume missing price or volume | That line cannot be calculated, and total revenue says which line is incomplete |
| Forecast revenue above the reference market size in 09 | The market check in 14 raises a flag |
| Reference model edited | Recalculated everywhere it is used, with the change recorded in history under 01A |
| Driver outside its historical range | Highlighted beside the history, never blocked |
| Units differ between history and model | Converted when known, otherwise the model cannot start |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 87 · Revenue forecast | Revenue lines with quarterly and annual history and forecasts, growth and share of total | Any number of lines, each from growth, price × volume or a tracked metric. |
| 88 · Income statement forecast | Revenue, cost lines, margins, guidance comparison, earnings | Drivers per line with history beside them; guidance tracking moves to 14. |
| 89 · Balance sheet | Working capital as % of revenue, equipment and capital expenditure, debt, equity | Cash comes from the cash flow statement, with a balance check. |
| 90 · Cash and use of cash | Commentary on cash, debt and use of cash | Calculated net cash and use-of-cash shares, alongside notes. |
| 91 · Deferred revenue | Deferred revenue and bookings commentary | Bookings calculated and fed to the check in 14. |
| 92 · Cash flow statement | Operating, investing and financing cash flows, a cash check and free cash flow | Depreciation is added back in full rather than as its change, and interest uses starting debt. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| L1 | A model forecasts 5 fiscal years, with quarters for the first 2 |
| L2 | Revenue lines can use growth, price × volume or a tracked metric, and total revenue is their sum |
| L3 | The worked example gives operating income 6.6, net income 4.424 and earnings per share 0.4424 |
| L4 | The worked example gives operating cash flow 7.124 and free cash flow 1.624 |
| L5 | Bookings for revenue 110 with deferred revenue rising from 20 to 23 show 113 |
| L6 | Assets equal liabilities plus equity and balance-sheet cash equals ending cash, or the difference is shown |
| L7 | A model that does not balance cannot be marked as the team reference |
| L8 | Quarterly income and cash flow figures sum to the annual figure, and annual earnings per share uses the average share count |
| L9 | With annual drivers only, quarters follow the seasonality shares in 14 |
| L10 | Upside and downside scenarios inherit every driver not overridden, and overrides are highlighted |
| L11 | Only one shared model per company is the team reference, set by an Editor or Owner |
| L12 | Draft models are visible only to their author |
| L13 | Each driver shows its history beside the forecast |
| L14 | Ending cash below zero shows a warning |
| L15 | Saving a change to the team reference keeps the previous reference as a read-only version, and two versions can be compared |
| L16 | Reports and valuations record which reference version they used |
| L17 | Base forecasts outside the latest guidance range are flagged with the difference, and the flag never blocks |

## Open questions for related features

- 16 Earnings and revenue valuations: apply multiples to the forecast earnings and revenue of each scenario.
- 17 Discounted cash flow: uses free cash flow from the reference model and its scenarios.
- 18 Valuation comparison: which model and scenario each method used.
