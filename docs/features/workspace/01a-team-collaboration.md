# 01A | Team collaboration

**Approved · Windows and macOS · Extends [01, Company workspace](01-company-workspace.md)**

## Purpose

Let teammates work on the same company without losing edits or losing track of who changed what. A researcher should be able to open any saved version, see the person responsible for each change, and compare it with the previous version without modifying shared research.

**Confirmed:** Owner, Editor and Viewer roles; access only to granted companies; attributed version history; private offline drafts reviewed before sharing; comments with replies and resolution. This is saved collaboration, not live co-editing.

## Access by company

Invite a teammate to the team, then explicitly grant access to one or more companies. Membership alone shows no research. A creator receives access to the company they create. Assign Editor or Viewer separately for each company. The same person can edit one company and view another.

| Action | Owner | Editor | Viewer |
|---|:---:|:---:|:---:|
| Read a granted company's research, history and discussions | Yes | Yes | Yes |
| Start a thread or reply | Yes | Yes | Yes |
| Resolve or reopen a discussion | Yes | Yes | No |
| Edit research, share a draft or verify a company match | Yes | Yes | No |
| Restore an earlier revision as a new version, with a reason | Yes | No | No |
| Manage team membership and company grants | Yes | No | No |

**Owner scope:** The Owner manages permissions. Reading or changing company content still requires a company grant. Record grants, changes and removals with the acting person, affected member, company, previous and new access, and time. Keep these events separate from research history. Prevent removal of the last Owner until another accepts ownership.

**Visibility:** Apply the same access rule to search, recent items, linked peers, history, comments, reports and AI evidence. A public provider match must not reveal that another teammate has a restricted profile. If adding or linking would collide with a restricted record, do not create a duplicate or expose its details. Offer a neutral message directing the user to the Owner.

## How a teammate works

1. **Open research.** Select a granted company. Each record, such as a company profile or a research note, shows its current version, last editor and save time. A Viewer sees discussion controls but no research editing controls.
2. **Save changes.** Review the changed fields, optionally explain why, and select **Save to team**. The shared service checks current access and the version originally opened before accepting the change. Show the confirmed version only after acceptance.
3. **Inspect history.** Open **History** on a record or **Company activity** across accessible records. Filter by person, record or date. Select a version to see what changed and who saved it. Compare two versions without replacing the current one.
4. **Discuss evidence.** Attach a comment to the record or a specific field at a specific version. Reply in the thread. An Editor or Owner can resolve or reopen it. Keep the original context visible after later edits.
5. **Recover an earlier value.** An authorized Owner compares a historical version with the latest one, records a reason and confirms **Restore as new version**. No past version is overwritten.

## Who changed what

Illustrative history for a single company profile. Each row is a completed team save, not a keystroke or a local draft.

| Version | Saved by | Time (UTC) | Change | Origin |
|---|---|---|---|---|
| 1 | Ari | 09:00 | Primary market set to Industrial; peer list empty | Created |
| 2 | Bea | 09:12 | Primary market: Industrial → Medical | Edited from 1 |
| 3 | Ari | 09:18 | Peer list: empty → Example Co | Reconciled draft based on 1 against 2 |
| 4 | Chen | 09:30 | Peer list: Example Co → empty | Restored 2 over 3; peer added in error |

At version 3, **Last changed by** on the primary market still shows Bea at version 2, even though Ari saved version 3. After the restore, Chen owns the peer removal at version 4. Bea remains the author of version 2. Comparing 1 and 4 shows the net market change; the timeline still shows the addition and removal of the peer.

### Required records and outputs

| Record | Minimum information | What the user sees |
|---|---|---|
| Company access | Team, company, stable member identity, role, grant status and access events | Allowed actions and an Owner-visible access history |
| Research version | Company, record, version number, preceding version, authenticated author ID, display name at save, service timestamp, action, reason if supplied | An ordered timeline with who, when and why, including former members |
| Change detail | Stable field or row identity, previous and new values, changed units, period and source references where relevant | Before-and-after values for additions, edits and removals; last change per field |
| Reconciliation or restore | Original draft base or restored version, latest version reviewed, resulting version, restoring or resolving member | Links to the relevant versions without reassigning authorship |
| Private draft | Member, device, company, record, base version, proposed changes and local edit time | A clearly marked **Private draft** shown only to its author |
| Discussion | Thread, company, record, optional field, anchored version, author and time for each message, replies and status events | Conversation, original context, resolver or reopener and time |

Use a stable member identity even if names change or two teammates have the same name. A departed member's work stays attributed in authorized history. Show local date and time with zone and make the UTC timestamp available. Use the shared save order, not a device clock, to order versions.

## Save, conflict and offline rules

| Situation | Required behavior |
|---|---|
| First save or ordinary edit | Start at version 1 per record. Each accepted change advances that record by one. Save all changed fields and their attribution together. No change, no new version. |
| Two editors started from the same version | Accept the first valid save. Show the second editor the original, latest and proposed values, with the latest author and time. Keep their draft. They must explicitly reconcile and resubmit against the latest version. |
| Record changes again during review | Repeat the comparison against the new latest version. Apply the same check to a restore. Never silently overwrite someone else's work. |
| Save response is lost | Show **Confirmation pending**. Check whether the original save succeeded before retrying. One submitted change must not create duplicate versions. |
| Connection drops | Keep edits private on that device. Show the last known shared version and time. Do not treat a local save as shared, or allow offline permission changes, restores or shared discussion updates. |
| Connection returns | Recheck access and fetch the latest version. Show a preview even if nothing changed remotely. Offer **Share**, **Keep private** or **Discard**. Never publish automatically. |
| Permission changes | A downgrade to Viewer blocks sharing. Full revocation hides the record, its drafts and discussions on the next access check. Block pending writes. A disconnected device cannot know about a new revocation immediately; offline access expiry and cleanup belong to 04. |
| Earlier version restored | Restore only the chosen research record, not access permissions, comments or other records. Record who restored it, when, why and which version was used. If the contents are identical, show no change. |

Comments, replies, resolutions and access changes have their own attributed events. They do not increment a research version. If a referenced field changes or disappears, label the thread with its original version rather than moving it to another field. The AI panel cannot save, restore, post comments or act as a teammate.

## Relationship to the research workflow

No workbook step supplied team collaboration or version history. This new capability applies to the company settings adapted from steps 1 and 4, the shared notes and progress discussed in 02, and later research records. It extends the conflict and cross-platform requirements in 01 without changing financial calculations. A revision is a record of an edit, not a backup of the whole library.

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| T01 | Grant a teammate Editor on A, Viewer on B and no access to C. | They can edit A, read B and cannot discover team content for C through search, direct links, peer references, reports or AI. |
| T02 | Edit two fields and remove a peer in one save. | One version identifies the author, time and previous version. It shows both field changes and the removed row, with before-and-after values. |
| T03 | Repeat the illustrated four-version sequence. | At version 3, the market points to Bea and the peer to Ari. Version 4 identifies Chen's restore and links to Bea's version 2. All four versions remain inspectable. |
| T04 | Two editors save against the same version on Windows and macOS. A third save lands during reconciliation. | Each stale submission prompts a fresh comparison. Drafts survive and no accepted change disappears silently. |
| T05 | Edit offline, restart on the same device and reconnect after another member edits. | Only the author can see the recovered draft. Reconnection shows the conflict. No team save occurs until explicit review and confirmation. |
| T06 | Revoke access while an editor is offline, then reconnect. | No draft is submitted. On revalidation, research, drafts and comments become inaccessible and pending saves are rejected. |
| T07 | Two people share a display name. One later leaves the team. | History distinguishes their identities, preserves past attribution and prevents further access by the removed member. |
| T08 | A Viewer replies to a field comment. An Editor changes the field, resolves the thread and reopens it. | The original version remains linked. Each discussion action identifies its actor and time. Only the research edit advances the record version. |
| T09 | Retry after a lost acknowledgement, then submit unchanged values. | The original accepted save has one version. Neither the retry nor the unchanged submission creates another. |
| T10 | An Editor attempts a restore or a Viewer attempts a research save. | Both operations are refused even if initiated from a previously open screen. Research and history remain unchanged. |

## Open questions for related features

- **04 · Data protection:** How long may a device work offline, and how are private drafts, revision history and backups protected, retained and cleared?
- **03A and 03B · Providers and AI:** Which evidence can be shared in discussions or used by the AI panel under the applicable permissions and provider terms?
- **Architecture:** Which shared service and synchronization design will support the approved behavior on both platforms?
