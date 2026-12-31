# 10 | Unit economics and customers

**Approved · Windows and macOS · Products from [05](../business/05-company-and-leadership-profile.md) · Suppliers and commodities from [06](../business/06-operations-and-supply-chain.md) · Revenue mix from [09](09-market-size-and-exposure.md) · Evidence rules in [03](../workspace/03-sources-and-evidence.md)**

## Purpose

Show how the company makes money one unit and one customer at a time: what it charges, how much it sells, what each unit costs in materials, how it manages stock, what government support it receives, how much a customer is worth over time, and how dependent it is on its largest customers. Every calculation shows its inputs and refuses to run on incompatible figures.

**Confirmed:** Price and volume are recorded per product and period, with a check against reported revenue. Bill of materials is cost per unit per product, with components linked to suppliers, and a per-unit margin when price is known. A built-in lifetime value calculator shows its inputs, alongside notes. Customer concentration lists the largest customers with revenue shares and shows the top customer's share and the top five combined. The revenue check flags differences above 5%, adjustable by Owners. Lifetime value uses a 10-year horizon by default.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced, an estimate, an assumption or calculated). The shared rules for units, periods and missing values in 09 apply here too.

| Topic | Captures | Adapted from step |
|---|---|---|
| Price and volume | Average selling price and units sold per product and period | 49 |
| Bill of materials | Input cost per unit per product, and per-unit margin | 50 |
| Inventory | How the company builds and holds stock | 51 |
| Government incentives | Tax breaks, subsidies and other support | 52 |
| Customer lifetime value | Value of a typical customer over time | 53 |
| Customer concentration | Largest customers and their shares of revenue | 54 |

## Price and volume

For each product from 05 and each period (fiscal year or quarter):

| Field | Notes |
|---|---|
| Average selling price | Amount per unit, with currency |
| Volume | Units sold, with the unit name, for example devices, subscriptions or tonnes |
| Basis and source | Under 03. Prices are often estimates; label them as such. |

**Implied revenue.** When both are recorded, the app shows **implied revenue** = price × volume, labeled Calculated.

**Check against reported revenue.** If 09 or 14 has the product's revenue for the same period and currency, the app compares them and shows the difference as a percentage of reported revenue:

difference = (implied revenue − reported revenue) ÷ reported revenue

A difference larger than the team's tolerance, **5%** by default and adjustable by Owners, shows **Does not reconcile**, with both figures and their sources. It never changes either figure. If currencies differ or reported revenue is missing or zero, the check shows **Not checked** with the reason.

**Example (illustrative):** price 250 USD, volume 2.0 million units → implied revenue 500 USD millions. Reported product revenue 520 USD millions → difference −3.8%.

A chart shows price and volume over time for each product.

## Bill of materials

For each product and period, a list of inputs:

| Field | Notes |
|---|---|
| Input | Name, optionally linked to a supplier or commodity from 06 |
| Quantity per unit | Default 1 |
| Cost per input unit | Amount with currency |
| Other inputs | One line for all remaining materials, if known |

**Cost per unit** = sum of (quantity × cost) for each input, plus other inputs, labeled Calculated. All inputs must share one currency; otherwise the total shows **Not comparable** until fixed.

**Per-unit margin.** When the product has an average selling price for the same period and currency:

- **Materials margin per unit** = price − cost per unit
- **Materials margin %** = (price − cost per unit) ÷ price

Both are labeled Calculated. This is a *materials* margin: it excludes labor, manufacturing overhead and other costs unless the team adds them as inputs, so it is not the reported gross margin. If price is missing or zero, the margin shows **Not available**.

**Example (illustrative):** inputs 60 + 35 + 15 USD, other inputs 20 USD → cost per unit 130 USD. Price 250 USD → materials margin 120 USD, or 48%.

Inputs linked to a supplier or commodity show its dependency level from 06. A product can be marked Not applicable, for example a service, with a reason.

## Inventory

The company's approach for each product or overall: **Built to order**, **Built to stock**, **Mixed**, **Not applicable** or **Unknown**, with notes on stock levels, obsolescence risk and seasonality. Inventory figures such as inventory days belong to 14 and can be cited here.

## Government incentives

A list of support the company receives or relies on:

| Field | Notes |
|---|---|
| Type | Corporate tax break, payroll tax break, subsidy, grant, low-cost loan, procurement preference or other |
| Jurisdiction | Country or region |
| Amount and period | If known, sourced or labeled |
| Expiry | Date or Unknown |
| Notes | Conditions and how dependent the company is on it |

An incentive with an expiry date can be linked to a catalyst (05) or a risk (07). Incentives past their expiry show **Expired**.

## Customer lifetime value

A calculator with every input visible and attributed:

| Input | Meaning |
|---|---|
| Revenue per customer per year | Amount with currency |
| Gross margin % | Share of that revenue kept after direct costs |
| Annual retention rate | Share of customers who stay each year, from 0% up to but not including 100% |
| Discount rate | Annual rate reflecting the time value of money |
| Acquisition cost per customer | Optional |
| Horizon | Number of years counted; **10 by default**. A teammate can change it or remove it to count all future years. |

**Method.** Annual gross profit per customer is G = revenue per customer × gross margin. Profit is assumed to arrive at the end of each year, and a customer who stays one year stays the next with probability equal to the retention rate r. With discount rate d:

- Without a horizon: **lifetime value = G ÷ (1 + d − r)**
- With a horizon of N years: **lifetime value = G ÷ (1 + d − r) × (1 − (r ÷ (1 + d))^N)**

If an acquisition cost is entered, the app also shows **lifetime value − acquisition cost** and **lifetime value ÷ acquisition cost**.

**Example (illustrative):** revenue 200 USD, gross margin 40% → G = 80 USD. Retention 80%, discount rate 10%.

- Default 10-year horizon: 266.67 × (1 − (0.8 ÷ 1.1)^10) = **255.63 USD**. With acquisition cost 100 USD → value after acquisition 155.63 USD; ratio 2.56.
- Horizon removed: 80 ÷ (1 + 0.10 − 0.80) = **266.67 USD**.

The result always states the horizon used.

**Validity.** The calculator refuses to produce a result, and says why, if any required input is missing, retention is below 0% or at least 100%, the discount rate is −100% or lower, or 1 + d − r is zero or negative. A ratio is not shown if acquisition cost is zero.

The result is labeled Calculated with links to all inputs. Because inputs are usually estimates, it carries their basis as 03 requires. Teammates can record several scenarios, for example by customer segment, each named. Notes explain the reasoning and any company-reported figure, which is recorded separately as Sourced and never overwritten by the calculator.

## Customer concentration

For each fiscal year, a list of the largest customers:

| Field | Notes |
|---|---|
| Customer | Name, linked to a company profile if one exists. Filings sometimes describe customers without naming them; enter **Unnamed customer A** and so on. |
| Share of revenue | Percentage, sourced or labeled |
| Notes | Contract terms, relationship length, risks |

Shares in one year cannot total more than 100%. The topic shows:

- **Largest customer share**
- **Top five combined**: the sum of the five largest recorded shares. If fewer than five are recorded, it shows **Top N recorded**, so a short list is not mistaken for a complete one.

**Example (illustrative):** 22%, 11%, 6%, 4%, 3% and 2% → largest customer 22%, top five combined 46%.

Shares are compared across years on a chart. Concentration can be cited in buyer power (Five Forces in 08), and a high dependency can be recorded as a risk in 07.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| Price or volume missing | Implied revenue is Not available; nothing is assumed. |
| Price and reported revenue in different currencies | Revenue check shows Not checked. |
| Bill of materials inputs in different currencies | Cost per unit shows Not comparable. |
| Price is zero | Margin % shows Not available. |
| Lifetime value inputs invalid | No result; the reason is shown. |
| Customer shares exceed 100% in a year | Saving is refused with an explanation. |
| Fewer than five customers recorded | Shows Top N recorded. |
| Product discontinued in 05 | Past periods remain, labeled. |
| Supplier marked Former in 06 | Existing bill of materials links remain, labeled. |
| Viewer | Read-only; can comment. |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 49 · Price and volume | Price and volume commentary and multi-year histories | Per product and period, with implied revenue and a reconciliation check. |
| 50 · Bill of materials | Up to ten inputs and an other-inputs cost per unit | Unlimited inputs per product and period, linked to suppliers and commodities, with a labeled materials margin. |
| 51 · Inventory | Build-before or build-after-order practices | Structured approach per product plus notes. |
| 52 · Government support | Tax breaks, subsidies and other programs | A list with type, jurisdiction, amount and expiry. |
| 53 · Lifetime value | A value and explanation of how it was calculated | A transparent calculator with a stated method and validity checks, alongside notes. |
| 54 · Customer concentration | Up to five largest customers and their shares | Per fiscal year, unlimited, with largest and top-five measures. The workbook's mismatched question numbering for this step is not carried over. |

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| U01 | Enter price 250 USD and volume 2.0 million for a product and year. | Implied revenue shows 500 USD millions, labeled Calculated. |
| U02 | Reported product revenue is 520 USD millions. | Difference shows −3.8%, with both sources. |
| U03 | Reported revenue is in EUR. | The check shows Not checked with the reason. |
| U04 | Enter inputs 60, 35 and 15 plus other inputs 20, and price 250, all USD. | Cost per unit 130; materials margin 120 and 48%, labeled as a materials margin. |
| U05 | One input is in EUR. | Cost per unit shows Not comparable. |
| U06 | Lifetime value inputs: revenue 200, margin 40%, retention 80%, discount 10%, default horizon. | Result 255.63 over 10 years, with every input and the horizon shown. |
| U07 | Add acquisition cost 100. | Value after acquisition 155.63; ratio 2.56. |
| U08 | Set retention to 100%, or to 115% with discount 10%. | No result; the reason is shown. |
| U09 | Change the U06 horizon to 5 years, then remove it. | Results 212.41, then 266.67, each stating the horizon used. |
| U15 | An Owner changes the revenue check tolerance to 2%. | The U02 product (−3.8%) shows Does not reconcile; the change is recorded. |
| U10 | Enter customers at 22, 11, 6, 4, 3 and 2%. | Largest 22%; top five combined 46%. |
| U11 | Enter only three customers. | Shows Top 3 recorded. |
| U12 | Enter customer shares totaling 105% for one year. | Saving is refused. |
| U13 | An incentive's expiry date passes. | It shows Expired. |
| U14 | A Viewer opens each topic. | All read-only; comments work. |

## Open questions for related features

- **11 · Ownership and workforce:** Employee numbers that may feed productivity measures.
- **14 · Financial history:** Reported gross margin, inventory days and product revenue for checks.
- **19 · Dashboard:** Price and volume, materials margin and customer concentration charts.
