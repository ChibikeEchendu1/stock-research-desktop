# 16 | Earnings and revenue valuations

**Approved · Windows and macOS · Forecasts from** [**15**](15-forecasts-and-linked-statements.md) **· Peer medians from** [**13**](13-stock-details-and-peer-comparison.md) **· Valuation history from** [**14**](14-financial-history-and-red-flags.md) **· Discount rate from** [**17**](17-discounted-cash-flow-and-sensitivity.md)

## Purpose

Show what the company's forecast earnings and revenue would imply about its value if the market valued it at chosen multiples. The team chooses the multiples, sees the references behind them, and sees each result in today's terms. Results are scenario estimates based on the team's assumptions; they are not price targets, predictions or recommendations, and the app says so beside every result.

**Confirmed:** Methods are price/earnings, growth-adjusted price/earnings (PEG), price/sales, enterprise value/sales and enterprise value/EBITDA. The team sets low, middle and high multiples for each method, with peer medians from 13 and the company's own history from 14 shown as references. Forecast scenarios and multiples are paired: downside with low, base with middle, upside with high. Future values are discounted to today using the discount rate from 17, counting exact years from the price date. Each method highlights one headline year, defaulting to the second forecast year. The app warns when a PEG-implied price/earnings is above both the peer range and the company's historical high.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03. Chosen multiples are assumptions under 03, and results are labeled Calculated.

| Topic | Captures | Adapted from step |
|---|---|---|
| Earnings valuation | Value from forecast earnings per share at chosen price/earnings or PEG multiples | 93 |
| Revenue valuation | Value from forecast revenue or EBITDA at chosen sales or EBITDA multiples | 94 |

## Inputs

| Input | From |
|---|---|
| Forecast revenue, EBITDA, earnings per share, diluted shares, debt and cash per year and scenario | The team reference model in 15, or another shared model the team picks |
| Price and its date | 13 |
| Peer median multiples | 13, using the included peers |
| The company's own multiples over time | Valuation history in 14 |
| Discount rate | The team's discount rate in 17 |

Each valuation records which model, reference version and scenario it used (15), so it can be reproduced.

## Choosing multiples

For each method, the team enters a low, middle and high multiple. Beside the entry, the app shows:

- the current multiple from 13;
- the peer median, and the peer range, from 13;
- the company's own low, median and high over its history in 14.

The multiples must satisfy low ≤ middle ≤ high. Each set of multiples has a note for the team's reasoning and can link to evidence under 03.

## Methods

Each method values every forecast year. Per-share values use that year's forecast diluted share count.

| Method | Value per share |
|---|---|
| Price/earnings | Forecast earnings per share × chosen price/earnings |
| Growth-adjusted (PEG) | Forecast earnings per share × (chosen PEG × growth in percent) |
| Price/sales | Forecast revenue × chosen price/sales ÷ shares |
| Enterprise value/sales | (Forecast revenue × chosen multiple − net debt) ÷ shares |
| Enterprise value/EBITDA | (Forecast EBITDA × chosen multiple − net debt) ÷ shares |

Net debt is the forecast debt − forecast cash for the same year from 15.

**Growth for PEG** is the compound annual growth of earnings per share from the latest reported fiscal year to the valuation year, using the formula in 09, so one unusual year does not swing the result.

> Example: forecast earnings per share of 3.00 at 20× price/earnings gives 60.00. With 15% growth and a PEG of 1.5, the implied price/earnings is 1.5 × 15 = 22.5, giving 67.50.
>
> Example: forecast revenue of 500 at 4× price/sales with 100 shares gives 20.00. At 4× enterprise value/sales with net debt of 200 it gives (2,000 − 200) ÷ 100 = 18.00. EBITDA of 100 at 12× gives (1,200 − 200) ÷ 100 = 10.00.

**Headline year.** All five forecast years are shown, and one is highlighted as the headline year used in 18 and in reports. The team picks it per valuation; it defaults to the second forecast year.

**Stretch warning.** When the price/earnings implied by the PEG method is above both the top of the peer range in 13 and the company's own historical high in 14, the result is marked "Above peer and historical range". The warning is informational and never blocks.

## Scenario pairs

Each method shows three results per year:

| Case | Forecast scenario | Multiple |
|---|---|---|
| Low | Downside | Low |
| Middle | Base | Middle |
| High | Upside | High |

The pairing is labeled on every result, so it is clear that the low case combines weaker results with a lower multiple.

## Today's value

Each future value is discounted to the price date:

**Today's value** = future value ÷ (1 + discount rate) ^ years, where years = days between the price date and the end of the valuation year ÷ 365.25.

> Example: a value of 67.50 at the end of a fiscal year 3.5 years after the price date, at a 9% discount rate, is 67.50 ÷ 1.09^3.5 = 49.92 today.

The table shows both the future value and today's value, and the gap to the current price from 13 as a percentage. The gap is labeled "difference from current price", never "upside" or "target".

## Rules and edge cases

| Situation | Rule |
|---|---|
| Earnings per share zero or negative in a year | Price/earnings and PEG are not calculated for that year (n/m, as in 13) |
| Growth zero, negative or not calculable | PEG is not calculated |
| EBITDA zero or negative | Enterprise value/EBITDA is not calculated |
| Equity value after net debt is negative | Shown as negative with a warning, never as zero |
| Low > middle or middle > high | The set cannot be saved |
| Discount rate missing in 17 | Future values are shown; today's values say the rate is missing |
| Price older than the freshness limit in 13 | The gap to the current price is labeled stale |
| Model has unresolved balance or quarter differences in 15 | Results are shown with a warning that the model does not balance |
| Forecast and price in different currencies | Converted with the dated exchange rate in 13 |
| Reference model changes | Results recalculate and record the new version |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 93 · Price over earnings | Bear, middle and bull values from forecast earnings using PEG multiples of 1, 1.5 and 2, market value targets and a discounted value | Team-chosen multiples with peer and historical references; direct price/earnings added; growth uses compound growth; discounting counts exact years from the price date. |
| 94 · Price over revenue | Values at fixed 5×, 7.5× and 10× revenue, and a discounted value | Team-chosen multiples; enterprise value/sales and enterprise value/EBITDA added, with net debt from the forecast. |

The workbook's fixed multiples and four-year discount period are not carried over.

## Acceptance criteria

| ID | Criterion |
|---|---|
| X1 | Each valuation records the model, reference version and scenarios it used |
| X2 | The multiple entry shows the current multiple, the peer median and range, and the company's own historical low, median and high |
| X3 | Multiples cannot be saved unless low ≤ middle ≤ high |
| X4 | Earnings per share of 3.00 at 20× gives 60.00, and at PEG 1.5 with 15% growth gives 67.50 |
| X5 | Revenue of 500 with 100 shares gives 20.00 at 4× price/sales, and 18.00 at 4× enterprise value/sales with net debt of 200 |
| X6 | EBITDA of 100 at 12× with net debt of 200 and 100 shares gives 10.00 |
| X7 | 67.50 at 3.5 years and 9% shows 49.92 today |
| X8 | Low, middle and high cases pair downside, base and upside scenarios with low, middle and high multiples, and say so |
| X9 | Methods that are not meaningful show n/m with a reason |
| X10 | Results are labeled as scenario estimates, and the gap to the price is called "difference from current price" |
| X11 | A missing discount rate leaves future values visible and explains why today's values are missing |
| X12 | One headline year is highlighted per valuation, defaulting to the second forecast year, and the team can change it |
| X13 | A PEG-implied price/earnings above both the peer range and the historical high is marked, without blocking |

## Open questions for related features

- 17 Discounted cash flow: owns the discount rate used here.
- 18 Valuation comparison: which year and case from each method appear in the comparison.
