# 02 | Guided research and progress

**Approved · Windows and macOS · Builds on [01](01-company-workspace.md) and [01A](01a-team-collaboration.md)**

## Purpose

Help a team move through a company's research in a clear order, see what is finished and what still needs work, and pick up where they left off. Progress should reflect real research, not setup pages, and should not be distorted by topics that do not apply to the company.

**Confirmed:** Status is shared per company and records who changed it. Topics use five statuses. Progress counts research topics only, overall and by area, excluding Not applicable. No assignments; teammates coordinate in comments.

## Research topics

A **topic** is one guided unit of research, such as *Customer concentration* or *Lawsuits*. Each topic has a stable ID, area, title, original guidance, fields defined by its feature document, notes and a status. Printed question numbers are labels, not identifiers.

| Area | Feature documents | Topics adapted from steps |
|---|---|---|
| Understanding the business | 05-08 | 12-40 |
| Measuring the business | 09-12 | 42-70 |
| Financial analysis and valuation | 13-18 | 72-100 |

The initial catalog maps to 87 steps, but each feature document may merge or split topics, so progress rules do not depend on a fixed count. The workspace (01), source directories adapted from steps 11, 41 and 71 (03), dashboard and reports (19-20), help, settings and progress views are not topics and are never counted.

## Statuses

| Status | Meaning | Counts as complete? |
|---|---|:---:|
| Not started | Default for every topic. No status change recorded yet. | No |
| In progress | Someone has begun the research. | No |
| Ready for review | The researcher believes it is finished and wants a teammate to check it. | No |
| Complete | The team accepts the topic as finished. | Yes |
| Not applicable | The topic does not apply to this company. Requires a reason. | Excluded |

Any status may move to any other. Not applicable always requires a reason. Any Editor or Owner with company access may mark a topic Complete, including the person who marked it Ready for review; the action is recorded. Editing a topic's content never changes its status automatically. A Viewer can see statuses and history and comment, but cannot change status.

## How a teammate works

1. **Orient.** Open a company and choose **Research**. The navigator lists areas and topics with status, last status change and unresolved comment count. Filter by status or search by topic name.
2. **Resume.** Select **Continue** to return to the last topic *you* opened for this company. This is personal navigation, not shared research, so it does not create versions or affect anyone else.
3. **Research.** Read the topic's guidance, complete its fields and notes, and save under the rules in 01A. Use **Previous** and **Next** to move through the catalog; they include every topic regardless of status.
4. **Update status.** Change the status, optionally with a note. Not applicable requires a reason. The change is saved to the team, attributed and checked against the latest status like any other shared edit.
5. **Coordinate.** To claim or hand off work, comment on the topic, for example *"I'll take this; reviewing filings Friday."* Comments are visible to anyone with company access. There is no separate assignment field.
6. **Review.** Filter **Ready for review**, inspect changes since the topic last changed status, discuss in comments and mark Complete or return it to In progress.

## Calculating progress

For any scope (all topics or a single area):

- **Applicable topics** = topics in scope − Not applicable topics
- **Complete percentage** = Complete topics ÷ applicable topics, **rounded down** to a whole percent

Rounding down means 100% appears only when every applicable topic is Complete. Always show counts beside the percentage, for example **Business: 12 of 27 complete (44%) · 2 not applicable**. Also show how many are In progress and Ready for review.

If applicable topics is zero, show **No applicable topics**, not 0% or 100%. Each area appears separately; the overall figure is calculated from all topics, not by averaging area percentages, so areas of different sizes are not distorted.

**Example (illustrative):** Measuring the business has 29 topics. Four are Not applicable, 10 Complete, 3 Ready for review, 5 In progress and 7 Not started. Applicable = 25. Shown as *10 of 25 complete (40%) · 4 not applicable · 3 ready for review · 5 in progress*.

## Records, history and edge cases

| Record | Minimum information |
|---|---|
| Topic status | Company, topic ID, current status, N/A reason if applicable, version, last changed by and time |
| Status change | Previous and new status, author, service timestamp, optional note or required reason, version it replaced |
| Topic notes | Company and topic, versioned and attributed under 01A |
| Personal position | Member, company, last topic opened; follows the member across devices; not shared or versioned |
| Catalog | Topic ID, area, order, title, guidance version, active or retired |

| Situation | Required behavior |
|---|---|
| Two teammates change the same status | The second sees a conflict showing the current status, who set it and when, under the 01A conflict rule. |
| Topic edited after Complete | Keep Complete, but show **Edited since complete** to everyone with access, linking to changes made after the Complete status was set. The flag clears when an Editor or Owner confirms Complete again or changes the status. Progress still counts the topic as Complete. |
| Status changed offline | Treated like any private draft in 01A: shown only to the author, shared only after review on reconnect. Progress shows shared status only, with a draft indicator. |
| Catalog adds a topic in an app update | It starts Not started for every company. Progress changes accordingly; show a one-time notice explaining why. |
| Catalog retires a topic | Exclude it from progress, keep its notes, status and history readable, and label it **Retired**. |
| Viewer opens a topic | Fields, notes and status are read-only. Comments remain available. |
| Access revoked | The company's topics, statuses and personal position disappear for that member on the next access check. |

Status and its history follow the attribution rules in 01A. Changing status creates a status version, not a content version, so **History** can show research edits and status changes separately or together.

## Help and guidance

Each topic shows original, concise guidance: what to look for, typical sources and common pitfalls. Guidance is versioned with the catalog. App-level help (adapted from step 2) explains navigation, statuses and progress. Links to external websites open outside the app and are never required to finish a topic. Video lessons and third-party course content are not included.

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 2 · Help | Version information and help on using the tool | Spreadsheet-specific screen and zoom instructions are dropped. Original in-app guidance replaces course videos. |
| 8-10 · Progress checklists | A list per research area with completion status and optional notes | Five shared, attributed statuses instead of a checkbox. Not applicable is excluded with a reason. Notes are versioned research records. |
| Hidden checklist sheet | A single source of truth for completion | Replaced by status records. The total does not count setup or help pages, and avoids the original total's double-count of the final step. |

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| G01 | Open a new company. | Every topic is Not started. Each area and the total show 0 of N complete with counts. Setup, help, dashboard and report pages are not listed as topics. |
| G02 | Reproduce the Measuring example. | The area shows 10 of 25 complete (40%) with 4 not applicable, 3 ready for review and 5 in progress. |
| G03 | Mark one of three applicable topics Complete. | Shows 33%, not 34%. 100% appears only when every applicable topic is Complete. |
| G04 | Mark every topic in an area Not applicable. | The area shows No applicable topics; the overall total excludes those topics. |
| G05 | Mark a topic Not applicable without a reason. | The change is refused until a reason is given. |
| G06 | Two editors change one topic's status from the same version. | The second sees a conflict naming the first editor and time; no change is lost. |
| G07 | Inspect a topic's history after four status changes and two content edits. | Each change shows author, time, previous and new value, and any note or reason. Status and content changes can be filtered separately. |
| G08 | A Viewer opens a topic. | Status, fields and notes are read-only. Commenting works. |
| G09 | Two teammates use **Continue** on different devices. | Each returns to their own last topic. Neither affects the other or creates a version. |
| G10 | Change a status offline and reconnect after another teammate changed it. | The draft is private until reviewed; the conflict appears before anything is shared. |
| G11 | An app update adds one topic and retires another. | The new topic is Not started; the retired one is excluded but its history remains readable. A notice explains the change. |
| G12 | Edit a Complete topic, then have an Editor confirm it. | The topic stays Complete and counted, shows **Edited since complete** with a link to the edit, and clears the flag after confirmation. The confirmation is attributed. |
| G13 | An Editor marks a topic Ready for review and then Complete. | Both changes succeed and appear in history under that Editor. |

## Open questions for related features

- **05-18 · Research topics:** Final topic list, fields and guidance for each area.
- **03 · Sources and evidence:** How a topic's sources are recorded and checked during review.
- **19-20 · Dashboard and reports:** Where progress and **Edited since complete** appear.
