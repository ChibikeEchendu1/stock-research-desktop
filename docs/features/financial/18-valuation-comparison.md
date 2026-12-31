# 18 | Valuation comparison

**Approved · Windows and macOS · Multiple-based results from** [**16**](16-earnings-and-revenue-valuations.md) **· Discounted cash flow from** [**17**](17-discounted-cash-flow-and-sensitivity.md) **· Price from** [**13**](13-stock-details-and-peer-comparison.md) **· Forecast models from** [**15**](15-forecasts-and-linked-statements.md)

## Purpose

Bring every valuation method together on one screen so the team can see where they agree, where they differ, and which could not be calculated and why. The comparison shows a range rather than a single answer. Results are scenario estimates based on the team's assumptions, not price targets, predictions or recommendations, and the app says so on the screen and in every snapshot.

**Confirmed:** A range chart shows one bar per method from its low to its high case, with the current price as a line, plus a table. The comparison shows the overall range; a team-weighted blend is optional and always shows its weights. Editors and Owners save dated snapshots that freeze all inputs, and reports use snapshots. The app warns when the highest middle result is more than twice the lowest (Owner-adjustable), and reminds the team to save a new snapshot when the price moves more than 20% or the reference model changes.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03. Weights are assumptions under 03, and results are labeled Calculated.

| Topic | Captures | Adapted from step |
|---|---|---|
| Valuation comparison | Every method's low, middle and high results against the current price, the overall range, an optional blend and saved snapshots | 96 |

## Methods compared

| Row | From | Low, middle and high |
|---|---|---|
| Price/earnings | 16 | Today's values for the headline year in the low, middle and high cases |
| Growth-adjusted price/earnings (PEG) | 16 | Same |
| Price/sales | 16 | Same |
| Enterprise value/sales | 16 | Same |
| Enterprise value/EBITDA | 16 | Same |
| Discounted cash flow, long-term growth | 17 | Downside, base and upside scenarios |
| Discounted cash flow, exit multiple | 17 | Same |

Every row shows its source model, reference version and scenario (15), and the date of its inputs. A method the team has not set up is listed as "Not set up". A method that cannot be calculated shows n/m with the reason from 16 or 17, for example "earnings per share negative in the headline year".

## Range chart and table

The chart has one horizontal bar per available method, from its low to its high result, with a mark at the middle result. A vertical line shows the current price from 13, with its date. Methods that are n/m or not set up are listed under the chart with their reasons rather than drawn.

The table shows, for each method, the low, middle and high results and each result's difference from the current price in percent, labeled "difference from current price".

**Overall range** is the lowest low and the highest high across the available methods, with the methods that set each end named.

> Example: with a current price of 40, price/earnings gives 38, 45 and 55; price/sales gives 30, 40 and 52; discounted cash flow gives 33, 42 and 51; and enterprise value/EBITDA is n/m because EBITDA is negative. The overall range is 30 (price/sales) to 55 (price/earnings), and enterprise value/EBITDA is listed as n/m with its reason.

**Spread warning.** When the highest middle result among the available methods is more than twice the lowest, the comparison shows "Methods disagree widely" and names the two methods. Owners can change the limit for the team. The warning is informational and never blocks. In the example above, the middle results run from 40 to 45, so there is no warning.

## Team-weighted blend

The blend is off by default. An Editor or Owner can turn it on and give each available method a weight:

- weights must add up to 100%, and n/m or unset methods cannot be weighted;
- the blend uses the middle results; low and high blends use the low and high results with the same weights;
- the weights and a required reason are shown beside the blend every time it appears.

> Example: weights of 50% discounted cash flow, 30% price/earnings and 20% price/sales give a middle blend of 0.5 × 42 + 0.3 × 45 + 0.2 × 40 = 42.50, which is 6.25% above the current price of 40.

If a weighted method later becomes n/m or is removed, the blend is hidden and the app asks for new weights. It never quietly shares the missing weight among the remaining methods.

## Snapshots

An Editor or Owner can save a snapshot of the comparison:

| Recorded | Notes |
|---|---|
| Name, date and author | For example "After Q3 results" |
| Price and its date | From 13 |
| Every method's inputs and results | Model, reference version, scenarios, multiples, discount rate, terminal assumptions and headline year |
| Blend weights and reason | When the blend is on |
| Notes | The team's conclusions in their own words |

Snapshots are read-only and kept under the retention rules in 04. **Snapshot reminder.** The comparison shows a reminder to save a new snapshot when, since the latest snapshot, the current price has moved more than 20% from the snapshot's price or a new reference version has been saved in 15. The reminder goes to Editors and Owners with access to the company and can be dismissed until the next change.

Any two snapshots can be compared side by side, showing which inputs changed and how each result moved. Reports in 20 always use a snapshot, never the live view, so a report never changes after it is written.

## Rules and edge cases

| Situation | Rule |
|---|---|
| No methods available | The chart is empty, and the reasons for each method are listed |
| Only one method available | Shown with a note that the range rests on a single method |
| Price stale under 13 | The price line and every difference are labeled stale |
| Methods use different models or reference versions | Each row shows its own, and the comparison warns that they differ |
| Currency differences | All results are shown in the price currency, using the dated exchange rate in 13 |
| Input changes after a snapshot | The live view updates; snapshots never change |
| Low equals high for a method | Shown as a single mark |
| Blend on and a weighted method becomes n/m | Blend hidden until weights are set again |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 96 · Target prices | Each method's result and its percentage from the current price, and an overall figure | Seven methods with low, middle and high cases, a range chart, an overall range instead of a simple average, an optional weighted blend with stated weights, n/m reasons instead of blanks, and frozen snapshots. The "target price" wording is replaced with "scenario estimate". |

## Acceptance criteria

| ID | Criterion |
|---|---|
| V1 | Every method from 16 and 17 appears as a row with its model, reference version, scenario and input dates |
| V2 | Methods that are n/m or not set up are listed with their reasons and not drawn |
| V3 | The range chart shows each available method from low to high with a middle mark, and the current price as a line with its date |
| V4 | In the worked example the overall range is 30 to 55, with the methods at each end named |
| V5 | The blend is off by default, needs weights adding up to 100% and a reason, and shows them wherever it appears |
| V6 | Weights of 50%, 30% and 20% on 42, 45 and 40 give a blend of 42.50, 6.25% above a price of 40 |
| V7 | If a weighted method becomes n/m, the blend is hidden until weights are set again |
| V8 | Only Editors and Owners can turn on the blend and save snapshots |
| V9 | Snapshots freeze every input and result and cannot be edited |
| V10 | Two snapshots can be compared, showing changed inputs and moved results |
| V11 | Differences are labeled "difference from current price", and results are labeled as scenario estimates |
| V12 | When the highest middle result is more than twice the lowest, "Methods disagree widely" appears naming both methods, and Owners can change the limit |
| V13 | A price move above 20% or a new reference version since the latest snapshot shows a dismissible reminder to Editors and Owners |

## Open questions for related features

- 19 Dashboard: whether the range chart appears on the company dashboard.
- 20 Research reports: which snapshot a report uses, and how the blend is presented if it is on.
