# 03A | Financial data providers

**Approved · Windows and macOS · Builds on [01](01-company-workspace.md), [01A](01a-team-collaboration.md) and [03](03-sources-and-evidence.md)**

## Purpose

Let teammates find companies by name or ticker and bring in profiles, listings, financial statements, daily prices and regulatory filings without retyping them. Every imported value must say where it came from, when, and what the team's license allows. A provider can be replaced later without changing the research.

**Confirmed:** Global coverage, starting with the U.S. Free tiers first, with a clear upgrade path. Internal team use now; the app may be sold or distributed later. Data needed: company search, profiles and listings, annual and quarterly statements, daily and historical prices, and regulatory filings. Not in scope: real-time or intraday prices, analyst estimates, ownership data and economic statistics.

## What the research found

Checked **30 December 2026** against official provider pages. Prices are USD per month and change often. Re-check every price and term, and get written confirmation of rights, before choosing a provider.

| Provider | Useful for | Free tier | Team and distribution path |
|---|---|---|---|
| [SEC EDGAR](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) | U.S. filings, including foreign issuers filing in the U.S.; reported XBRL financial facts | Free. Up to [10 requests per second](https://www.sec.gov/about/developer-resources) with an identifying User-Agent | No paid tier. U.S. only; facts are not ready-made comparable statements |
| [OpenFIGI](https://www.openfigi.com/api/documentation) | Global identifier mapping: name, ticker, exchange, share class | Free, rate-limited; free key raises limits | [Terms](https://www.openfigi.com/docs/terms-of-service) allow commercial use and redistribution of FIGI identifiers |
| [Twelve Data](https://twelvedata.com/pricing) | Global profiles, daily prices and statements (74 markets on Pro) | Evaluation only, not commercial | Pro **$99** for internal use; [Venture **$149**](https://twelvedata.com/pricing-business) adds external display, subject to exchange licensing |
| [EODHD](https://eodhd.com/commercial-pricing) | Global daily prices and fundamentals (60+ exchanges) | 20 calls/day, one year of prices | **$499** internal company plan; external use needs separate commercial terms |
| [Tiingo](https://www.tiingo.com/about/pricing) | Historical prices; fundamentals as an add-on | Limited free account | **$50** internal commercial, plus quoted fundamentals |
| [Finnhub](https://finnhub.io/pricing) | Global fundamentals, profiles, prices and filings | Personal use only | Commercial and redistribution [by quote](https://api.finnhub.io/pricing-startups-and-enterprise) |
| [Financial Modeling Prep](https://site.financialmodelingprep.com/pricing-plans) | Profiles, fundamentals and prices; coverage varies by plan | Personal, 250 calls/day | Display or redistribution needs a separate agreement; team price not published |
| [Alpha Vantage](https://www.alphavantage.co/premium/) | Search, daily prices, overview and statements | Personal, 25 calls/day | [Terms](https://www.alphavantage.co/terms_of_service/) personal unless agreed in writing |
| [Massive](https://massive.com/business) (formerly Polygon.io) | Mainly U.S. prices and reference data; financials separate | Individual plan | Business pricing by plan; global equities not verified |
| Nasdaq Data Link | Individual datasets, such as listing changes | Varies by dataset | Licensed and priced per dataset |
| Yahoo Finance | Not usable | No official public API verified | [Terms](https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html) prohibit scraping and commercial reuse without permission |

LSEG, FactSet, S&P Global Market Intelligence and Bloomberg are enterprise options for later evaluation.

**Licensing implications.** A personal free tier cannot be used to build team research. Internal team use, displaying data to outside users and passing data on to others are separate rights. Exchange fees and delay notices may apply on top of the provider subscription, even for end-of-day data, depending on the exchange and dataset ([Nasdaq display policy](https://www.nasdaqtrader.com/content/AdministrationSupport/Policy/DISPLAYREQUIREMENTSPOLICY.pdf)). Seat limits, caching periods and attribution requirements were not verified and must come from the actual contract.

## How it works

### Connectors

Each provider has a **connector** that translates its responses into the app's own records: company, listing, statement line, price bar and filing. Research never depends on a provider's field names, so a provider can be added, replaced or turned off without rewriting topics.

Each connector declares its **entitlements**, which an Owner confirms against the contract:

| Entitlement | Example |
|---|---|
| Data types and markets covered | Daily prices for 74 markets; no filings |
| Permitted use | Evaluation, personal, internal team, external display, redistribution |
| Storage | May cache for N days, store indefinitely or not store |
| Attribution | Required wording, logo or link, delay notice |
| Limits | Requests per minute and per day; history depth |
| Seats | Number of named users, if limited |

The app refuses any action the recorded entitlements do not allow. For example, it will not export a provider's prices in a report if external display is not permitted.

### Searching

The workspace search from 01 sends only the typed name or ticker to the enabled lookup connectors, never notes or other research. Results are combined per listing, with each provider named. When two providers disagree on name, exchange or currency, both are shown rather than merged.

### Importing data

1. **Choose what to import.** From a company with a confirmed listing, select **Import**, choose the data type and periods, and see which provider will supply each.
2. **Preview.** See the values, period, units, currency, scale (for example millions) and provider before anything is saved. Values that differ from existing team data are highlighted.
3. **Save.** If the provider's terms allow storage, imported values are saved as a research revision under 01A, attributed to the teammate and the connector. Each value is **Sourced**, citing a provider source with the dataset, provider identifier and retrieval time, as defined in 03.
4. **Refresh later.** **Check for updates** compares the latest provider data with what the team saved. Changes, such as a restated quarter, appear for review. Nothing is overwritten automatically.

### Freshness

Each imported value shows its retrieval time. Prices show the trading date and **End of day** or **Delayed**, as the provider states. A configurable age per data type, for example one trading day for prices, marks older data **Stale**. Stale data stays visible and usable, labeled.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| Provider down, rate-limited or credentials rejected | Show which provider failed and why, retry later with backoff, keep existing data, and never substitute zero or an empty value. |
| Provider returns no data for a period | Record it as missing, not zero. |
| Two providers disagree | Keep the team's saved value; show both with their sources for review. |
| Restated or corrected figures | Show as an update for review; keep the original in history. |
| Currency or scale differs | Store the provider's currency and scale. Never convert or relabel silently. Conversion rules belong to 13-15. |
| Stock split or ticker change | Keep the listing's identity; record the provider's split and symbol history when supplied. Adjusted versus unadjusted prices are always labeled. |
| Entitlement does not cover a market or use | Show the feature as unavailable for that provider, with the reason. |
| Provider turned off or contract ends | Existing imported values follow the stored-data terms recorded for that provider. If they must be deleted, warn the Owner, list affected values and mark them **Source removed** in history. |
| Teammate lacks company access | No import, refresh or provider results tied to that company's research. |
| SEC fair-access rules | Identify the app as the User-Agent, stay under the published request rate and cache filings rather than refetching. |

**Credentials.** Provider keys live only in the shared team service and are never stored in research, comments, exports, logs or on teammates' computers. Only Owners can add, replace or remove them. Each teammate's own sign-in to the team service, on the desktop, uses the operating system's credential store: Keychain on macOS and Credential Manager on Windows.

## Workbook adaptation

The workbook relied on manual entry and links to finance websites (steps 41, 71 and 72). It had no automated data feed. Direct provider import is a new capability requested for this app. Its values flow into the topics defined in 09-15, and its links to official filings complement the starter directory in 03.

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| P01 | Search a ticker listed on two exchanges with two connectors enabled. | Each listing appears once with its exchange and the provider(s) that returned it. No research is sent to providers. |
| P02 | Import two years of annual income statements. | Preview shows period, currency, scale and provider. After saving, each value is Sourced and cites the provider and retrieval time. |
| P03 | A provider returns a restated quarter. | **Check for updates** shows the old and new values for review; nothing changes until accepted. |
| P04 | A provider times out during import. | The error names the provider. No partial or zero values are saved. A retry is possible. |
| P05 | An Owner records that a provider allows internal use only, then a teammate exports a report. | Values from that provider are excluded or the export is blocked, with an explanation. |
| P06 | Price data passes its freshness limit. | Values remain visible and are labeled Stale with their retrieval time. |
| P07 | Two providers give different revenue for the same period. | The saved team value remains; both provider values are shown with sources. |
| P08 | Search an SEC filing and fetch a company's facts repeatedly. | Requests identify the app and stay within the SEC's published rate; cached data is reused. |
| P09 | Inspect exports, logs and history after using a provider. | No provider key appears in any of them. |
| P10 | Turn off a provider whose terms require deleting stored data. | The Owner sees affected values before confirming; they are removed and marked in history. |
| P11 | Import from a provider whose terms allow caching but not storage. | Values appear labeled **Cached, not saved**, are not added to research history, and are fetched again after the permitted period. |
| P12 | Inspect a teammate's computer after using any provider. | No provider key is present; all provider calls went through the team service. |

## Decisions

1. **Starting providers.** Build connectors for **SEC EDGAR** (U.S. filings and reported facts) and **OpenFIGI** (identity and search) first; both are free and allow team use. **Twelve Data** and **EODHD** are shortlisted for global profiles, statements and prices. Choose one after confirming current pricing, seats, storage, attribution and distribution rights in writing.
2. **Where provider keys live.** A **shared team service** holds the team's provider keys and makes all provider calls. Keys never reach teammates' computers. The service enforces entitlements and rate limits once for the whole team, and only sends providers the search terms or identifiers a request needs.
3. **Storing provider data.** Save imported values in team research only when the provider's recorded terms allow it. Otherwise cache them for the permitted period, label them **Cached, not saved**, and fetch again when the cache expires.

## Open questions for related features

- **03B · AI research chat:** May provider data be sent to an AI service, given each provider's terms?
- **04 · Data protection:** Cache encryption, retention and deletion when a contract ends.
- **13-15 · Financial analysis:** Currency conversion, statement normalization and adjusted prices.
- **19-20 · Dashboard and reports:** Attribution and delay notices on screens and exports.
