# 01 | Company workspace

[Feature roadmap](../../README.md#workspace-and-shared-tools) · [Product decisions](../../decisions.md)

**Approved · Windows and macOS · C++ and React desktop app**

## Purpose

Give a research team one place to find a company, see what colleagues have already researched and continue that work. A search result from a financial data provider is a discovery option, not automatically a new team record.

**Confirmed:** One shared library; search by name or stock ticker; separate team and provider results in the same view; saved revisions with conflict warnings; a read-only AI chat that answers with sources about the selected company. Provider comparison comes later.

**Identity decisions:** Keep one company profile across listings. Allow a clearly marked unverified manual profile even when no listing can be confirmed.

## A typical research session

1. **Find the company.** From the library, enter a name or ticker. The app shows **Team library** first and **Provider matches** below it. The team list remains usable while the provider responds.
2. **Check the match.** Each result shows the company name, ticker, exchange, share class when known, and source. A team row also shows the latest saved edit. A known provider match links to **Open existing** rather than **Add company**.
3. **Open or add.** Open existing research directly. For a new match, review its identity and select **Add to team library**. If no match is available, choose **Add manually**, enter a company name, review possible duplicates and confirm. Searching, previewing and cancelling never create records.
4. **Set context.** Review the reporting currency, primary market, other markets and competitors. Keep the active company and selected listing visible while moving between research topics. Missing optional fields need not block notes.
5. **Continue work.** Save a revision or review a conflict. Open **Ask about this company** beside the research to check a question against cited evidence. Chat cannot change research.
6. **Switch companies.** If edits are unsaved, offer **Save**, **Discard** or **Stay**. Change the displayed company, listing and chat context together. A late answer or search result must not appear under another company.

### Example: the same ticker on two exchanges

Illustrative records only. A teammate types `NBR`. Both groups stay visible:

| Group | Company | Listing | Action |
|---|---|---|---|
| Team library | Northbridge Research | NBR · Exchange A | Open research |
| Provider matches | Northbridge Research | NBR · Exchange A | Open existing, if identity is verified |
| Provider matches | North Bay Resources | NBR · Exchange B | Review before adding |

A ticker alone cannot decide which company the researcher meant. If the second result is a different business, adding it leaves the first company's notes and history untouched.

## Inputs, data and outputs

| Area | Input and data needed | Output |
|---|---|---|
| Search | Name or ticker, active team, access permissions, allowed provider lookups | Separate result groups, each with loading, match, empty or unavailable status |
| Company | Stable team company ID, display name, aliases, reporting currency, fiscal year-end if known | Shared profile used by research, comparisons and reports |
| Listing | Stable listing ID, exchange, symbol, share class, trading currency, provider and its identifier when available | Unambiguous listing selection; each provider reference retains its source and retrieval date |
| Markets and peers | Named markets, optional primary market, peer names or links to existing companies | Reusable lists for later market-share and competitor analysis |
| Revision | Company ID, editor, base revision, changed fields and save time | New saved revision, explicit conflict, or visible save failure with the draft retained |
| AI question | Active company, selected listing if relevant, question and permitted evidence | Answer with inspectable citations or an explicit evidence gap; no profile or note changes |

## Rules and failure cases

**Search and identity.** Trim spaces and ignore case for local name and ticker matching. Preserve meaningful ticker punctuation. Put exact matches above partial matches within each group. Do not select a match automatically. Never merge on name or ticker alone. If two teammates add the same verified listing concurrently, the second receives a link to the saved record instead of creating a duplicate.

**Provider boundaries.** Only send permitted lookup terms and necessary search filters to an approved provider, not team notes or the library. Distinguish no matches from an outage or denied access. Show available team results in either case. Do not overwrite reviewed fields when provider data changes. A manual record stays visibly **Unverified** until a researcher confirms a match. If that match already belongs to another profile, show both records for review rather than merging automatically.

**Company versus listing.** Keep common research at company level and exchange, price context and trading currency at listing level. A change of ticker does not erase research history. Changing the reporting currency must not relabel or convert previously stored values. Flag any affected comparisons for review. This workspace performs no price, exchange-rate or valuation calculations.

**Shared editing.** A save succeeds only if the edited record is still at the revision the researcher opened. If it changed, show the saved and proposed values side by side, identify the latest edit and retain the draft. Let the researcher reconcile and submit against the latest revision. Do not silently overwrite, discard or claim a failed save succeeded. A teammate without edit access may not save changes.

**AI answers.** For example, “Which markets does the team list for this company?” should cite the relevant saved profile revision. An external factual claim needs a relevant source, not just a link to the profile. If evidence is missing or restricted, say so. A request to change a market or save an answer must leave the research and revision history unchanged. No external AI access to team or provider data is assumed.

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 1 · Starting research | A clear starting point and a way to continue work | Open or add a company without resetting another company's work. Guided navigation belongs to 02. |
| 4 · Shared settings | Company name, currency, markets and competitors reused across research | Replace fixed space for five markets and ten peers with editable lists. Distinguish reporting and trading currencies. |

Step 72 supplies context for later stock details; 13 owns those metrics. Team revisions, direct provider search and AI chat are user-requested additions, not workbook features. Their detailed policies belong in 01A, 03A and 03B.

## Acceptance criteria

Run these scenarios on both Windows and macOS when the app is built.

| ID | Scenario | Expected result |
|---|---|---|
| W01 | Search by partial company name, then by lower-case ticker with surrounding spaces. | The intended saved company appears for both searches. Team and provider matches remain visibly separate. |
| W02 | Two unrelated companies share a ticker on different exchanges. | Both exchanges are visible. Neither record is selected or merged automatically. |
| W03 | Preview and cancel, then have two editors confirm the same verified listing at nearly the same time. | Cancellation writes nothing. Only one team record is created; the other editor can open it. |
| W04 | A provider times out while team search succeeds. Retry and receive zero matches. | Existing research opens in both cases. The first result says unavailable and offers retry; the second says no matches. |
| W05 | Two editors open revision 4. One saves revision 5; the other tries to save different changes. | The second sees a conflict and retains their draft. Revision 5 remains intact. A reconciled save creates a later revision. |
| W06 | Save a market and peer on Windows, then reopen that company on macOS after the save is available to the team. | The same saved profile and revision appear. Another company's profile is unchanged. |
| W07 | A save fails while switching companies. | The unsaved change remains visible under the original company; the app does not report success or switch silently. |
| W08 | Ask about a saved market, an unsupported claim and a request to edit the profile. | The first answer links to supporting evidence, the second identifies the gap, and none of the requests creates a research revision. |
| W09 | Switch companies while an AI answer is pending. | The new panel identifies the new company and never displays the previous company's delayed answer. |
| W10 | Change reporting currency with historical observations present. | Historical amounts and their original currencies remain intact; incompatible comparisons are flagged. |
| W11 | Open a second confirmed listing of the same company. | Company notes are shared, but each listing retains its own ticker, exchange and trading currency. |
| W12 | Add a company without a provider match and link it later. | The profile is marked unverified until confirmed. Linking preserves notes and revisions and checks for duplicates. |

## Open questions for related features

- **[01A · Team collaboration](01a-team-collaboration.md):** Editors and Owners with company access can confirm matches and edit profiles. Only authorized Owners can restore revisions. Who can reconcile duplicate profiles remains open.
- **03A · Financial data providers:** Which providers cover the target exchanges, and what data may the team retrieve, retain and share?
- **03B · AI research chat:** Which evidence can be processed, where, and who can see previous conversations?
- **04 · Data protection:** How will the team back up and recover shared records and revisions?

No hosting model, service, storage technology or release phase is selected here.
