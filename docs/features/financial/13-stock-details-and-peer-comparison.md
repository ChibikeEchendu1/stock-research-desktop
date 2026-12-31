# 13 | Stock details and peer comparison

**Approved · Windows and macOS · Competitors from** [**08**](../business/08-competition-and-strategy.md) **· Data providers in** [**03A**](../workspace/03a-financial-data-providers.md) **· Shares outstanding used by** [**11**](../measuring/11-ownership-and-workforce.md) **· Evidence rules in** [**03**](../workspace/03-sources-and-evidence.md)

## Purpose

Show the company's stock figures and compare its growth, margins and valuation multiples with a peer group. Every figure is dated, every ratio shows its inputs, and ratios that would be misleading (for example a price/earnings ratio on a loss) are shown as not meaningful instead of being calculated.

**Confirmed:** Price, shares outstanding, trading volume, dividend and annual figures are filled from the team's data provider where its terms allow, and teammates can override any value with a source. The peer group is the competitors from 08 plus extra peers the team adds, and each peer can be included or excluded per comparison. Peer summaries show the median and the average, with the median as the headline. Multiples are price/earnings, PEG, price/sales, enterprise value/sales, enterprise value/EBITDA, price/book and dividend yield. Prices older than 7 days are labeled stale (Owner-adjustable). Multiples use the latest completed fiscal year, with a last-twelve-months option where quarterly data exists.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced, an estimate, an assumption or calculated). The shared rules for units, periods and missing values in 09 apply here too.

| Topic | Captures | Adapted from step |
|---|---|---|
| Stock details | Price, shares, market value, trading volume, beta and dividend for the company and each peer | 72 |
| Peer revenue growth | Latest annual revenue growth per peer | 74 |
| Peer earnings growth | Latest annual earnings-per-share growth per peer | 75 |
| Peer gross margin | Gross margin per peer | 76 |
| Peer operating margin | Operating margin per peer | 77 |
| Peer valuation | Valuation multiples per peer and for the group | 78 |

## Stock details

Stock figures belong to each company's library profile, so a peer that is also researched in its own right shares the same figures. For each company and share class:

| Field | Notes |
|---|---|
| Ticker and exchange | From the profile in 01 |
| Price | With currency and "as of" date |
| Shares outstanding | With "as of" date; per class when the company has several |
| Average daily volume | With the averaging period, for example 30 or 90 days |
| Beta | With the source's method when stated (index and period); entered or from the provider, not calculated by the app |
| Annual dividend per share | With currency and date |
| Total debt, cash, preferred equity and minority interest | From the latest balance sheet, for enterprise value |
| Book value (shareholders' equity) | From the latest balance sheet |

**Calculated**

| Figure | Formula |
|---|---|
| Market value | Price × shares outstanding, summed across share classes |
| Daily dollar volume | Average daily volume × price |
| Dividend yield | Annual dividend per share ÷ price |
| Enterprise value | Market value + total debt + preferred equity + minority interest − cash |

> Example: a $50 price and 2 billion shares give a market value of $100 billion. 10 million shares a day is $500 million in daily dollar volume. A $1.00 dividend is a 2.00% yield. With $20 billion of debt and $15 billion of cash, enterprise value is $105 billion.

**Provider data and overrides.** Where the provider's terms allow (03A), the app fills these fields and labels them with the provider and retrieval time. A teammate can override any value with a source; the override is attributed under 01A, and the provider value stays visible beside it. Where terms allow caching but not saving, values are refreshed rather than stored, as decided in 03A.

## Annual figures

For the company and each peer, per fiscal year:

| Field | Notes |
|---|---|
| Fiscal year end | Peers often end their years in different months, so each is shown |
| Revenue | |
| Gross profit | Optional; some industries, such as banks, do not report it |
| Operating income | |
| EBITDA | As reported or entered; the app does not derive it silently |
| Diluted earnings per share | |
| Reporting currency | |

These come from the provider or SEC filings where available, or are entered by hand. The same figures are used by 14 and 15 so they are not entered twice.

## Growth and margins

| Figure | Formula |
|---|---|
| Revenue growth | Latest revenue ÷ prior-year revenue − 1 |
| Earnings growth | Latest EPS ÷ prior-year EPS − 1 |
| Gross margin | Gross profit ÷ revenue |
| Operating margin | Operating income ÷ revenue |

> Example: EPS rising from $2.00 to $2.50 is 25% growth. Revenue of $50 billion with $20 billion of gross profit and $12 billion of operating income gives margins of 40% and 24%.

Growth is not calculated when the prior-year value is zero or negative, because the percentage would be meaningless. Instead the app shows a label such as "Loss to profit", "Loss narrowed" or "Loss widened".

## Valuation multiples

| Multiple | Formula | Not meaningful when |
|---|---|---|
| Price/earnings | Price ÷ diluted EPS | EPS is zero or negative |
| PEG | Price/earnings ÷ EPS growth in percent | Price/earnings is not meaningful, or growth is zero, negative or not calculated |
| Price/sales | Market value ÷ revenue | Revenue is zero |
| Enterprise value/sales | Enterprise value ÷ revenue | Revenue is zero |
| Enterprise value/EBITDA | Enterprise value ÷ EBITDA | EBITDA is zero or negative |
| Price/book | Market value ÷ shareholders' equity | Equity is zero or negative |
| Dividend yield | Annual dividend ÷ price | Never; zero when no dividend |

> Example, using the figures above: price/earnings 20.0×, PEG 20 ÷ 25 = 0.80, price/sales 2.0×, enterprise value/sales 2.1×, enterprise value/EBITDA 10.0× on $10.5 billion EBITDA, and price/book 2.5× on $40 billion of equity.

A not-meaningful result is shown as "n/m" with the reason, and is never treated as zero. **Period basis.** Multiples use the latest completed fiscal year by default, and the period is shown beside each one. A comparison can switch to the last twelve months, which adds up the four most recent quarters for revenue, operating income, EBITDA and EPS. A company or peer without four consecutive quarters stays on its latest fiscal year and is labeled so. Balance-sheet figures always come from the latest balance sheet.

## Peer group

The peer group starts with the competitors linked in 08. Editors and Owners can add other library companies as extra peers, for example a company in a similar business that is not a direct competitor. In each comparison, any peer can be switched on or off without removing it from the group, and the setting is saved with the comparison.

Peers that are not publicly traded stay in the group for growth and margins, but have no stock figures or multiples.

## Peer summary

For each figure, the comparison table lists the company and every included peer, then shows:

- **Median** (the headline figure) and **average** of the included peers;
- how many peers contributed, and which were left out as not meaningful or missing;
- the company's position against the median, as above or below and by how much.

> Example: peer price/earnings ratios of 12, 15, 18, 22 and 80 have a median of 18 and an average of 29.4. The single high value pulls the average up, which is why the median is the headline.

The company itself is never included in its own peer median or average.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Price older than the freshness limit | Shown with a "stale" label; the limit is 7 days by default and Owners can change it for the team |
| Several share classes | Market value sums all classes; price-based ratios use the class the team marks as primary |
| Stock trades in a different currency from the financial statements (for example a foreign company's U.S. shares) | Price-based ratios convert using a dated exchange rate shown beside the ratio; depositary share ratios are applied when recorded |
| Fiscal years end in different months | Compared as each company's latest completed fiscal year, with the year end shown |
| Peer has no gross profit line | Gross margin is shown as not applicable and left out of the median |
| Fewer than three peers contribute | The median and average are shown with a "small group" label |
| Provider value and override differ | The override is used; both are visible |
| Peer is private | Included for growth and margins only |
| Negative or zero inputs | Handled as in the "Not meaningful when" column, never as zero |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 72 · Stock details | Ticker, price, shares, market value, volume, dollar volume, beta, dividend and yield for the company and up to ten competitors | Dated figures on each company's profile, filled from the provider where terms allow, with enterprise value added and any number of peers. |
| 74 · Competition revenue growth | Latest and prior revenue, growth, and a peer average | Growth not calculated from a zero or negative base; median headline beside the average. |
| 75 · Competition EPS growth | Latest and prior EPS, growth, and a peer average | Loss-aware labels instead of misleading percentages. |
| 76 · Competition gross margin | Gross margin per competitor and the average | Not-applicable handling for industries without gross profit. |
| 77 · Competition operating margin | Operating margin per competitor and the average | Same peer summary as the other figures. |
| 78 · Competition valuation | Price/earnings, PEG and price/revenue per competitor and averages | Adds enterprise value/sales, enterprise value/EBITDA, price/book and dividend yield, with stated not-meaningful rules. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| Q1 | Every stock figure shows its date and source, and provider values show provider and retrieval time |
| Q2 | A teammate override with a source replaces the provider value in calculations while both stay visible |
| Q3 | A $50 price and 2 billion shares show a market value of $100 billion; a $1.00 dividend shows a 2.00% yield |
| Q4 | Enterprise value of $100 billion market value, $20 billion debt and $15 billion cash shows $105 billion |
| Q5 | EPS from $2.00 to $2.50 shows 25% growth and, at a $50 price, price/earnings 20.0× and PEG 0.80 |
| Q6 | Growth from a zero or negative base is not calculated and shows a loss-aware label |
| Q7 | Each multiple shows "n/m" with a reason under its not-meaningful rule, and n/m values are left out of peer summaries |
| Q8 | The peer group includes competitors from 08 and extra peers added by Editors and Owners |
| Q9 | Each peer can be included or excluded per comparison without leaving the group |
| Q10 | Peer price/earnings of 12, 15, 18, 22 and 80 show a median of 18 and an average of 29.4, with the median as the headline |
| Q11 | The peer summary states how many peers contributed and which were left out |
| Q12 | The company is never included in its own peer median or average |
| Q13 | Private peers appear in growth and margin comparisons only |
| Q14 | Ratios on a stock trading in a different currency use a dated exchange rate shown beside them |
| Q15 | A price older than 7 days is labeled stale, and Owners can change the limit |
| Q16 | Switching a comparison to the last twelve months sums the four latest quarters, and a company without four consecutive quarters is labeled as using its fiscal year |

## Open questions for related features

- 14 Financial history: uses the same annual figures and adds quarterly history.
- 16 Earnings and revenue valuations: may start from the peer median multiples.
- 18 Valuation comparison: uses the dated price here as its reference price.
- 03A Data providers: which fields the chosen provider's free tier and terms actually allow.
