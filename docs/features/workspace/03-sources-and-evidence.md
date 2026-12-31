# 03 | Sources and evidence

**Approved · Windows and macOS · Builds on [01A](01a-team-collaboration.md) and [02](02-guided-research-and-progress.md)**

## Purpose

Let a teammate answer *"Where did this number come from?"* in one click. Every figure in the research is either tied to a dated source with a precise location, or clearly labeled as an estimate, assumption or calculation. Written notes can cite evidence too. The app also offers a starting list of places to look.

**Confirmed:** Numbers need a source or a label; text citations are optional. Missing sources produce warnings but never block a status change. Store links with dates and locations, plus optional uploaded files. Provide an original starter directory of official sources, and let teams add their own links.

## Key terms

| Term | Meaning |
|---|---|
| **Source** | Something evidence comes from: a web page, filing, report, uploaded file, data-provider record or a teammate's own observation. Belongs to one company and is reusable across its topics. |
| **Citation** | A link from a specific number or text field to a source, with a location such as a page, section, table or timestamp. A value may have several citations. |
| **Basis** | How a number was obtained: **Sourced**, **Estimate**, **Assumption** or **Calculated**. Every number has exactly one basis. |
| **Directory link** | A team-level suggestion of *where to look*, such as a regulator's filing search. It is not evidence until a teammate records a source from it. |

## How a teammate works

1. **Find a lead.** Open **Where to look** in a topic. It shows starter and team links relevant to that topic. Each opens in the computer's default browser, not inside the app.
2. **Record a source.** Choose **Add source**, paste a link or upload a file, and fill in what is known: title, publisher, publication date, period covered and origin. The app fills in **accessed** date, who added it and when.
3. **Cite it.** Next to a number or text field, choose **Cite**, select the source and add a location, for example *Annual report 2025, p. 47, Segment revenue table*. Reuse the same source for other values.
4. **Label what is not sourced.** If a number is a judgment, choose **Estimate** or **Assumption** and add a brief explanation. **Calculated** is set by the app for derived values and links to their inputs.
5. **Check coverage.** Each topic shows **Evidence: 18 of 20 numbers sourced or labeled**, listing what remains. Marking it Ready for review or Complete shows the same warning but proceeds.
6. **Trace back.** Hover over or select any number to see its basis, citations and the source's dates. From a source, see every value that cites it.

### Example (illustrative)

| Field | Value | Basis | Evidence |
|---|---|---|---|
| Revenue, FY2025 | 4,210 (millions, USD) | Sourced | Annual report FY2025 · p. 47 · Income statement · accessed 2026-11-02 by Ari |
| Revenue, FY2024 | 3,870 (millions, USD) | Sourced | Same report · p. 47 · comparative column |
| Revenue growth | 8.8% | Calculated | From the two values above, method per 13-14 |
| Primary market size | 52,000 (millions, USD) | Estimate | Bea: "Midpoint of two industry reports; see comment." Cites both reports |
| Long-term growth | 3% | Assumption | Chen: "Base-case scenario assumption." |
| Customer count | 1.2 (millions) | Not set | **Unsourced** warning |

A value's basis says how much to trust it; it does not change the value or any calculation.

## Records

| Record | Minimum information |
|---|---|
| Source | Company, stable ID, kind (web page, filing, report, uploaded file, provider record, team observation), origin (issuer, regulator, data provider, third party, team), title, publisher, URL or file, publication date and period covered if known, accessed date, added by and time, notes |
| Uploaded file | Original name, type, size, content fingerprint, uploader, time, rights confirmation |
| Citation | Value or field, source, location, optional quoted excerpt, added by and time |
| Basis label | Value, basis, explanation for Estimate or Assumption, author and time |
| Directory link | Team or starter, category, relevant topics, title, link or search pattern, description, last verified date, active or retired, added by |

Sources, citations and labels are research records under 01A: versioned, attributed and visible only to people with access to that company. Uploaded files follow the same company access. Directory links are team-wide and never contain company research.

## Rules and edge cases

**Dates.** Keep **publication date**, **period covered** and **accessed date** separate. A 2026 report about 2024 results must not appear as 2026 data. If unknown, say *Unknown*, never guess or substitute the accessed date.

**Uploaded files.** Before uploading, the teammate confirms they are allowed to share the file with the team. Accept common document, image, spreadsheet and text types. Show the file type and open it with the computer's default viewer, after a warning for spreadsheets or documents that may contain active content. Detect an identical file already in the company and offer to reuse it. Size limits and retention belong to 04.

**Links.** Store the link as entered. **Check link** on request reports whether it is currently reachable; never replace it automatically or show a broken link as current evidence. The app does not automatically copy web pages.

**Team observations.** A teammate's first-hand observation, such as trying a product or visiting a store, is a valid source. It records who observed, when, where if relevant, and what was observed. It is labeled **Team observation** wherever cited.

**Removal.** Removing a source that is still cited warns how many values would lose evidence. Removal is a versioned change: those values become **Unsourced**, and history shows the source and who removed it. Owners can restore it under 01A.

**Calculated values.** The app sets Calculated automatically and lists its inputs; teammates cannot manually label an entered value as Calculated. If any input is Unsourced, an Estimate or an Assumption, the result shows that its inputs include unsourced or judgment-based values.

**Provider data.** A value from a financial data provider is Sourced with the provider, dataset, retrieval time and any required attribution. Rules for what may be stored, displayed and shared belong to 03A.

**AI answers.** The AI panel (03B) may cite these sources but cannot create sources, citations or labels. An answer is not evidence.

**Coverage.** A topic's coverage counts number fields with a value. Empty fields are not counted as Unsourced. Text fields are excluded from the count. Coverage is informational and never changes progress in 02.

## Starter directory

The app ships an original, curated list of official and primary places to look, organized by category: company investor relations, securities regulator filing systems (for example, the U.S. SEC's EDGAR), patent, trademark and copyright offices, court and case-law records, official economic statistics and industry associations. Each entry has a plain description of what it is useful for and a **last verified** date.

Entries are checked before each app release. Retired or changed services are updated or removed rather than left as dead links. A search pattern may insert the company name or ticker only where the site supports it, properly encoded. Editors and Owners can add team directory links; only Owners can retire them. Team links are visible to every team member. Retiring a link never affects recorded sources.

The starter directory does not endorse any commercial site, and no link is required to complete a topic.

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 11 · Qualitative sources | Places to research filings, history, news, IP, legal matters, customer and employee feedback, and first-hand product experience | Original descriptions. Official sources first. First-hand experience becomes a **team observation** source. Commercial sites are optional team links, not defaults. |
| 41 · Quantitative sources | Market size searches by configured market, filings, economic statistics, employee and social-media data | Searches use the markets from 01. Social and employee data sources are reviewed for current access terms before inclusion. |
| 71 · Financial sources | Finance, price history, chart, filing and investor relations links, plus guidance to document assumptions and sources | Becomes the Sourced and Assumption bases. Automated price and financial data belong to 03A. |

The workbook listed links but did not tie sources to answers or numbers; citations, basis labels and coverage are new. Some of its links point to older government search pages and must be re-verified rather than copied.

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| E01 | Cite one filing for two revenue values with different page locations. | One source with two citations. Each value shows its own location, and the source lists both values. |
| E02 | Enter a number with no citation or label. | The topic shows it as **Unsourced** in coverage. The value saves normally. |
| E03 | Label a number Estimate without an explanation. | Saving the label is refused until an explanation is provided. |
| E04 | Calculate growth from one Sourced value and one Estimate. | The result is Calculated, links to both inputs and indicates that an input is judgment-based. |
| E05 | Mark a topic with unsourced numbers Ready for review, then Complete. | Both changes succeed. Each shows a warning listing the unsourced values. |
| E06 | Add a 2026 report about 2024 results with no known publication date. | Period shows 2024, accessed shows today and publication date shows Unknown. |
| E07 | Upload the same PDF twice for one company. | The second upload offers to reuse the existing file. |
| E08 | Upload a file to company A. A teammate with access only to B searches for it. | The file and its source are not visible or discoverable. |
| E09 | Remove a source cited by three values. | A warning names the count. After confirming, all three are Unsourced and history records the removal. |
| E10 | Check a link that no longer responds. | It is marked unreachable with the check time; the source and its citations remain. |
| E11 | Open a starter directory entry with a company-name search. | It opens in the default browser with the encoded company name. No research is sent anywhere else. |
| E12 | A Viewer opens a source and a topic's coverage. | Both are readable, including file downloads where permitted; no add, cite, label or remove controls. |
| E13 | An Editor adds a team directory link, then tries to retire it. An Owner retires it. | The Editor can add but not retire. After the Owner retires it, existing sources recorded from it are unchanged. |
| E14 | Record a first-hand product test as a source and cite it for a text note. | The source shows the observer, date and description, and appears as **Team observation** wherever cited. |

## Open questions for related features

- **03A · Financial data providers:** Attribution, caching and display limits for provider-sourced values.
- **04 · Data protection:** Upload size limits, storage quotas, file retention and recovery.
- **19-20 · Dashboard and reports:** How basis and citations appear in charts and exported reports.
