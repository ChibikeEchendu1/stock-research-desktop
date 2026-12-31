# 07 | Risk and disclosure review

**Approved · Windows and macOS · Evidence rules in [03](../workspace/03-sources-and-evidence.md) · Filings from SEC EDGAR via [03A](../workspace/03a-financial-data-providers.md)**

## Purpose

Collect the company's legal, regulatory, ethical and disclosure risks in one shared list, so the team can see what could go wrong, how serious it might be, and whether it is getting better or worse. Help teammates spot what changed between a company's filings without reading two long documents line by line.

**Confirmed:** One shared risk list used by all four topics, each risk with a severity, a likelihood and a status. Severity and likelihood are Low, Medium, High or Unknown. The app compares two SEC filings side by side and highlights changed text; teammates write the conclusions. Any Editor or Owner can set severity and likelihood. The AI panel can read risks and comparisons, with the legal note on its answers.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (evidence).

| Topic | Captures | Adapted from step |
|---|---|---|
| Legal matters | Material lawsuits and legal proceedings | 24 |
| Government and regulation | Regulation, country and political exposure, competition-law concerns | 25 |
| Ethics and conduct | Bribery or corruption allegations, accounting problems, price fixing, misuse of market power, environmental practices | 26 |
| Filing changes | What changed between filings and in recent press releases | 27 |

## The shared risk list

Every risk lives in one company-level list. Each topic shows the risks in its category and lets teammates add new ones there.

| Field | Notes |
|---|---|
| Title and description | Required |
| Category | Legal, regulatory, country or political, ethics and conduct, environmental, accounting, disclosure, or other. A risk can have more than one. |
| Severity | Impact if it happens: **Low**, **Medium**, **High** or **Unknown** (default) |
| Likelihood | **Low**, **Medium**, **High** or **Unknown** (default) |
| Status | **Open**, **Monitoring**, **Resolved** or **Dismissed**, with a reason for Resolved or Dismissed |
| Dates | When first identified; when the underlying event started, if known; expected decision date, if any |
| Amounts | Optional sourced or labeled figures, such as damages claimed or a fine, with currency |
| Links | Related products (05), suppliers (06), markets (01), catalysts (05) or filing changes |
| Evidence | Citations under 03 |

Severity and likelihood are team judgments that any Editor or Owner with company access can set, recorded and attributed under 01A. They are shown separately and never combined into a single score. The risk list can be sorted and filtered by any field.

**Example (illustrative):** *Patent suit by a competitor over the main product · Legal · Severity High · Likelihood Medium · Open · Trial expected Q3 2027 · Damages claimed 120 (millions, USD), sourced to the 10-K, p. 88 · Linked catalyst: trial verdict.*

Risks with an expected decision date that has passed while still Open show **Overdue for update**, like catalysts in 05.

## Legal matters

Material lawsuits and proceedings, usually starting from the legal proceedings and risk-factor sections of filings, then any other court records the team finds. Each becomes a risk in the list, with parties, court or venue, claims, amounts and stage where known.

The topic shows a standing note: *This app does not provide legal advice. Consult a qualified lawyer about material legal matters.* It does not recommend specific legal services.

## Government and regulation

Regulations that affect the company, countries where political or economic conditions create risk, and concerns about market dominance or competition law. Country risks can link to the markets and geographies in 01 and 09.

## Ethics and conduct

Allegations or findings of bribery or corruption, accounting problems or restatements, price fixing, misuse of market power, and other conduct concerns, each as a risk. Allegations and findings are distinguished in the description and evidence; an allegation is never presented as proven.

**Environmental practices** are recorded as notes, covering the company's stated strategy and any concerns, with evidence. Material environmental risks become risks in the list.

## Filing changes

### Comparing filings

For a U.S. company with filings on SEC EDGAR, a teammate selects two filings of the same type, for example this year's and last year's annual report (10-K), or two quarterly reports (10-Q). The app:

1. Retrieves both through the team service under the SEC's fair-access rules from 03A, and records them as sources under 03.
2. Lines up matching sections, such as **Risk factors**, **Legal proceedings** and **Management's discussion and analysis**.
3. Shows them side by side, highlighting added, removed and changed text, with a count of changes per section. Sections it cannot match are shown as **Not matched** rather than guessed.

The comparison is a reading aid. It does not decide what matters, summarize the changes or create risks. The teammate selects a highlighted passage and chooses **Record finding**, which creates a filing-change note citing both filings and their sections, and optionally a new or updated risk.

For companies without EDGAR filings, or filing types the app cannot compare, teammates upload or link the two documents as sources and record findings manually. The same finding structure applies.

### Findings

| Field | Notes |
|---|---|
| What changed | Teammate's description |
| Earlier and later filing | Sources with section and location |
| Why it matters | Teammate's interpretation |
| Linked risks | New or existing risks |

### Press releases

Notes on material press releases from recent years, each citing the release as a source. A release can be linked to a risk or a catalyst.

## AI research chat

The AI panel (03B) can read the risk list, findings and recorded filing comparisons. Any answer that draws on a legal, regulatory or ethics risk shows the standing note: *This app does not provide legal advice.* The assistant still cannot create, rate or resolve risks.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| Severity or likelihood not set | Shows Unknown; the risk is listed under **Needs assessment**. Not an evidence warning. |
| Risk resolved or dismissed | Requires a reason; stays in the list, filtered out by default. |
| Allegation later proven or dropped | Update the description, status and evidence; history keeps the earlier state. |
| Filings of different types selected | Comparison is refused with an explanation. |
| SEC unavailable or rate-limited | Shows which filing could not be retrieved; no partial comparison is presented as complete. |
| Section structure changed between years | Unmatched sections are shown as Not matched, with both full texts available. |
| Very long sections | Comparison remains usable; long unchanged passages collapse. |
| Risk linked to a deleted product or supplier | Deletion is blocked in 05 and 06; mark discontinued or former instead. |
| Viewer | Read-only; can comment. Can view comparisons already recorded as sources. |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 24 · Lawsuits | Material lawsuits from filings and case-law research; considering legal advice | Each lawsuit becomes a risk with severity, likelihood and status. Paid legal-service referrals are removed; a general note to consult a lawyer remains. |
| 25 · Government and regulation | Regulation, unfriendly countries, monopoly concerns | Risks linked to markets and geographies. |
| 26 · Ethics | Bribery, environmental strategy, accounting issues, price fixing, abuse of power | Risks distinguishing allegations from findings; environmental strategy as notes. |
| 27 · Filing changes | Comparing language in successive filings; material press releases | App-assisted side-by-side comparison of SEC filings, with findings recorded by teammates and linked to risks. |

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| R01 | Add a lawsuit in Legal matters with severity High and likelihood Medium. | It appears in the shared risk list and in Legal matters, showing both ratings separately, attributed. |
| R02 | Add a risk with two categories. | It appears in both relevant topics without duplication. |
| R03 | Leave severity and likelihood unset. | Both show Unknown; the risk is listed under Needs assessment. |
| R04 | Mark a risk Resolved without a reason. | Refused until a reason is given. |
| R05 | An Open risk's expected decision date passes. | It shows Overdue for update. |
| R06 | Compare two consecutive 10-K filings. | Matching sections appear side by side with changes highlighted and counted; both filings are recorded as sources. |
| R07 | Try to compare a 10-K with a 10-Q. | Refused with an explanation. |
| R08 | Record a finding from a highlighted passage and link it to a new risk. | The finding cites both filings and sections; the risk links back to the finding. |
| R09 | A section exists only in the later filing. | It is shown as Not matched, with its full text available. |
| R10 | SEC retrieval fails for one filing. | The failure names the filing; no comparison is shown as complete. |
| R11 | Record findings manually for a non-U.S. company using two uploaded reports. | Findings cite both uploads with locations. |
| R12 | A Viewer opens the risk list and a recorded comparison. | Both are readable; no editing controls; comments work. |
| R13 | Ask the AI panel about an open lawsuit. | The answer cites the risk and its sources and shows the legal note; no risk is changed. |

## Open questions for related features

- **09 · Market exposure:** Country exposure used by country risks.
- **14 · Financial history and red flags:** Accounting and audit concerns found in financial data, linked to this risk list.
- **19-20 · Dashboard and reports:** How the risk list appears in summaries, for example the top risks by severity.
