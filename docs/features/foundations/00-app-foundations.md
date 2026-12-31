# 00 | App foundations

**Approved · Windows and macOS · Builds on** [**01A**](../workspace/01a-team-collaboration.md) **(roles and history),** [**03A**](../workspace/03a-financial-data-providers.md) **(team service and keys),** [**03B**](../workspace/03b-ai-research-chat.md) **(AI service) and** [**04**](../workspace/04-data-protection-and-recovery.md) **(protection, sign-in and offline limits) · Open technical decisions in** [**decisions**](../../decisions.md#open-decisions)

## Purpose

Define the groundwork every feature depends on: the app window and navigation, supported computers, accounts and teams, the shared team service, sync, local storage, settings, errors and diagnostics, installation and updates, accessibility, formats and performance. Features 01 to 20 assume these foundations and do not repeat them.

This document states requirements and acceptance criteria only. Technology choices, such as the desktop framework, hosting and sync design, belong to the design phase and are listed under [Open design decisions](#open-design-decisions).

**Confirmed:** Windows 11 and the three most recent macOS versions. Email and password sign-in, with optional Microsoft and Google work-account sign-in, and two-step verification as in 04. A person can belong to several teams and switch between them. Updates download automatically and install on restart, and security fixes can be required. Crash reports and diagnostics are off by default; each teammate can opt in, and they never include research, company names or keys. The performance targets are approved as written. A Microsoft or Google work-account sign-in that uses its own two-step verification meets the team's two-step requirement.

## Topics in this feature

Foundations are not research topics and do not count toward research progress in 02.

| Area | Covers |
|---|---|
| App shell and navigation | Main window, sidebar, panels, search, multiple windows and shortcuts |
| Desktop requirements | Supported systems, display, appearance and platform conventions |
| Accounts, teams and sign-in | Creating teams, invitations, switching teams, sign-in methods and leaving |
| Shared team service | What the service must guarantee for every feature |
| Sync and offline work | How changes move between computers, building on 01A and 04 |
| History and attribution base | One versioning rule for every research record |
| Local storage | What is kept on each computer and how |
| Settings | Personal, team and company settings, including every adjustable limit |
| Notifications | In-app notices and account emails |
| Errors, logs and diagnostics | Messages, protection of unsaved work, logs and opt-in crash reports |
| Installation and updates | Signed installers, automatic updates and required versions |
| Accessibility | Keyboard, screen readers, contrast, scaling and charts |
| Language and formats | Language, numbers, dates, time zones, currencies and units |
| Performance | Speed and availability targets |

## App shell and navigation

| Part | Requirement |
|---|---|
| Top bar | Team switcher, global search, sync status and account menu |
| Sidebar | Company library, recent companies and favourites; only companies the teammate is granted (01A) |
| Company view | Dashboard (19) first, then research areas and topics grouped as in 02, with each topic's status |
| Right panel | One panel that switches between AI chat (03B), comments (01A) and the inputs panel (19) |
| Global search | Opens with Ctrl+K on Windows or Cmd+K on macOS; searches granted companies by name or ticker, and topics, as in 01 |
| Sync status | Shows Online, Offline or Syncing, the time of the last successful sync, and the days remaining before the offline limit in 04 |

**Windows.** A company can open in its own window, so two companies can be side by side. The app restores open windows, their size and position, and the last-viewed topic on restart.

**Shortcuts.** Common actions have keyboard shortcuts that follow each system's conventions (Ctrl on Windows, Cmd on macOS), and a shortcut list is available from the help menu.

## Desktop requirements

| Requirement | Detail |
|---|---|
| Supported systems | Windows 11, and the three most recent major macOS versions; support for an older version ends when it leaves this window |
| Appearance | Light and dark appearance follow the system, with a personal override |
| Displays | Sharp on high-resolution displays and across monitors with different scaling |
| Conventions | macOS uses the menu bar and standard menus; Windows uses the window's own menu or command bar; standard copy, paste, undo and close behaviour on both |
| Same features | Every feature works the same on both systems; differences are limited to platform conventions |

## Accounts, teams and sign-in

**Creating a team.** Any signed-in person can create a team and becomes its first Owner. Teams are fully separate: no research, members, settings or keys are shared between teams.

**Invitations.** Owners invite by email. An invitation expires after 7 days and can be resent or cancelled. Joining a team gives no company access until an Owner grants it (01A).

**Several teams.** One account can belong to several teams. The team switcher changes the whole app to the chosen team; each window belongs to one team, and the window title shows which. Local data, offline limits and settings are kept per team, so removal from one team deletes only that team's data on the computer (04).

**Sign-in methods.**

| Method | Rule |
|---|---|
| Email and password | Always available unless an Owner turns it off for the team |
| Microsoft or Google work account | Available when an Owner allows that method for the team |
| Two-step verification | The team's requirement from 04 applies to every member. For email and password, the app asks for its own second step. A work-account sign-in meets the requirement when that account uses its own two-step verification; if the app cannot confirm this, it asks for its own second step. Owners see each member's method and two-step status |

Sign-in tokens are held in the system credential store, as in 04. Password reset and account changes go through email.

**Leaving and account deletion.** A member can leave a team, and an Owner can remove a member, with the effects in 04. The last Owner cannot leave until another member accepts ownership (01A). When an account is deleted, its sign-in and contact details are removed; past work stays attributed using the display name recorded at each save (01A), marked as a former member.

## Shared team service

Every feature relies on one shared team service per deployment. Whatever its design, it must:

- check the signed-in member and their current company access on every request, and never rely on the app to enforce access;
- accept saves only against the version the teammate opened, as in 01A, and assign the version number and timestamp;
- hold provider and AI keys and make every provider and AI call (03A, 03B), so keys never reach computers;
- record research history, access events and settings changes;
- provide the backups, recovery and retention in 04;
- keep each team's data separate;
- limit request rates per member and per team to protect provider allowances (03A).

## Sync and offline work

Collaboration is saved, not live co-editing (01A).

- While online, changes saved by others appear without restarting, within the performance target below.
- On reconnecting, the app fetches everything that changed since its last sync before letting the teammate share drafts.
- Offline drafts, conflicts and review before sharing follow 01A; offline limits and locking follow 04.
- The sync status in the top bar is always visible, and a local save is never shown as shared.

## History and attribution base

Every research record in features 01 to 20, including notes, figures, statuses, models, multiples, snapshots, chart notes and report drafts, is saved through one versioning mechanism that records what 01A requires: author, time, version, change and reason. No feature may store research outside it. Records that are frozen by design, such as published reports (20), valuation snapshots (18) and imported filings (11, 14), are versioned once and then read-only.

## Local storage

| Kept on the computer | Rule |
|---|---|
| Cached research and files the teammate opened | Encrypted as in 04; per team |
| Private offline drafts | Encrypted; never sent until shared (01A) |
| Provider data | Only where its terms allow caching (03A) |
| Settings and window layout | Per teammate and team |
| Logs | Local, rotated, without research content (see below) |

The app never stores provider or AI keys locally. Updating the app keeps local data and unshared drafts.

## Settings

| Level | Who changes it | Examples |
|---|---|---|
| Personal | Each teammate | Appearance, layout (19), number and date formats, diagnostics opt-in, notification preferences |
| Team | Owners | Sign-in methods, two-step requirement, offline limit, retention, assistant and web search on or off, provider and AI keys, and every adjustable limit in the feature specs |
| Company | Editors and Owners with access | Peers (13), team reference model (15), valuation settings; these live inside their features |

All team-level adjustable limits appear on one **Team limits** page, each with its default, its current value, the feature it belongs to and who last changed it. Changes to team settings are recorded with who, when, and the old and new value.

| Limit | Default | From |
|---|---|---|
| Offline limit | 7 days (1 to 30) | 04 |
| AI conversation retention | 1 year (30 days to unlimited) | 03B, 04 |
| Revenue check difference | 5% | 10 |
| Ownership concentration | Top holder 20%, top ten 50% | 11 |
| Price freshness | 7 days | 13 |
| Red-flag check limits | 10 points, 20 points | 14 |
| Terminal share warning | 75% | 17 |
| Methods spread warning | 2× | 18 |

New adjustable limits added by later specs join this page.

## Notifications

In-app notices only, shown in the app and summarized in "Since your last visit" (19). The app sends email only for account matters: invitations, sign-in and security, and password reset. It never emails research content.

## Errors, logs and diagnostics

**Messages.** Every error says, in plain words, what happened, whether any work was lost, and what the teammate can do next. Messages never show raw technical codes alone.

**Unsaved work.** Typed but unsaved changes are kept in the encrypted local draft store continuously, so a crash, power loss or forced update does not lose them. On restart the app offers to recover them.

**Logs.** The app keeps local technical logs for troubleshooting. Logs never contain research content, company names or tickers, file contents, AI questions or answers, provider data, passwords, tokens or keys. A teammate can export a log bundle, preview it, and send it to support themselves.

**Crash reports and diagnostics.** Off by default. Each teammate can opt in from personal settings and opt out at any time. Reports follow the same exclusions as logs and say what they contain.

## Installation and updates

- Installers are signed for Windows and signed and notarized for macOS, so neither system warns about an unknown developer.
- Installation does not require administrator rights where the system allows a per-user install.
- Updates download automatically in the background and install on the next restart; the teammate sees what changed.
- The team service can require a minimum app version for security fixes. Below it, the app explains why and offers to update, and will not connect to the service until updated; offline work continues within the offline limit (04).
- An update never discards local data or unshared drafts, and migrates local data when its format changes.

## Accessibility

- Every action can be done with the keyboard, with a visible focus indicator.
- Screens work with VoiceOver on macOS and Narrator on Windows, with labeled controls and tables.
- Text and controls meet the contrast levels of WCAG 2.2 AA, and the interface remains usable with text enlarged to 200%.
- Colour is never the only signal: flags, warnings, statuses and chart series also use text or shape.
- Every chart can be shown as a table.
- Motion and animation respect the system's reduced-motion setting.

## Language and formats

- The interface is in English at first, with all text kept separate from code so other languages can be added later.
- Numbers and dates follow the computer's regional settings, with a personal override.
- Times are stored by the team service in UTC and shown in local time.
- Amounts always show their currency and units, following the rules in 09.

## Performance

Targets on a typical supported computer with the company already cached:

| Action | Target |
|---|---|
| Start to a usable window | 3 seconds |
| Search results while typing | 1 second, for a library of up to 5,000 companies |
| Open a company | 2 seconds |
| Recalculate a forecast model (15) with quarters and three scenarios | 0.5 seconds |
| Sensitivity grid and ranked chart (17) | 2 seconds |
| A teammate's saved change appears for others online | 30 seconds |
| Team service availability | 99.5% per month, excluding announced maintenance |

## Rules and edge cases

| Situation | Rule |
|---|---|
| App version below the required minimum | Explains why, offers the update and does not connect; offline work continues within the limit |
| Sign-in method turned off by an Owner | Members using it are asked to switch method at next sign-in; no data is lost |
| Invitation expired | The link explains that it expired and who to ask |
| Same account signed in on several computers | Allowed; each appears under My devices (04) |
| Window open on a team the member was removed from | The window closes on next connection and that team's local data is deleted (04) |
| Unsupported system version | The installer explains the supported versions and does not install |
| Crash while typing | Unsaved changes are offered for recovery on restart |
| Team service unreachable | The app works offline within the limit and shows the sync status |

## Open design decisions

These belong to the design phase and are not decided here:

- Desktop framework and how the C++ core and React interface connect (Qt 6 with Qt WebEngine and WebChannel is a candidate).
- Local database and encryption approach.
- Shared team service architecture, hosting and data location.
- Sync design meeting the save, conflict and offline rules in 01A and 04.
- Identity and sign-in implementation, including work-account sign-in.
- Installer, signing and update tooling.
- Crash-reporting service, if diagnostics are used.
- Chart, PDF and Word export components.
- Visual design system, layouts and screen designs.
- Test approach for both systems.

The global data provider, AI and web search services, and first-release scope remain open in [Product decisions](../../decisions.md#open-decisions).

## Acceptance criteria

| ID | Criterion |
|---|---|
| Z1 | The app installs and runs on Windows 11 and the three most recent macOS versions, and the installer refuses unsupported versions with an explanation |
| Z2 | Installers are signed, and notarized on macOS, and install without system warnings |
| Z3 | The top bar always shows the team, search, account menu and sync status with last sync time and offline days remaining |
| Z4 | Ctrl+K or Cmd+K opens global search over granted companies only |
| Z5 | A company can open in its own window, and windows, sizes and last-viewed topics are restored on restart |
| Z6 | Anyone can create a team and becomes its first Owner; invitations expire after 7 days and give no company access by themselves |
| Z7 | One account can belong to several teams; switching changes the whole app, and each window shows its team |
| Z8 | Email and password sign-in works; Microsoft and Google work-account sign-in work when an Owner allows them; the team two-step requirement applies to every method |
| Z9 | Deleting an account removes its sign-in and contact details while past work stays attributed as a former member |
| Z10 | The team service rejects a request for a company the member is not granted, even if the app sends it |
| Z11 | Every research record in features 01 to 20 has attributed version history |
| Z12 | No provider or AI key exists on any teammate's computer |
| Z13 | The Team limits page lists every adjustable limit with default, current value, feature and last change |
| Z14 | The app sends email only for invitations, sign-in, security and password reset |
| Z15 | Every error message states what happened, whether work was lost and what to do next |
| Z16 | After a forced quit while typing, the app offers to recover the unsaved changes |
| Z17 | Logs and crash reports contain no research, company names, tickers, file contents, AI text, provider data, passwords, tokens or keys |
| Z18 | Crash reports and diagnostics are off until the teammate opts in |
| Z19 | Updates download automatically, install on restart and keep local data and unshared drafts |
| Z20 | Below the required minimum version the app does not connect to the service but offline work continues |
| Z21 | Every action is possible with the keyboard, works with VoiceOver and Narrator, and meets WCAG 2.2 AA contrast |
| Z22 | Every chart has a table view, and no status or flag relies on colour alone |
| Z23 | Numbers and dates follow regional settings with a personal override, and times show in local time |
| Z24 | The performance targets in the table are met on a typical supported computer |
| Z25 | A work-account sign-in with confirmed two-step verification meets the team requirement without a second app step; otherwise the app asks for its own |

## Open questions for related features

- Design phase: every item under Open design decisions.
- First release: which foundations are needed for the first features chosen.
