# 17 | Discounted cash flow and sensitivity

**Approved · Windows and macOS · Free cash flow from** [**15**](15-forecasts-and-linked-statements.md) **· Price, beta and debt from** [**13**](13-stock-details-and-peer-comparison.md) **· Discount rate used by** [**16**](16-earnings-and-revenue-valuations.md) **· Evidence rules in** [**03**](../workspace/03-sources-and-evidence.md)

## Purpose

Estimate what the company's forecast cash flows would be worth today, show every input behind the discount rate and the terminal value, and show how much the result moves when those inputs change. The result is a scenario estimate based on the team's assumptions, not a price target, prediction or recommendation, and the app says so beside it.

**Confirmed:** The discount rate is calculated from stated inputs (risk-free rate, beta, market premium, cost of debt, tax rate and market-value weights), and the team can override it with a reason. For U.S. dollars, the risk-free rate is filled from the U.S. Treasury's 10-year yield; for other currencies it is entered by hand. The terminal value uses long-term growth by default, with an exit-multiple result shown beside it. Sensitivity is a 5 × 5 grid of discount rate and terminal assumption, plus a chart ranking which inputs move the value most. The app warns when the terminal value is more than 75% of enterprise value (Owner-adjustable). A mid-year timing option is available and off by default.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03. Inputs are sourced figures or assumptions under 03, and results are labeled Calculated.

| Topic | Captures | Adapted from step |
|---|---|---|
| Discounted cash flow | Discount rate, present value of forecast cash flows, terminal value and value per share | 95 |
| Sensitivity | How the value changes with the discount rate, terminal assumption and key drivers | 97 |

## Discount rate

The discount rate is the weighted average cost of capital:

| Input | Default source |
|---|---|
| Risk-free rate | For U.S. dollars, the 10-year yield from the U.S. Treasury's Daily Treasury Par Yield Curve Rates, with its date; otherwise entered with a source |
| Beta | From 13 |
| Market premium | Entered by the team as an assumption, with a source |
| Pre-tax cost of debt | Entered, or interest ÷ average debt from 14 |
| Tax rate | From the forecast model in 15 |
| Weights | Market value from 13 and total debt from the latest balance sheet |

| Figure | Formula |
|---|---|
| Cost of equity | Risk-free rate + beta × market premium |
| After-tax cost of debt | Pre-tax cost of debt × (1 − tax rate) |
| Equity weight | Market value ÷ (market value + debt) |
| Discount rate | Equity weight × cost of equity + debt weight × after-tax cost of debt |

> Example: a 4% risk-free rate, beta of 1.2 and 5% market premium give a 10% cost of equity. A 6% cost of debt at a 25% tax rate is 4.5% after tax. With a market value of 800 and debt of 200, the weights are 80% and 20%, so the discount rate is 0.8 × 10% + 0.2 × 4.5% = 8.9%.

**Override.** An Editor or Owner can replace the calculated rate with their own, with a required reason. The calculated rate stays visible beside it. 16 uses whichever rate is in effect.

The Treasury yield is refreshed daily through the team service. If it cannot be fetched, the last value is used and labeled with its date.

## Valuation

The discounted cash flow uses free cash flow (operating cash flow − capital expenditure) from the chosen model and scenario in 15, and records the model, reference version and scenario.

1. **Present value of forecast cash flows.** Each year's free cash flow ÷ (1 + discount rate) ^ years, where years runs from the price date to the end of that fiscal year, counted in days ÷ 365.25. If the price date falls inside the first forecast year, only the part of that year's cash flow after the price date is counted, in proportion to the days remaining.
2. **Terminal value at the end of the last forecast year.** Long-term growth: last free cash flow × (1 + growth) ÷ (discount rate − growth). Exit multiple: last year's EBITDA × chosen enterprise value/EBITDA multiple.
3. **Present value of the terminal value**, discounted over the same number of years as the last forecast cash flow.
4. **Enterprise value** = present value of cash flows + present value of terminal value.
5. **Equity value** = enterprise value − debt + cash, using the latest reported balance sheet.
6. **Value per share** = equity value ÷ current diluted shares.

> Example: free cash flow of 100, 110, 121, 133.1 and 146.41 over five years at 8.9%, starting at a fiscal year end, has a present value of 468.51. With 2.5% long-term growth, the terminal value is 146.41 × 1.025 ÷ (0.089 − 0.025) = 2,344.85, worth 1,531.00 today. Enterprise value is 1,999.51. With debt of 200, cash of 50 and 100 shares, equity value is 1,849.51, or 18.50 per share.
>
> With a 10× exit multiple on final-year EBITDA of 250, the terminal value is 2,500, worth 1,632.30 today, giving 19.51 per share.

**Cross-checks shown beside the result:**

- the share of enterprise value that comes from the terminal value (76.6% in the example), with a warning when it is above 75%, because most of the value then rests on the years after the forecast. Owners can change the limit for the team, and the warning never blocks;
- the exit multiple implied by the growth method (9.38× in the example) and the growth implied by the exit multiple (2.88%);
- the difference from the current price in 13, labeled "difference from current price".

**Mid-year timing.** Each valuation has an option, off by default, to treat each year's cash flow as arriving in the middle of the year, so it is discounted half a year less. The terminal value is still discounted from the end of the last forecast year. The result says which timing it used.

> Example: with mid-year timing, the present value of the forecast cash flows above is 488.91 and value per share is 18.70, compared with 18.50 at year end.

**Scenarios.** The calculation runs for the downside, base and upside scenarios in 15, each with the same discount rate unless the team sets scenario-specific terminal assumptions.

## Sensitivity

**Grid.** A 5 × 5 table of value per share for the base scenario, with the discount rate across the top and the terminal assumption down the side. The middle cell is the current result. Default steps are 1 percentage point for the discount rate and 0.5 points for long-term growth, or 1× for an exit multiple; Editors and Owners can change the steps per valuation. Cells where growth is not below the discount rate show n/m.

**Which inputs matter most.** A ranked bar chart shows how far value per share moves when each input is moved down and up by a set amount, with everything else unchanged:

| Input | Default move |
|---|---|
| Discount rate | ± 1 point |
| Long-term growth or exit multiple | ± 0.5 point or ± 1× |
| Revenue growth in every forecast year | ± 2 points |
| Operating margin in every forecast year | ± 2 points |
| Capital expenditure as % of revenue | ± 1 point |
| Beta | ± 0.2 |

Driver moves recalculate the linked statements in 15 temporarily; they never change the saved model.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Long-term growth equal to or above the discount rate | Not calculated (n/m) |
| Negative free cash flow in some years | Included as negative; the value is still calculated |
| Negative final-year free cash flow with the growth method | Terminal value is not calculated; the app suggests the exit multiple method |
| Negative or zero final-year EBITDA with the exit multiple | Not calculated |
| Equity value negative | Shown as negative with a warning |
| Treasury yield unavailable | Last value used with its date; other currencies always manual |
| Rate overridden | The calculated rate and the reason stay visible, and 16 notes the override |
| Model does not balance in 15 | Result shown with a warning |
| Forecast currency differs from price currency | Value per share converted with the dated exchange rate in 13 |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 95 · Discounted cash flow | Five forecast years of free cash flow, a discount rate from cost of equity and debt, a growth-based terminal value, equity value and value per share | Terminal value discounted over the same period as the final cash flow; cash added back as well as debt subtracted; exact years from the price date; exit-multiple method and cross-checks added; Treasury yield filled for U.S. dollars. |
| 97 · Sensitivity analysis | A grid of discount rates and growth rates | Smaller default steps that the team can change, and a ranked chart of the inputs that move value most. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| N1 | The worked discount-rate example gives a 10% cost of equity, 4.5% after-tax cost of debt and an 8.9% discount rate |
| N2 | An override needs a reason and leaves the calculated rate visible |
| N3 | For U.S. dollars the risk-free rate is the Treasury 10-year yield with its date; other currencies need a manual entry |
| N4 | The worked valuation gives a present value of 468.51, enterprise value of 1,999.51 and 18.50 per share |
| N5 | The exit-multiple example gives 19.51 per share, shown beside the growth result |
| N6 | The terminal share, implied exit multiple and implied growth are shown |
| N7 | A price date inside the first forecast year counts only the remaining part of that year's cash flow |
| N8 | Growth at or above the discount rate shows n/m |
| N9 | The 5 × 5 grid centres on the current result, and Editors and Owners can change its steps |
| N10 | The ranked chart moves each input down and up and never changes the saved model |
| N11 | Each valuation records the model, reference version and scenario it used |
| N12 | Results are labeled as scenario estimates and the gap to price as "difference from current price" |
| N13 | A terminal share above 75% shows a warning, and Owners can change the limit |
| N14 | Mid-year timing is off by default; when on, the worked example gives 488.91 and 18.70 per share, and the result states its timing |

## Open questions for related features

- 18 Valuation comparison: shows the discounted cash flow result for each scenario beside the methods in 16.
- 03A Data providers: the Treasury yield is fetched by the team service alongside other provider data.
