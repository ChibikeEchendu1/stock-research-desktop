# 20 | Research reports

**Approved · Windows and macOS · Valuation snapshots from** [**18**](../financial/18-valuation-comparison.md) **· Dashboard charts from** [**19**](19-research-dashboard-and-chart-notes.md) **· Sources from** [**03**](../workspace/03-sources-and-evidence.md) **· Provider terms in** [**03A**](../workspace/03a-financial-data-providers.md) **· AI rules in** [**03B**](../workspace/03b-ai-research-chat.md) **· Roles in** [**01A**](../workspace/01a-team-collaboration.md)

## Purpose

Turn a company's research into a dated report the team can review, publish and share: a one-page executive summary and, when needed, a detailed report with the sections the team chooses. Every figure in a report keeps its evidence label and source, every assumption is listed, and the report states its limitations. Reports present research and scenario estimates; they never contain price targets, ratings or recommendations.

**Confirmed:** Reports can be viewed in the app and exported as PDF and Word (.docx). There is an executive summary and a detailed report whose sections the team picks. Reports move through Draft, In review and Published; Owners publish, and published reports are dated and read-only. The AI may draft summary text on request, labeled as an AI draft until a teammate edits and accepts it. Published sections drafted with AI keep an "AI-assisted" note. Editors and Owners can export drafts, watermarked "Draft, not reviewed".

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03.

| Topic | Captures | Adapted from step |
|---|---|---|
| Executive summary | A one-page dated summary of the company's research | 5 |
| Detailed report | A longer report with chosen sections, sources, assumptions and limitations | 6 |

## Executive summary

| Section | Content | From |
|---|---|---|
| Header | Company, ticker, report date, version, authors, and the valuation snapshot used | 01, 18 |
| Stock facts | Price with its date, market value, 52-week high and low, dividend yield, beta | 13, 19 |
| Guidance | The company's latest guidance and its track record label | 14 |
| Business | Main products, drivers and catalysts, production and sales channels, main competitors | 05, 06, 08 |
| Leadership | Chief executive and chief financial officer, with the team's notes | 05 |
| Financials | Latest revenue and earnings growth and margins, beside peer medians | 13, 14 |
| Markets | Reference market size and growth for the main markets | 09 |
| Top risks | The five risks with the highest severity, then likelihood | 07 |
| Open flags | Open and confirmed red flags | 14 |
| Valuation | The range chart and table from the snapshot, the blend with its weights and reason if on, and peer multiples | 13, 18 |
| Team conclusions | Short written conclusions on the business and on the valuation | Written for the report |
| Statement | The standard statement below | Fixed |

Figures come from the valuation snapshot and the data as of the report date, so a report never changes after it is published. A section with no data shows "Not researched" rather than "N/A" or a blank.

## Detailed report

The team picks sections from any research feature (05 to 19), in the order the features appear, and can reorder them. For each section the report includes that feature's figures, tables, charts and notes. It always ends with:

- **Sources.** Numbered citations for every sourced figure (03), referenced in the text.
- **Assumptions.** Every figure labeled Estimate or Assumption, with who set it and why.
- **Limitations.** Topics not started or marked Not applicable (02), not-meaningful results and their reasons, stale prices, methods not set up, and provider data left out because of its terms.

## Writing and review

| Status | Who | What happens |
|---|---|---|
| Draft | Editors and Owners | Choose the report type and sections, pick a valuation snapshot, and write the conclusions |
| In review | Editors and Owners; Viewers can comment | Comments follow 01A; the report can return to Draft |
| Published | Owners publish | The report is dated, given a version number and frozen; nobody can edit it |

A published report can be revised only by starting a new version, which begins as a Draft copy and is published as the next version. Earlier versions stay readable. Viewers can read published reports of companies they have access to. Reports follow the retention and export rules in 04.

A report cannot be published while it has no valuation snapshot, while any AI draft is unaccepted, or while its conclusions are empty.

## AI drafting

On request, the AI chat (03B) can draft the team conclusions or a section summary from the report's own content, under the existing AI rules: it cites the research it used, it does not recommend buying or selling, and it uses only data the provider terms allow. A draft is shown as "AI draft" until a teammate edits it and accepts it; acceptance is recorded in history with the teammate's name. After acceptance, the section keeps a small "AI-assisted" note in the app, in published reports and in exports.

## Export

- **PDF** for reading and sharing, with charts as images and page numbers.
- **Word (.docx)** with real headings and tables, so teams can add their own formatting.
- Exported files carry the report date, version, status and the statement on every page footer.
- Provider data is included only where its terms allow redistribution in exported files (03A); otherwise the figure is replaced by a note saying it was left out and why, and the limitation is listed.
- Editors and Owners can also export a Draft or In review report; every page carries a "Draft, not reviewed" watermark, and the footer shows its status.
- The app creates files; it does not email or post them.

## Standard statement

Every report and exported file includes, and no one can remove:

> This report presents research and scenario estimates prepared by the named authors. It is not investment advice, a recommendation, or an offer to buy or sell any security. Figures labeled Estimate or Assumption reflect the authors' assumptions, which may be wrong.

## Rules and edge cases

| Situation | Rule |
|---|---|
| Snapshot older than the latest reference version or a 20% price move | The report shows the snapshot date and notes that newer data exists |
| Company not publicly traded | Stock facts and the price line are left out and listed as limitations |
| Section chosen but empty | Included with "Not researched" |
| Author loses access to the company | Published reports keep their name; drafts stay with the company |
| Provider terms change after publishing | Published files are not altered; new exports follow the current terms |
| Viewer requests export | Allowed for published reports only, under the export rules in 04 |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 5 · Executive summary report | A dated one-page summary of stock data, guidance, competitors, drivers, management, financials, markets, risks, valuation and the author's bottom lines | Built from a frozen valuation snapshot, with a range instead of a single "Price Target", a review and publish workflow, and a fixed statement. The technical bottom line and personal contact details are not included. |
| 6 · Detailed report | An external Word report fed by the workbook (not inspected) | An original detailed report with chosen sections, numbered sources, assumptions and limitations, exported as PDF or Word. |

## Acceptance criteria

| ID | Criterion |
|---|---|
| J1 | The executive summary includes every section in the table, and empty sections show "Not researched" |
| J2 | Every report uses a named valuation snapshot, and its figures do not change after publishing |
| J3 | The detailed report includes chosen sections in order and always ends with sources, assumptions and limitations |
| J4 | Reports move through Draft, In review and Published, and only Owners can publish |
| J5 | Published reports are dated, versioned and read-only; revising starts a new version and keeps earlier ones |
| J6 | A report cannot be published without a snapshot, with unaccepted AI drafts, or with empty conclusions |
| J7 | AI-drafted text is labeled "AI draft" until a teammate edits and accepts it, and acceptance is recorded |
| J8 | Reports export to PDF and Word with date, version, status and statement in every footer |
| J9 | Provider data that cannot be redistributed is replaced by a note and listed as a limitation |
| J10 | The standard statement appears in every report and export and cannot be removed |
| J11 | Text the app generates never uses "price target" and never presents a result as a buy, sell or rating recommendation |
| J12 | Viewers can read and export published reports only |
| J13 | Sections drafted with AI keep an "AI-assisted" note after acceptance, including in published reports and exports |
| J14 | Draft and In review exports carry a "Draft, not reviewed" watermark on every page |

## Open questions for related features

- None; this is the last feature document. The consolidated summary follows.
