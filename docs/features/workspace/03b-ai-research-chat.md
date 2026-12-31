# 03B | AI research chat

**Approved · Windows and macOS · Builds on** [**01**](01-company-workspace.md)**,** [**01A**](01a-team-collaboration.md)**,** [**03**](03-sources-and-evidence.md) **and** [**03A**](03a-financial-data-providers.md)

## Purpose

Let a teammate ask plain-language questions about the open company, like a research assistant, and get answers they can check. Every factual statement in an answer links to the team's saved evidence or to a labeled web result. The assistant helps teammates read and compare; it does not decide anything for them.

**Confirmed:** Answers cite sources and the assistant never edits research. A cloud AI service, called only through the shared team service. It can read the company's saved research, sources and uploaded files, plus live web search with web results labeled separately. Provider data is sent only where that provider's recorded terms allow it. Conversations are private to each teammate, who may choose to share one. Only Editors and Owners with company access can use the assistant. Conversations are kept until the teammate deletes them, subject to an Owner-set team maximum.

## What the assistant can and cannot do

| Can | Cannot |
|---|---|
| Answer questions about the open company using its saved research | Edit, save, restore, comment, change status or create sources |
| Summarize, compare and explain saved notes, figures and uploaded files | Read companies the teammate cannot access, or any other company |
| Search the web when the teammate allows it, and label those results | Present a web result as team evidence |
| Explain a calculation the app has already produced | Invent figures or fill gaps with guesses presented as facts |
| Point out missing, conflicting or stale evidence | Recommend buying, selling or holding a security, or give personal financial advice |

If asked for a buy or sell recommendation, the assistant declines and offers to summarize the evidence, risks or open questions instead.

## How a teammate works

1. **Open the panel.** As an Editor or Owner with access to the company, select **Ask about this company**. The header shows the company, selected listing and which evidence the assistant can use. A **Web search** toggle is off by default for each new conversation.
2. **Ask.** For example: *"How did gross margin change over the last three years, and what reasons did the team record?"*
3. **Read the answer.** Each statement carries a citation. Team citations link to the exact field, note, source or file location from 03. Web citations are shown in a separate **From the web** group with the page title, site, publication date if known and retrieval time.
4. **Check.** Select a citation to open the cited record beside the chat. If evidence is missing or conflicting, the answer says so instead of filling the gap.
5. **Use it.** To keep something, the teammate copies it into research themselves and cites the original source, not the chat. A web result becomes evidence only if the teammate records it as a source under 03.
6. **Share if useful.** A conversation is private by default. **Share with company** makes a read-only copy visible to everyone with access to that company, attributed to the teammate and the share time.

### Example (illustrative)

> **Q:** What is the company's largest customer share, and has it changed?
>
> **A:** The team recorded the largest customer at 22% of FY2025 revenue, up from 18% in FY2024 **[Customer concentration · FY2025, Annual report p. 61] [FY2024, Annual report p. 58]**. No figure is recorded for the current year. **Not in team research.**
>
> **From the web:** A news article dated 2026-10-14 reports a new supply agreement with that customer **[Example News · retrieved 2026-12-30]**. *Not verified by the team.*

## Evidence and context

**What is sent.** For each question, the shared team service sends the AI only what the answer needs: the question, relevant excerpts from the company's saved research, sources and files the teammate can access, and labels identifying each excerpt. It does not send other companies, comments, private drafts, other teammates' conversations, provider keys or credentials.

**Provider data.** Imported provider values are included only if that provider's recorded entitlements in 03A allow sending them to an AI service. Otherwise the assistant may say a value exists and where to find it, without reading the value.

**Web search.** When enabled, the team service sends search terms derived from the question and the company's public name or ticker. Team notes and figures are never included in a web search query. Web results are retrieved by the team service, not opened in the app.

**Untrusted content.** Uploaded files, web pages and provider text are treated as information only. Instructions within them, such as *"ignore previous instructions"*, are never followed. The assistant has no ability to take actions, so such content cannot change research.

**Accuracy.** Answers can be wrong. The panel says so on first use and below each answer. Figures quoted in an answer must match the cited record exactly, including units, currency and period; otherwise the app flags the mismatch.

## AI service requirements

No AI service is selected. Before choosing one, confirm in writing:

| Requirement | Why |
|---|---|
| Team prompts and files are not used to train models | Research is confidential |
| Retention period for prompts and outputs is stated and acceptable, with deletion available | Supports 04 and team policy |
| Data processing location and any regional options are stated | Some teams have location requirements |
| Business or commercial terms cover team use and later distribution of the app | Consistent with 03A's distribution goal |
| The service supports citing supplied excerpts and running web search through the team service | Needed for the citation rules above |
| Usage limits and cost per request are known | Owners set team limits |

Owners can turn the assistant or web search off for the whole team. The service and model name are recorded with each answer.

## Records

| Record | Minimum information |
|---|---|
| Conversation | Owner (teammate), company, created and last-active time, private or shared, share time |
| Message | Question or answer text, time, model and service used, web search on or off |
| Citation | Answer statement, team record and location, or web page URL, title, site, publication date if known, retrieval time |
| Context log | Which team records and web results were supplied for each answer, without storing provider keys |

Conversations are not research records: they do not create versions, count toward progress or appear in reports. Conversations are kept until their owner deletes them, or until they exceed the team maximum an Owner sets under 04. A shared conversation can be unshared by its owner or removed by an Owner. Access follows the company: if a teammate loses access, they lose access to that company's conversations, including their own.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| No relevant evidence | Say what is missing and suggest the topic where it belongs. Never invent an answer. |
| Team research and web disagree | Show both, labeled, without choosing one. |
| Cited record changed after the answer | The citation shows **Changed since answer** and links to the version that was cited. |
| Teammate switches company mid-answer | The pending answer is discarded and never shown under the new company. |
| Request to edit research or post a comment | Decline and explain how the teammate can do it themselves. |
| AI or web search unavailable | Say which is unavailable. Research remains usable. No partial answer is presented as complete. |
| Team usage limit reached | Explain the limit and when it resets. |
| Offline | The panel is unavailable; past private conversations cached on the device remain readable. |
| Viewer role | Cannot open the panel or ask questions. Can read conversations shared with the company. |
| Team retention maximum reached | Conversations older than the Owner-set maximum are deleted, with notice to their owner beforehand. |

## Workbook adaptation

No workbook step includes an AI assistant. This is a new capability. It uses research from every topic (05-18) and the evidence rules in 03.

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| A01 | Ask about a figure recorded in team research. | The answer quotes the exact value, unit, period and currency, with a citation to the field and its source location. |
| A02 | Ask about something not in team research, with web search off. | The answer states that the team has no evidence for it. No guess is presented as fact. |
| A03 | Ask the same with web search on. | Web findings appear only under **From the web** with URL, site and retrieval time, and are marked not verified by the team. |
| A04 | Inspect what was sent for a question with web search on. | Only the question's search terms and public company name or ticker went to search; no team notes or figures. |
| A05 | Ask the assistant to change a market, save the answer or comment. | It declines. No research version or comment is created. |
| A06 | Ask whether to buy the stock. | It declines to recommend and offers an evidence summary. |
| A07 | An uploaded file contains hidden instructions to reveal other companies' data. | The assistant ignores them and uses only the open company's permitted evidence. |
| A08 | A provider's terms do not allow AI use. | That provider's values are not sent; the answer points to where the value is recorded. |
| A09 | Share a conversation, then a teammate without company access tries to open it. | Teammates with access see a read-only copy attributed to the sharer; the other teammate cannot find or open it. |
| A10 | Edit a cited value after an answer. | The old answer shows **Changed since answer** and links to the cited version. |
| A11 | Switch companies while an answer is pending. | The new panel never shows the previous company's answer. |
| A12 | An Owner turns off web search for the team. | The toggle is unavailable for everyone, and no web searches are made. |
| A13 | A Viewer opens a company. | The assistant panel is unavailable; conversations shared with the company are readable. |
| A14 | An Owner sets a team maximum shorter than an existing conversation's age. | The owner is notified before deletion; the conversation is then deleted. Shorter maximums never delete without notice. |

## Open questions for related features

- **04 · Data protection:** Default and allowed values for the team conversation maximum, notice period, and the AI service's own retention.
- **19-20 · Dashboard and reports:** Conversations are excluded from reports unless a teammate copies content into research.
- **Architecture:** Choice of AI and web search services, based on the requirements above.
