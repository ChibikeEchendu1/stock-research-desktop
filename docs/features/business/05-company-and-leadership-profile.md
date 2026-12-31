# 05 | Company and leadership profile

**Approved · Windows and macOS · Topics in** [**02**](../workspace/02-guided-research-and-progress.md) **· Evidence rules in** [**03**](../workspace/03-sources-and-evidence.md)

## Purpose

Build a shared, sourced picture of who runs the company, where it came from, what it sells, who it sells to, and what could change its prospects. This is the first research area teammates usually complete, and later topics reuse its lists of people, products and markets.

**Confirmed:** Leaders are a flexible list of executives and founders, each with a role. One shared product list is reused by later topics. Catalysts record expected timing and then what actually happened. No rating of how leaders communicate. Six separate topics. Board independence and committees are optional fields, filled from filings when known.

## Topics in this feature

Each topic follows 02: shared status, progress, notes and comments. Every number follows 03: sourced or labeled. All text fields may cite sources.

| Topic | Captures | Adapted from step |
|---|---|---|
| Leadership and board | Executives, founders and board members; strengths, concerns and changes over time | 12 |
| Company history | Founding, legal form, major changes | 13 |
| Products and services | The shared product list with descriptions, strengths, weaknesses and gaps | 14 |
| Catalysts and drivers | Upcoming events with expected timing and outcomes; long-term drivers of success | 15 |
| Long-term and cyclical trends | Whether the company's markets are growing or shrinking structurally, and how sensitive it is to economic cycles | 16 |
| Target markets | Current and potential customer markets | 17 |

## Leadership and board

**People.** A list of any number of leaders. Each entry has:

| Field | Notes |
|---|---|
| Name | Required |
| Role | Chosen from CEO, CFO, COO, president, head of sales, chief technology officer, founder, other executive, board chair, board member, or a custom title. A person may hold several roles, such as founder and CEO. |
| Start date in current role, and joined company | Month and year, or year; **Unknown** allowed. Tenure is calculated from these dates. |
| Status | Current or former, with end date for former |
| Prior experience | Text |
| Strengths and concerns | Text, each optionally cited |
| Board details | For board members, all optional: independence (independent, not independent or **Unknown**), committees and relevant expertise. Fill from filings and cite them; leave Unknown rather than guess. |

**Team-level notes.** Strengths and concerns of the leadership team as a whole, and of the board.

**Changes over time.** Former leaders stay in the list with their end date, so teammates see turnover rather than losing it. A leadership change appearing in a source can be linked from the Catalysts topic.

**Example (illustrative):** *Dana Lee · Founder, CEO · joined 2011, CEO since 2016 · Strengths: product focus, cited to annual letters · Concerns: three CFO changes in four years.* Tenure shows "CEO for 10 years" as of today's date.

## Company history

Founding year, place, current legal form and jurisdiction, and earlier names. A **timeline** of major events, each with a date (year at least), a short description and optional citation: for example IPO, acquisitions, spin-offs, name changes, entry into new markets, major restructuring. Events from other topics, such as acquisitions in 08, can appear on the timeline by reference rather than being re-entered.

## Products and services

**The shared product list.** Each product or service has a stable ID, name, short description, the market it belongs to from the company workspace (01), strengths, weaknesses, launch year if known, and status: current, planned or discontinued. Any number of products is allowed. Teammates can group minor products under a single entry.

**Reuse.** Later topics reference these entries instead of retyping names: operations (06), competition and product life cycle (08), revenue mix (09) and unit economics (10). Renaming a product updates it everywhere. A product that is referenced elsewhere cannot be deleted; it can be marked discontinued.

**Gaps and future offerings.** Notes on products the company may add, and gaps compared with competitors.

**Order.** Teammates order products by importance. If revenue share is recorded in 09, the list can be sorted by it instead.

## Catalysts and drivers

**Catalysts** are specific upcoming events that could change how investors view the company, for example a product launch, regulatory decision, contract renewal or debt maturity.

| Field | Notes |
|---|---|
| Description | Required |
| Expected direction | Positive, negative or uncertain |
| Expected timing | A date, a month, a quarter or **Unknown**; precision is shown as entered, never as an invented exact date |
| Status | Expected, happened, delayed, cancelled or did not happen |
| Outcome | Once resolved: what happened, when, and how it compared with expectations; cited |

A catalyst whose expected timing has passed without an outcome shows **Overdue for update** in the topic and progress view. Resolved catalysts remain, building a record of what the team expected and what happened.

**Drivers** are the lasting factors behind the company's success, such as switching costs, distribution, brand or cost advantages. Each has a description, why it matters and supporting evidence.

## Long-term and cyclical trends

For each market from 01, the team records whether its structural (secular) direction is **growing**, **stable**, **declining** or **unclear**, with reasoning. For the company overall, the team records its **sensitivity to economic cycles**: low, moderate, high or unclear, with reasoning, for example how revenue behaved in past downturns. Numerical evidence for these trends is recorded in 12 and can be cited here.

## Target markets

Current target markets and customer groups, and potential future ones, each with a description, why it matters and evidence. Markets defined in 01 can be selected rather than retyped; new markets can be added to 01 from here by Editors.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| Start date unknown | Tenure shows Unknown, never zero. |
| Same person, several roles | One person entry with multiple roles; no duplicate records. |
| Leader leaves | Mark former with end date; history and citations remain. |
| Product referenced elsewhere is removed | Deletion is blocked; mark discontinued instead. |
| Product renamed | Renamed everywhere it is referenced; history records the change. |
| Catalyst timing passes | Shown as Overdue for update; never resolved automatically. |
| Market removed from 01 while used here | Blocked until references are reassigned or the market is marked inactive. |
| Viewer | Read-only; can comment. |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 12 · Management and board | Leaders' names, tenure, background, strengths and weaknesses; board members' backgrounds and value | Any number of people and roles instead of four fixed executives and nine board slots. Tenure from dates. Former leaders kept. The workbook's branded presentation-style framework is not included. |
| 13 · Company history | Founding year, location, legal structure and changes | Timeline of dated events. Historical website research becomes a source in 03. |
| 14 · Products and services | Up to ten products with descriptions, strengths and weaknesses; future offerings | Unlimited, shared product list reused across topics, with status. |
| 15 · Catalysts and drivers | Upcoming catalysts and success drivers | Expected timing, direction, status and outcomes. |
| 16 · Secular and cyclical | Comments on structural growth or decline and economic sensitivity | A direction per market and a sensitivity level, each with reasoning. |
| 17 · Target markets | Current and future target markets | Linked to the markets defined in 01. |

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| C01 | Add a person who is both founder and CEO. | One person with two roles appears; tenure is calculated per role from the start dates. |
| C02 | Add a leader with unknown start date. | Tenure shows Unknown. |
| C03 | Mark the CFO as former and add a successor. | Both appear; the former shows the end date; history records who changed each. |
| C04 | Add 15 products, then reference one in 09. | All 15 are kept. The referenced one cannot be deleted, only marked discontinued. |
| C05 | Rename a referenced product. | The new name appears in every topic that references it; history shows the rename. |
| C06 | Add a catalyst expected in Q2 2027, and view it in July 2027 without an outcome. | It shows Overdue for update; its timing shows as Q2 2027, not a specific day. |
| C07 | Resolve a catalyst as delayed, then as happened with an outcome. | Both status changes and the cited outcome are recorded. |
| C08 | Mark a market's long-term direction as declining with reasoning. | The direction appears for that market from 01, attributed and versioned. |
| C09 | Add a history event and link an acquisition recorded in 08. | Both appear on the timeline in date order without duplicate data. |
| C10 | A Viewer opens each topic. | All content is read-only; comments work. |

## Open questions for related features

- **06, 08, 09, 10:** How each uses the shared product list.
- **12 · Operating trends:** Numerical evidence for long-term and cyclical trends.
- **19-20 · Dashboard and reports:** Which leadership, product and catalyst details appear in summaries.
