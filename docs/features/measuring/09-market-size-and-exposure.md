# 09 | Market size and exposure

**Approved · Windows and macOS · Markets from [01](../workspace/01-company-workspace.md) · Products from [05](../business/05-company-and-leadership-profile.md) · Competitors from [08](../business/08-competition-and-strategy.md) · Evidence rules in [03](../workspace/03-sources-and-evidence.md)**

## Purpose

Answer three questions with numbers the team can trace: How big are the company's markets and how fast are they growing? How much of them does the company hold compared with competitors? Where does its revenue come from, by country, industry, product and currency? Every figure keeps its year, currency, scale and source, so estimates from different places are never silently mixed.

**Confirmed:** Market size is a dated estimate with a low-high range, source and year. Revenue mix by country, industry and product is recorded per fiscal year, with shares that cannot exceed 100%. World Bank country data (GDP per capita, population, population growth) is added as a free provider, with attribution. Currency exposure is estimated from the country revenue mix, plus notes on hedging. An Editor marks one reference estimate per market and year. Growth and share are calculated automatically whenever inputs are compatible.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced, an estimate, an assumption or calculated).

| Topic | Captures | Adapted from step |
|---|---|---|
| Market size | Size estimates for each market from 01 | 42 |
| Market growth | Growth rates for each market | 43 |
| Market share | Company and competitor shares of each market | 44 |
| Geographic exposure | Revenue mix by country or region, with country context | 45 |
| Industry exposure | Revenue mix by customer industry | 46 |
| Product revenue mix | Revenue mix by product from 05 | 47 |
| Currency exposure | Revenue by currency and hedging notes | 48 |

## Shared rules for numbers

These apply to every figure in this feature:

- **Units.** Every amount has a currency and scale, for example USD millions. Percentages are stored as percentages, never as amounts.
- **Periods.** Every figure has the year or fiscal year it describes, separate from when it was published (03).
- **No silent mixing.** The app never adds, averages or compares amounts with different currencies, scales, definitions or years without showing it. Conversion rules belong to 13-15; until then, mismatched figures are shown side by side with a **Not comparable** note.
- **Missing is not zero.** Unrecorded values show **Not recorded**.

## Market size

For each market defined in 01, the team records any number of estimates:

| Field | Notes |
|---|---|
| Year described | The year the size refers to, for example 2026 |
| Low and high | The range; both required. If the source gives one figure, low and high are equal. |
| Central value | Optional; must lie within the range |
| Currency and scale | For example USD billions |
| Definition | What the source counts, for example *"Global consumer smartwatch hardware sales, excluding services"* |
| Basis and source | Sourced, Estimate or Assumption under 03 |

**Example (illustrative):**

| Market | Year | Low | High | Central | Source |
|---|---|---|---|---|---|
| Wearables | 2026 | 52 | 61 | 56 | Industry report A · USD billions |
| Wearables | 2026 | 48 | 48 | — | Industry report B · USD billions · narrower definition |

Estimates with different definitions are listed together but labeled, so a teammate can see why they differ. An Editor or Owner marks one estimate per market and year as the **reference estimate**, which calculations and the dashboard use. Changing it is attributed under 01A and updates dependent calculations. If no reference is marked, nothing is calculated from that market and year, and the topic shows **Choose a reference estimate**.

## Market growth

For each market, any number of growth figures, each with a **start year**, **end year**, **rate** and basis. A rate over several years is a compound annual growth rate and is labeled as such. Forecast periods are labeled **Forecast**, past periods **Historical**.

**Calculated growth.** Automatically, whenever a market has reference estimates for two different years with the same definition, currency and scale, the app can calculate the compound annual growth rate:

growth = (later size ÷ earlier size)^(1 ÷ number of years) − 1

It uses central values, or range midpoints when no central value exists, and is labeled Calculated with both inputs linked. If the definitions, currencies or scales differ, or either size is zero or missing, no rate is calculated and the reason is shown.

## Market share

For each market and year, shares for the company and any competitors from 08:

| Field | Notes |
|---|---|
| Company or competitor | Linked to its profile |
| Share | A percentage, with basis and source |
| Measure | What share is based on: revenue, units or users. Shares with different measures are never combined. |

Within one market, year and measure, entered shares cannot total more than 100%. The remainder shows as **Other or unassigned**. Shares from different sources may be recorded, each labeled with its source.

If the company's revenue in the market and the reference market size use the same year, currency and scale, the app automatically shows a **calculated share** beside the entered one, labeled with its inputs, for comparison only.

## Revenue mix: geography, industry and product

Three topics share one structure: a breakdown of the company's revenue for a chosen **fiscal year**.

| Field | Notes |
|---|---|
| Fiscal year | Required; each year is a separate breakdown |
| Item | A country or reported region (geography), an industry (industry exposure), or a product from 05 (product mix) |
| Share or amount | A percentage, or an amount with currency and scale. If amounts are entered and the year's total revenue is known from 14, shares are calculated. |
| Basis and source | Company-reported segments are Sourced; team estimates are Estimates with an explanation |

**Totals.** Shares in one breakdown cannot total more than 100%; saving is refused with an explanation. The remainder shows as **Unassigned**.

**Regions and countries.** Companies often report regions, such as *Europe* or *Asia Pacific*, rather than countries. A breakdown can use countries, reported regions or both, but a country cannot also be counted within a region in the same breakdown. When a region is used, the teammate names the countries it covers, if known.

**Years over time.** Each topic shows a table and chart of the mix across recorded years, so shifts are visible. Years with different item lists are shown as recorded, never filled in.

**Industries.** The team maintains its own industry list, shared across companies, so the same names are used consistently. Each company can add industries to it.

**Notes.** Each topic has notes on current exposure and future opportunities, for example markets the company may enter.

## Country context

For each country in the geographic breakdown, the app shows context from the **World Bank** World Development Indicators:

| Indicator | World Bank code |
|---|---|
| GDP per capita (current US$) | NY.GDP.PCAP.CD |
| Population | SP.POP.TOTL |
| Population growth (annual %) | SP.POP.GROW |

Each value shows the **year it describes**, which may differ by country and indicator, and the retrieval date. Values are retrieved through the shared team service, like other providers in 03A, and refreshed on request.

**License and attribution.** World Bank datasets are licensed under [Creative Commons Attribution 4.0](https://data.worldbank.org/summary-terms-of-use), allowing commercial use with attribution, unless an indicator's metadata says otherwise. The app records the license per indicator and shows the attribution wherever the data appears, including exports. If an indicator's metadata states different terms, it is not used until an Owner reviews them under 03A.

Regions in a breakdown do not receive country context. The app does not combine country figures into regional totals.

## Currency exposure

**Estimated from the country mix.** For a chosen fiscal year, the app maps each country in the geographic breakdown to its main currency, for example euro for Germany and France, and adds up shares by currency. Regions and unmapped countries show as **Mixed or unknown currency**. The result is labeled **Estimated from country mix**, since revenue earned in a country may be billed in another currency.

**Example (illustrative):** United States 55%, Germany 12%, France 8%, Japan 10%, Europe (other) 15% → USD 55%, EUR 20%, JPY 10%, Mixed or unknown 15%. With USD as the reporting currency, at least 30% of revenue is in other currencies, and up to 45% if the mixed portion is too.

**Reported mix.** If the company discloses revenue by currency, the team records it directly, sourced, and it is shown instead of the estimate, with the estimate still visible for comparison.

**Notes.** Hedging policy and instruments, costs in other currencies, and past effects of currency moves, each with evidence.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| Market size low greater than high | Saving is refused. |
| Central value outside the range | Saving is refused. |
| Two size estimates with different definitions | Shown together, labeled; no growth is calculated between them. |
| Shares exceed 100% in one breakdown or market | Saving is refused with an explanation. |
| Country included both alone and in a region | Saving is refused, naming the overlap. |
| Market removed from 01 | Blocked while it has estimates, unless marked inactive. |
| Product discontinued in 05 | Stays in past years' mixes, labeled. |
| World Bank unavailable or indicator missing for a country | Shows Not available with the reason; nothing is filled in. |
| Country with more than one currency in use | Mapped to its main currency, with a note; the team can override. |
| Viewer | Read-only; can comment. |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 42 · Market size | Size of each of up to five markets, with comments | Any number of dated estimates per market, with ranges, definitions and sources. |
| 43 · Market growth | Growth of each market | Rates with periods; calculated growth when estimates are comparable. |
| 44 · Market share | Company and up to ten competitors in the primary market | Every market, every year, with a measure; competitors from 08. |
| 45 · Geographic exposure | Revenue by up to 20 countries; built-in country GDP and population table | Unlimited countries or regions per fiscal year. Country context comes from current World Bank data with years and attribution, instead of a static table of unknown date. |
| 46 · Vertical exposure | Revenue by up to 12 industries | Unlimited, per fiscal year, from a shared industry list. |
| 47 · Product exposure | Revenue by up to 5 products | All products from 05, per fiscal year. |
| 48 · FX exposure | Currency exposure notes | Estimated currency mix from the country breakdown, reported mix when disclosed, and hedging notes. |

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| M01 | Enter a market size of 52-61 USD billions for 2026 with a central value of 56. | Saved with year, range, central value, unit and source. |
| M02 | Enter a central value of 65 for a 52-61 range. | Saving is refused. |
| M03 | Reference estimates of 50 (2024) and 60.5 (2026), same definition and unit. | Calculated growth shows 10.0% per year, labeled Calculated with both inputs linked. |
| M04 | Same, but the 2026 estimate has a different definition. | No growth is calculated; the reason is shown. |
| M05 | Enter market shares of 40% and 35% for one market and year. | Other or unassigned shows 25%. |
| M06 | Enter a geographic breakdown totaling 104%. | Saving is refused with an explanation. |
| M07 | Enter Germany and Europe (including Germany) in one breakdown. | Saving is refused, naming the overlap. |
| M08 | Enter product amounts for a year whose total revenue is in 14. | Shares are calculated and labeled Calculated. |
| M09 | Show country context for Japan. | GDP per capita, population and population growth appear, each with its year, retrieval date and World Bank attribution. |
| M10 | World Bank returns no value for one indicator. | That indicator shows Not available; others display. |
| M11 | Reproduce the currency example. | USD 55%, EUR 20%, JPY 10%, Mixed or unknown 15%, labeled Estimated from country mix. |
| M12 | Record a reported currency mix. | The reported mix is shown, with the estimate available for comparison. |
| M13 | Export a report that includes country context. | The World Bank attribution is included. |
| M14 | A Viewer opens each topic. | All read-only; comments work. |
| M15 | A market has two 2026 estimates and none is marked as reference. | No growth or share is calculated from 2026; the topic shows Choose a reference estimate. |
| M16 | An Editor changes the reference estimate. | Calculated growth and share update immediately; the change is attributed. |

## Open questions for related features

- **12 · Operating trends:** Long-run numerical trends that complement market growth.
- **13-15 · Financial analysis:** Total revenue by year, currency conversion rules and segment revenue.
- **19 · Dashboard:** Market share, revenue mix and country context charts.
