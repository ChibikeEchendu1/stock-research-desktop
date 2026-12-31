# 04 | Data protection and recovery

**Approved · Windows and macOS · Builds on [01A](01a-team-collaboration.md), [03](03-sources-and-evidence.md), [03A](03a-financial-data-providers.md) and [03B](03b-ai-research-chat.md)**

## Purpose

Keep a team's research confidential and recoverable. A lost laptop, a removed teammate, a mistaken deletion or a failed service should not expose research or lose more than a day of work. Protection should be automatic, without file passwords or manual steps for researchers.

**Confirmed:** Daily backups kept 30 days and weekly backups kept 6 months. Deleted companies go to a **Deleted** area for 30 days, where Owners can restore them. Computers can work offline for 7 days by default, adjustable by Owners. Each team decides whether to require two-step verification. Uploads are limited to 100 MB per file within a team storage quota. AI conversations are kept for up to 1 year by default. Owners and Editors with company access can export a company.

## What is protected, and where

| Data | Where it lives | Protection |
|---|---|---|
| Research, versions, sources, citations, comments, statuses | Shared team service; cached on teammates' computers | Encrypted in transit and at rest on the service; local copies encrypted |
| Uploaded files | Shared team service; downloaded on demand | Same as research; available only to people with company access |
| Private offline drafts | Only the author's computer until shared | Encrypted locally; not backed up by the service until shared |
| AI conversations | Shared team service; recent ones cached locally | Same as research; private unless shared |
| Provider data | Saved in research where terms allow; otherwise cached | Same as research; cache deleted when its permitted period ends |
| Provider and AI service keys | Shared team service only | Never on teammates' computers, in backups readable by teammates, exports or logs |
| Teammate sign-in | Operating system credential store | Keychain on macOS, Credential Manager on Windows |

**Local encryption.** The app encrypts its local data with a key held in the operating system's credential store. Copying the app's data folder to another computer does not make it readable. Researchers never set file passwords.

## Signing in and staying signed in

1. A teammate signs in to the team service with their account. The team decides whether two-step verification is required for everyone, for Owners only, or optional. Owners see who has it turned on.
2. Each computer the teammate uses is listed under **My devices**, with last activity. A teammate can sign out a device remotely; an Owner can sign out any teammate's devices.
3. While online, the app checks access continuously, so permission changes take effect on the next request.
4. While offline, the app works from its encrypted local copy for up to the team's **offline limit**: 7 days by default, adjustable by Owners from 1 to 30 days. After that, research is locked on that computer until it reconnects. Private drafts are kept, not deleted.

## When access ends

| Event | Result |
|---|---|
| Teammate removed from the team | On next connection, the app signs out and deletes that team's local data, including unshared drafts. Their past work stays attributed in history. |
| Access to one company revoked | On next connection, that company's local data and drafts are deleted from their computers. |
| Device signed out remotely, or offline limit reached | Research is locked. A signed-out device deletes local data on next connection. |
| Device lost or stolen | A teammate or Owner signs it out. Data remains encrypted. Unshared drafts on it are lost. |

A computer that never reconnects cannot be reached; the offline limit is what bounds how long its local copy remains usable.

## Deleting and restoring

**Research records.** Changes and removals within a company are already recoverable through version history in 01A.

**Companies.** An Owner can delete a company after typing its name to confirm. It moves to **Deleted** for 30 days: hidden from search, progress, the AI panel and reports, readable only by Owners. An Owner can restore it with its research, history, files, comments and conversations intact. After 30 days it is permanently deleted, along with its files and conversations; remaining copies expire with the backups that contain them.

**Upload limits.** Each file can be up to 100 MB. Each team has a storage quota set by its plan; Owners see usage, and uploads beyond the quota are refused with an explanation, never partially saved.

**Uploaded files.** A file stays as long as any source in the company refers to it, including in history. It is deleted with its company, or when an Owner permanently removes it.

**AI conversations.** Kept until the teammate deletes them or they exceed the team's conversation maximum: 1 year by default, adjustable by Owners from 30 days to unlimited. Owners of affected conversations get 14 days' notice before deletion, as defined in 03B.

## Backups and service recovery

| Item | Rule |
|---|---|
| Frequency and retention | A daily backup kept 30 days; one weekly backup kept 6 months |
| Coverage | All shared research, history, files, comments, shared conversations and team settings. Excludes unshared drafts on teammates' computers and data a provider's terms do not allow to be stored. |
| Protection | Encrypted and stored separately from the live service. Teammates cannot read backups directly. |
| Maximum data loss | Up to one day of shared changes if the live service and its data are lost |
| Restoring | An Owner can request restoring a single company or the whole team to a chosen backup. The current state is kept so the restore itself can be undone. Restores are recorded with who requested them and why. |
| Testing | Restoring from backup is tested on a regular schedule, not only after a failure. |

Version history (01A) and the Deleted area cover everyday mistakes; backups are for service failures and serious incidents.

## Provider and AI data obligations

When a provider's contract ends or its terms require deletion, the affected cached and saved values are removed as defined in 03A, including from local caches on next connection. Backups expire on their normal schedule. The AI service's own retention of prompts and answers must meet the requirements in 03B.

## Team data export

An Owner, or an Editor with access to that company, can export a company's research, including history, sources, citations and files, in an open, documented format, to keep a copy outside the service or move to another system. Exports exclude provider data whose terms do not allow it, and never include keys. Each export is recorded with who made it and when.

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 7 · Secure this file | Protecting confidential research, and the distinction between preventing edits and keeping content confidential | Permissions (01A) control editing; encryption and access control keep it confidential. No file passwords. Backups, offline limits and deletion recovery are new. |

## Legal and compliance

Privacy and data-protection obligations depend on where the team and its members are located and what data is stored. This document does not assess them. Review applicable requirements before the app is offered to other teams.

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| D01 | Copy the app's local data folder to another computer and open it. | Research cannot be read. |
| D02 | Search local app data, logs, exports and backups for provider or AI keys. | No key appears. |
| D03 | Work offline for 7 days and one hour with the default limit. | Research locks after 7 days; drafts are kept; reconnecting and signing in unlocks it. |
| D04 | An Owner changes the offline limit to 2 days. | Applies to every computer at its next connection. |
| D05 | Remove a teammate who has unshared drafts, then their computer reconnects. | The app signs out and deletes that team's local data. Their earlier shared work remains attributed. |
| D06 | Sign out a lost device remotely. | It cannot access research again; it deletes local data if it reconnects. |
| D07 | An Owner deletes a company, then restores it on day 29. | Research, history, files, comments and conversations return intact. Both actions are recorded. |
| D08 | A deleted company reaches day 31. | It cannot be restored from the Deleted area. |
| D09 | An Editor tries to delete a company. | The action is unavailable. |
| D10 | Restore one company from a backup taken 3 days ago. | Only that company changes. The pre-restore state can be recovered. The restore is recorded. |
| D11 | A team requires two-step verification, and a teammate without it signs in. | They must set it up before accessing research. |
| D12 | Export a company that includes provider data not licensed for export. | The export completes without that data and lists what was excluded. |
| D13 | Upload a 120 MB file, then a 90 MB file when the team is 50 MB below its quota. | Both are refused with the reason; nothing is partially saved. |
| D14 | An Editor with company access exports it; a Viewer tries. | The Editor's export succeeds and is recorded; the Viewer cannot export. |
| D15 | A conversation reaches 351 days under the default maximum. | Its owner is notified that it will be deleted in 14 days. |

## Open questions for related features

- **Architecture:** Choice of hosting and backup services that meet these rules, and how the service encrypts and separates teams.
- **20 · Research reports:** Reports are a separate, permission-checked output; how they are shared outside the team.
