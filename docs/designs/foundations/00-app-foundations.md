# 00 | App foundations

**Approved · App foundations only · 31 December 2026**

**Build amendment 1.** Sections [1.1](#11-implementation-scope) and [1.2](#12-build-order-and-environments) define the work and its order. [Section 4](#4-identity-and-access) assigns the browser pages. Sections 7, 9 and 10 clarify the existing limits, retention, reference machines and dependency versions. The specification and its acceptance criteria are unchanged.

**Build amendment 2 · Approved.** The ten identity and team decisions and three assumptions for 00 are recorded in [build steps 2 and 3](#12-build-order-and-environments), [account and device screens](#22-screen-and-interaction-map), [identity and access](#4-identity-and-access) and [notices and security emails](#7-settings-notices-and-support).

**Build amendment 3 · Approved.** [Section 4](#common-password-list) identifies the service's common-password list and matching rule. [Section 10](#10-technology-and-license-references) records the source and license.

**Build amendment 4 · Approved · 1 January 2027.** [Section 4](#device-sessions) covers signing in again on the same installation, [section 6](#6-synchronization-offline-access-and-recovery) covers other devices after account deletion, and [section 7](#account-email-wording) records the reviewed wording of all 14 account emails.

**Build amendment 5 · Approved · 1 January 2027.** Step 3 decisions: [what step 3 leaves for later](#12-build-order-and-environments), the [service address](#32-service-boundary), the [SQLCipher crypto providers](#51-logical-records), [format overrides and team limits](#7-settings-notices-and-support), [log fields](#errors-and-diagnostics) and the [OpenSSL references](#10-technology-and-license-references). The user settled the AI conversation lifetime's one-month floor and maximum in the design chat.

**Build amendment 6 · Approved · 1 January 2027.** [Step 4: shared changes](#step-4-shared-changes) records the four decisions and five build assumptions for 00 only.

**Build amendment 7 · Approved · 1 January 2027.** [Step 3 screen text](#step-3-screen-text) records the reviewed wording, including the Feature column and the two approved rules for work status and removal messages.

**Build amendment 8 · Approved · 1 January 2027.** [Theme, name and app icon slot](#amendment-8-theme-name-and-app-icon-slot) make the shell take its colours from a per-app theme, use the Millsway name and reserve an app icon slot. [Section 4](#4-identity-and-access) notes that the account and team service is shared, and the [account emails](#account-email-wording) say “Millsway”. The specification, its acceptance criteria and the Millsway Analyst look are unchanged.

[Design index](../README.md) · [Approved spec](../../features/foundations/00-app-foundations.md) · [Spec at 535b6c4f8c918bed27b1f207e72ffe4b998be149](https://github.com/ChibikeEchendu1/stock-research-desktop/blob/535b6c4f8c918bed27b1f207e72ffe4b998be149/docs/features/foundations/00-app-foundations.md) · [Screen studies](00-app-foundations.html) (download and open locally)

**The central promise:** a researcher always knows which team and company they are viewing, whether their work is private or shared, and how to recover it. Opening a second window, losing connectivity or installing an update must not change any of those answers silently.

This design covers feature 00 only. [01](../../features/workspace/01-company-workspace.md), [01A](../../features/workspace/01a-team-collaboration.md), [02](../../features/workspace/02-guided-research-and-progress.md), [03](../../features/workspace/03-sources-and-evidence.md), [03A](../../features/workspace/03a-financial-data-providers.md), [03B](../../features/workspace/03b-ai-research-chat.md), [04](../../features/workspace/04-data-protection-and-recovery.md), [19](../../features/reviewing/19-research-dashboard-and-chart-notes.md) and [20](../../features/reviewing/20-research-reports.md) supply constraints, not additional build scope.

## 1. Decisions and boundaries

| Area | Selected foundations direction | Consequence |
|---|---|---|
| Desktop | Shared C++ core, React and TypeScript; WebView2 on Windows, WKWebView on Mac | Two thin native hosts, one UI and command contract. Test both engines; do not embed a second browser or require Qt. |
| Local state | SQLCipher Community Edition; device-bound keys in the OS credential store | No plaintext research cache, renderer database or provider secrets. |
| Shared state | ASP.NET Core 10 service and PostgreSQL 18 | One authoritative writer for each team; server checks identity, access and revisions. No direct desktop database connection. |
| Deployment | Portable service; hosting provider and data region intentionally deferred by the user | Local development with synthetic data. No real deployment until locations for primary data, files, logs, keys and backups are explicitly approved. |
| Distribution | Microsoft Store on Windows; signed and notarized download on macOS | Normal OS consent is acceptable. Unknown-developer, signature, trust or malware warnings fail release. |
| Experience | Balanced workspace, restrained blue, readable notes, compact financial tables | Both appearances, keyboard-first operation, one right-hand panel, no trading controls or recommendations. |
| Switching and verification | Confirm once, close old team windows and restore destination windows. Authenticator app plus single-use recovery codes when a second step is needed. | No mixed-team desktop; no duplicate second step with confirmed work-account MFA. |

**Foundations design:** the layouts, protocols, timing budgets, identity components, sync strategy, diagnostic collector, export contracts and test fixtures below define the shared infrastructure. Examples of later features do not approve their designs.

**Foundations owns** the runtime, install/update path, accounts and team lifecycle, session policy, windows, navigation and panel slots, component rules, durable drafts, versioning and synchronization services, settings registry, notices, operational controls and test harnesses. A registered feature declares its route, permissions, record schema and version, translations, optional commands, limits, panels and fixtures. Registration never grants access. A missing feature is absent from menus and search; a stale saved route falls back to the library with an explanation. Use a test-only sample record, chart and panel to exercise the contracts until the owning features are approved.

**Later features own** company matching and imports, editing and comparing actual research, discussions, progress, AI, charts, calculations, reports and the recovery administration screens. Do not ship fake data or disabled promises in their place. Foundations is never a research topic. No global data provider, AI/search vendor, release bundle, cloud purchase or account registration is selected here.

### 1.1 Implementation scope

**00 delivers a working desktop and local team service using synthetic data, not a public release.** Build the shared behavior in sections 2–8 in the order below. Use test doubles only at external boundaries or for features not yet built. The following splits govern where the work stops.

| Area | Build and demonstrate in 00 | Work that waits |
|---|---|---|
| Accounts and access | Real password, verification, recovery, invitation and team flows. Implement both work-account adapters; exercise them with a local test issuer and capture account mail locally. | Before release: authorized Microsoft and Google tenants, callback registration and real mail delivery. Never ship the test issuer. |
| Backup and restore | Implement the worker, schedule, encrypted database and object backups, change archiving, retention, alerts and audited restore/undo. Restore into an isolated database first; import only the authorized company or team. Test both scopes, deletion filtering, rollback and unrelated-team isolation with local PostgreSQL and a separate test store. | Deployment: provision isolated storage, recovery credentials, replication, monitoring and scheduled drills. Feature 04 owns the Owner-facing restore screens and Deleted area. |
| Diagnostics | Implement the opt-in client, local preview/export, first-party `POST /v1/diagnostics`, schema rejection and expiry job. Test opt-out and the 30-day cutoff against the local service. | Deployment: approve location and operator, enable the production endpoint and verify retention. No live uploads from development or CI. |
| Installation and updates | Build MSIX and Mac packaging definitions, compile both real adapters (StoreContext and Sparkle 2), implement the signed minimum-version check, staging, restart and migration. Exercise success, interruption and failure with isolated test trust and simulated channel responses. | Release: Store identity, Developer ID, signing, notarization, live feeds and delivery. Prove a real upgrade on clean supported devices. A simulated update is not Z19 sign-off. |
| Charts and output | Build the ECharts/table control and the typed export projection, permission checks at queue and retrieval, and cancellation/cleanup contract. Use a test renderer; expose no report command. | Feature 20 implements the PDF and Word renderers, print templates and report workflow. No Chromium installation in 00. Feature 04 owns its separate company export. |
| Research and integrations | Exercise search, grants, versioning, sync, panels and service-only connector boundaries with registered test records, files, series and synthetic credentials. | Each approved feature supplies its real records, views, calculations, connectors and conformance tests. No live provider, AI or web search integration in 00. |

### 1.2 Build order and environments

**Start condition.** The build chat must first find the unchanged approved spec and re-approved design on `main`, pass its detail check and receive the user's separate **go**. Only then may it install the three authorized free developer tools on this Mac: **CMake, .NET 10 SDK and PostgreSQL 18**. Ask before installing other tools. No purchases, external registrations, production credentials or deployment.

**Repository layout.** `desktop/{core,macos,windows,ui}` holds the coordinator, hosts and React UI; `service/{api,domain,storage,worker}` holds the API and browser pages, shared rules, persistence and jobs. Put versioned message and API schemas in `contracts/`, cross-component fixtures in `tests/`, distribution definitions in `packaging/` and Windows automation in `.github/workflows/`.

| Step | Implement in order | Evidence before moving on |
|---|---|---|
| 1. Build and contracts | Pin dependencies, define bridge/API envelopes and errors, build both hosts, bundled UI, API, worker and migration harness. | Both hosts compile, validate the bundled assets and reject invalid messages in tests; a fresh local service migrates an empty database. |
| 2. Identity and team isolation | Service, browser pages, native sign-in and OS credential store. Version check before connection, device sessions, memberships, grants, team policies, audit and account mail. | Automated tests exercise the service, browser pages, native sign-in and credential store. Prove team isolation, no company grant on joining, enrollment, recovery and revocation. |
| 3. Protected workspace | SQLCipher, accessible shell, React account, device and team administration screens, settings, formats, search, panels, window restoration, team switching, durable drafts and local errors/logs. | Restart after forced quit, recover a private edit and switch teams without exposing the old view. |
| 4. Shared changes | Versioned saves, receipts, history, file access, notices, sync, leases, conflicts, purges and service-side connector controls. | Two clients see a save, reconcile a lost reply and a concurrent edit, and enforce revocation before replay. |
| 5. Operational paths | Complete the backup, diagnostics, update and output work in section 1.1. | Demonstrate restore and undo, consent withdrawal, blocked outdated client, interrupted migration and denied output after revocation. |
| 6. Integrated checks | Run section 9 against the assembled build. Record each Z1–Z25 result, environment, evidence and outstanding dependency. | All in-scope checks pass. Separate failed checks from work explicitly awaiting release, deployment or a named feature. |

**What step 3 leaves for later.**

- Sync and offline leases arrive in step 4. Until then the top bar shows “Never synced · No offline access”, and the app is Locked whenever it is offline without a lease. Owners can already change the offline limit, and each change is saved and audited, but it takes effect from step 4.
- Step 3 exercises drafts on the test-only sample record. **Save to team** arrives in step 4.
- Settings for features not yet built stay hidden: connector state, the assistant and web search switches, and storage usage.
- The build chat drafts the explanation for each [team limit](#team-limits) and sends it to the design chat for review.
- The notices bell arrives in step 4. Diagnostics preview and export arrive in step 5.

**Each step:** build and test on this Mac, including native WKWebView. Build and test Windows through GitHub Actions on standard GitHub-hosted Windows runners (`windows-2025` x64 and `windows-11-arm` ARM64). Compile natively and run the core, storage, UI and bridge tests as each component lands on both architectures; add packaging checks in step 5. Run PostgreSQL integration locally on the Mac. Use synthetic fixtures, read-only repository permissions and no production secrets. Record image and tool versions. A missing runner or failed required job blocks the step; do not substitute a Mac-only pass.

**Implementation complete is not release approval.** Run host smoke tests where an interactive desktop is available. Windows Server CI is not Windows 11 desktop certification. Record unavailable interactive checks as **not yet verified**. Require supported-device installation, signing, real channels, screen readers, mixed displays, real work accounts and reference-machine evidence before claiming those passes. Repeat cross-feature checks as each feature registers.

For **Z24**, measure startup, search, cached open and two-client visibility now with fixtures. Run the real company view when available, forecast with 15 and sensitivity with 17. Build and test the availability probe locally now; only an observed deployment month can establish 99.5%. Never mark the whole criterion passed from partial timings.

#### Step 4: shared changes

**Amendment 6 · Approved.** The decisions cover [offline lease trust](#step-4-lease-trust), [in-app notices](#step-4-notices), [files](#step-4-files) and [service-side connector controls](#step-4-connectors). The five build assumptions are:

| Assumption | Scope in 00 |
|---|---|
| A1 | Register the sample record type on the service only in Development and Test. Include text, a number with a unit, a date and a small table so save review shows field changes, row changes, removed rows and units. |
| A2 | Seed test companies and grants through fixtures. The company-creation API belongs to 01. |
| A3 | Do not prune the change log in 00. Return `410` for a sync cursor only after a restore or when it comes from another deployment. |
| A4 | Build the history service API and a test-only history view for the sample record. The production history screen belongs to 01A. |
| A5 | Build save review, sync detail and the notices list from sections 2.2, 5.2 and 6, the conflict study and existing components. There are no separate screen studies for these views. The build chat drafts their text, including notice labels, for the design chat to review. |

## 2. The workspace

### 2.1 Window anatomy

```text
Native title:  Northwind Research  /  Alder Works  /  Products and services
+-------------------+------------------------------------+-------------------------+
| Northwind     v   | Search companies and topics  Ctrl K | Online  10:42  7d  Me v |
+-------------------+------------------------------------+-------------------------+
| Company library   | Alder Works    ALD / Exchange A v  | Inputs | Comments | Ask |
| Favourites        | Business / Products and services    | Selected figure         |
| Recent companies  | ---------------------------------- | Basis, period, source   |
|                   | Topic heading          In progress | Latest author and time  |
| Dashboard         | Guidance / structured fields       | Go to record            |
| Research areas    | Table or notes                     |                         |
|   Topic + status  |                                    |                         |
|                   | Private draft       Review changes |                         |
| Settings / Help   |                                    |                         |
+-------------------+------------------------------------+-------------------------+
```

All names and values in the screen studies are fictional. The diagram shows the shared surfaces, not the final contents of any feature. The native title includes the team in every signed-in window. In locked windows use a neutral title and suppress company names, thumbnails, results and notifications. On narrow preview panels the static studies lay out the drawer and inspector content inline for review; the actual app uses the overlays below.

| Surface | Layout and behavior |
|---|---|
| Native frame | Respect system window controls, work area, title and menu conventions. App, File, Edit, View, Window and Help menus on Mac; window menu/command bar on Windows. Commands and enabled states come from the same registry as buttons. |
| Top bar | Minimum 56 logical px. Team selector, expanding search, sync text, last successful sync with zone, time left, notices and account. Sync detail shows exact expiry, pending confirmations, private draft count and Retry. Never collapse status into a dot or tooltip. Before first sync show “Never synced · No offline access”. |
| Sidebar | 232 px default, 200–320 adjustable by keyboard or pointer. Library, favourites and recent granted companies; company navigation below. Dashboard is first on ordinary company open. Research areas expand to topic names, text status and comment count. Personal favourites and recents never grant access. Settings and Help at end. |
| Main area | Sticky company and listing context followed by breadcrumb, heading, status, body and an edit bar when needed. Company-level records remain shared across listings; listing-specific views refresh. Label manual identities Unverified. Keep notes to about 72 characters per line; let tables use the available width. |
| One right panel | 336 px default, 304–480 adjustable. Inputs, Comments or Ask, never independent stacked panels. Select a figure to open Inputs; select a discussion to open Comments. Ask requires Editor/Owner, grant and enabled policy. Keep drafts and scroll per tab, window and context. Escape closes the topmost transient UI and returns focus to its opener. |
| Narrow windows | At 1,120 logical px or more, dock both sides if at least 480 px remain for the body. Below that, put the right panel in a dismissible overlay; below 840 px use a navigation drawer too. At any size where space runs out, wrap the top bar and edit actions onto additional lines. At 200% text size stack forms and comparisons by field. Keep overflow inside labelled table regions, not across the screen. |

Use logical coordinates, vector icons and render charts at current device scale. On a monitor change, recompute scale, remeasure the content and redraw without resetting selection. Persist normal bounds, display identifier, maximized state, split widths, route and last topic per member/team/device/window. Clamp restored bounds to the nearest available work area; if a display vanished, center on the primary display. Restore regular windows before secondary ones. A normal fresh open starts at Dashboard; restart restores the recorded topic and **Continue** uses the member's last topic for that company (02), never a colleague's position.

### 2.2 Screen and interaction map

| Screen or action | First view and primary path | Exceptional path |
|---|---|---|
| Start | Native frame with loading label; open the protected session and check update policy. If eligible, show cached workspace immediately with last sync, then refresh. | No prior sign-in: **Sign in** or **Create account**. No network and no valid lease: locked, Retry and Help only. Never flash another member's cached shell. |
| Sign-in and verification | Open the system browser. Verified email/password, or allowed work account, followed by verification if required. Offer code entry, recovery and Cancel in the browser. Return to the originating app. | If the browser is closed without a callback, the app offers Cancel or Retry. Retry invalidates the old attempt and starts fresh. A disabled method shows permitted methods. Do not reveal whether an address belongs to a different team. |
| No team / invitation | **Create team** asks for a name and previews the first Owner. Invitation shows team, invited address and expiry after verification; **Join team** or Cancel. | Expired, cancelled, used or wrong-account invitation: no join. Explain which account to use or ask the inviting Owner to resend. No company grant on join. |
| Library | Search field, favourites, recents and granted results. **Open** uses the current window; **Open in new window** opens side by side. | Empty membership: “No companies shared with you yet. Ask an Owner for access.” No matches is separate from provider failure or an offline cache miss. |
| Search palette | Ctrl+K / Cmd+K from any workspace opens a focused combobox. Group **Team library**, **Topics**, and 01's separate **Provider matches** when available. Show company, ticker, exchange, class and source if known. Arrows move, Enter opens the explicitly highlighted result, Escape restores focus. | Trim input, case-fold, preserve ticker punctuation, rank exact before partial then stable name/exchange/ID. No auto-open. Search topics in the active company, or label company per topic for granted matches. No provider research payload. Discard stale request IDs. |
| Change company or listing | Resolve dirty fields first: **Save to team**, **Discard** with confirmation, or **Stay**. Offline, replace shared save with **Keep private**. Rebind company, listing, tabs, results and title together. | Failed save, pending confirmation or conflict keeps the original context open. Never paste late content, including chat, into another company. |
| Switch team | Show one confirmation naming the target, windows to close and private draft count. **Switch team** / **Stay**. Flush drafts; validate destination access and sign-in policy; save the old layout, close its windows, clear in-memory content, then restore only the target layout. | Cancel, write failure or failed destination validation leaves the previous team active if still authorized. A removed team's windows close on reconnect, even when another team is active. Select a remaining team or show no-team view. |
| Draft recovery | After identity and access checks, display record, local edit time, last team version and **Review**, **Keep private**, **Discard**. Restore exact text, including incomplete field values. | On expiry, lock without deleting; on removal, purge as in section 6. A lost acknowledgement is investigated before offering a second submission. |
| Conflict / reconnect | Show the original, latest (author and time) and private draft values together, by stable field or row. Explicitly choose the final value or edit it. Preview additions, removals and evidence changes. **Share**, **Keep private** or confirmed **Discard**. | No automatic publishing, even with no conflicts. A newer save invalidates the preview and starts a new comparison while preserving the draft. A Viewer cannot share. |
| Settings | Personal, Team and contextual Company groups. Team limits table has a keyboard-accessible edit dialog with current/default, new value, units, impact and confirmation. | Non-Owners cannot manage team policy. Display “Changed by …” on stale settings, refresh and require another confirmation. Keep unaccepted input. |
| Account and team | Show current account, active team, methods, two-step state, sign out, leave and delete. Owners manage invitations, membership, grants and ownership offers separately. | Show what will be lost before leaving/removal. A last Owner sees **Offer ownership** instead of a destructive action. Deletion requires fresh verification and email confirmation. |
| My devices | Show OS and OS version, app version, first sign-in and last activity. Mark **This device**. Let the user rename a device; never read the computer name. | An Owner signing out a member's device affects only that team. Signing out one's own device ends its whole session. Re-entry requires a full sign-in as a new device. |
| Notices and support | Bell opens the attributed, filtered list with a link to each item. Help contains shortcuts, application version, release notes, diagnostics preview and licenses. | A dead or newly restricted link reveals no record details. No support upload button: explicitly export a previewed bundle and let the member send it. |

**Keyboard contract.** Use Ctrl on Windows and Cmd on Mac for K (search), S (open save review, never silently share), W (close window), comma (settings), plus/minus/0 (zoom), and standard cut/copy/paste/undo. Ctrl+Y on Windows and Cmd+Shift+Z on Mac redo. F6/Shift+F6 cycle visible regions; Tab/Shift+Tab move through controls. Shift+Enter on a selected company opens a new window. Menu equivalents and Help list show the actual platform bindings. Respect native text selection, IME composition and reserved OS shortcuts. In menus/tabs use arrows, Home/End, Enter/Space; Escape backs out one layer. Focus a dialog title or first field, trap focus only while modal, return to the opener or nearest surviving heading. Never require dragging, hovering or a context click.

### 2.3 Shared components and presentation

| Token | Light | Dark | Use |
|---|---|---|---|
| Canvas / surface | `#F4F7FB` / `#FFFFFF` | `#101925` / `#172436` | Page and work surface |
| Ink / secondary | `#18263B` / `#52637A` | `#EEF3FB` / `#ADC0D8` | Titles, body / metadata |
| Accent / selection | `#1557B0` / `#E6F0FF` | `#8BBCFF` / `#213959` | Links, focus, one primary action / current row |
| Positive / caution / error | `#086653` / `#8C4A09` / `#B52A37` | `#6ADAC0` / `#FFC774` / `#FF939D` | Icon and words together, never financial sentiment |
| Control border | `#687990` | `#788DA8` | Required control edges and chart marks, not body text |

System appearance by default, with System/Light/Dark overrides. Primary button text is white in light mode and dark canvas ink (`#101925`) in dark mode. Use a 2 px accent focus outline separated by a 2 px surface gap. Honor forced colours. On the three backgrounds above, the lowest text contrast is at least 5.3:1 and control edges at least 3.4:1; recheck all rendered states against [WCAG 2.2 AA](https://www.w3.org/TR/WCAG22/), including focus not obscured, 4.5:1 normal text, 3:1 large text and meaningful graphics/controls.

Use system UI type in relative units: 24/32 page title, 18/26 section, 15/22 body, 14/20 tables, 13/18 metadata (size/line height at default scale). Use tabular numerals. Space on a 4 px grid: 8 within groups, 16 between related controls, 24 margins, 32 major sections. Radius 6 px controls, 10 px panels. Rows at least 36 px, controls 36 px, compact icon targets at least 32 px with accessible names. Expand for wrapping. No essential animation; at most 120 ms fades, none with reduced motion.

| Component | Content and contract |
|---|---|
| Field and validation | Label, unit, example if ambiguous, linked hint/error. Keep raw editing text separate from the parsed value. Use a visible summary linking to invalid fields. Business warnings do not disable unrelated actions. |
| Status and notice | Icon or shape plus words: Not started, In progress, Ready for review, Complete, Not applicable; additional flags such as Edited since complete are separate. Sync state and research status are independent. Announce changes with a polite live region; use alert for immediate failures. |
| Data table | Caption, row and column headers, explicit period, currency, scale, basis and actual/forecast. Right-align figures. Sort buttons announce direction. Read mode uses a semantic table; edit by Enter, commit to local draft on input, exit edit with Escape. Provide paged access if rows are virtualized. |
| Figure and chart | Visible date, units and basis. **Inspect inputs** follows the formula, exact inputs, author/time and citations recursively. Sourced, Estimate, Assumption and Calculated are distinct; missing evidence is a warning. Distinguish 0, Not recorded, Unknown, Not applicable, restricted and n/m with reason. Show gaps, not invented zeros. Every chart has an equivalent table, accessible description and direct labels, distinct markers and line styles. |
| Loading / empty / failure | Loading label and busy region, not fabricated values. Empty includes the next valid action. Keep a dated cache visible when allowed; show stale or unavailable separately. Never reveal a restricted company through navigation, counts or diagnostics. |

English keyed resources with plural variants, no string concatenation across translations. Format numbers and dates from the OS locale or independent personal overrides. Serialize quantity as a decimal string with unit, ISO currency code where applicable, scale and period; reject ambiguous pasted separators rather than guessing. Store instants in UTC and display local date, time and zone with UTC on demand. Calendar dates, fiscal quarters, years and partial dates do not shift with time zone or acquire guessed precision. Label conversions and scenario estimates; no price targets, trade signals or recommendations.

### Amendment 8: theme, name and app icon slot

**Amendment 8 · Approved.** This amendment changes the shared shell only. The colours in 2.3 stay as they are.

**Per-app theme.** The shell takes every colour from named theme tokens: canvas, surface, ink, secondary, accent, selection, positive, caution, error, control border and on-accent. No component, chart or screen study contains a colour literal, and no token or style is named for a hue. The table in [2.3](#23-shared-components-and-presentation) is the Millsway Analyst theme, a restrained blue, and its values are unchanged. A Millsway app supplies its own values for the same names and may add tokens of its own; the Analyst theme adds none. Every theme meets the rules of 2.3 in both appearances: WCAG 2.2 AA contrast, never colour alone, and error, warning and status colours that stay distinct from the accent.

**Name.** The product is **Millsway Analyst**. The brand is written “Millsway”, with a capital M and a lowercase w. The app names itself in the Mac App menu, the neutral title of locked windows, the installer, the updater and the Store listing, Help → About, and at the top of every browser page, which shows the icon and name of the app that requested sign-in. The sign-in page heading reads “Sign in to Millsway Analyst”. Account emails say “Millsway” (see [account email wording](#account-email-wording)).

**App icon slot.** The top bar shows the app icon alone, decorative and 24 px, before the team selector. It is the first thing hidden in the narrowest top-bar layout (500 logical px and below). The artwork is a placeholder until the user approves a final version; nothing in the app depends on its details.

**Current draft (placeholder).** A rounded-square tile in deep sapphire with a folded top-right corner, a crisp white geometric M and three candlesticks standing in the M's lower V. The user may still ask for small changes; the artwork is not approved. The draft has no wordmark; any wordmark added later reads **Millsway**.

| Item | Rule |
|---|---|
| Master | One vector master, `packaging/icons/millsway-analyst.svg`, drawn on a 1024 × 1024 grid as a redraw of the current draft. No new concepts. Raster drafts are reference only and never ship. |
| Tile | Rounded square in the app sapphire with a soft diagonal gradient from a lighter blue at top left to a deep navy at bottom right, and a lighter folded corner at top right. The fold sits clear of the M and the candlesticks and is decoration only: nothing identifies the app by the fold alone. The redraw sets the corner radius, the fold geometry and the final stops. The M and the candlesticks are pure white. |
| Artwork contrast | White against every tile stop under the artwork at 4.5:1 or more. The draft's lightest such stop (about `#0255CD`) gives 6.60:1, its middle (about `#022D8A`) 12.03:1 and its deepest (about `#011D67`) 15.30:1. The fold is lighter (about `#65AFFB` to `#92C8FC`) and carries no artwork, so no contrast is required of it. |
| Appearances | Default and dark. Dark keeps the artwork and moves the tile gradient one step deeper. A single-colour silhouette serves monochrome, tinted and high-contrast surfaces. |
| Small sizes | Below 48 px use `millsway-analyst-small.svg`: flat tile without gradient, a heavier M, and the candlesticks reduced to three bold bars without wicks. If the bars cannot stay distinct at 16 px, drop them and keep the M. The fold becomes a flat lighter corner with no shadow at 32 and 24 px and may be dropped at 16 px. Test at 16, 20, 24 and 32 px in grayscale and both appearances. |
| Wordmark | The lockup is the icon plus “Millsway Analyst” as live text in the UI font until a logotype is drawn. It reads “Millsway”, with a capital M only. It appears on sign-in pages, About, the installer and the Store listing. The top bar shows the icon alone at 24 px. |
| Output | Generate every raster from the masters at build time; do not check in generated files. |

| Surface | Sizes |
|---|---|
| macOS app icon | 16, 32, 128, 256, 512 px at 1× and 2× (up to 1024), built into the app bundle |
| Windows package | Square44x44 and Square150x150 logos and the Store logo at 100–400% scale, plus unplated target sizes 16, 24, 32, 48 and 256 |
| In the app | 24 px (top bar, decorative), 32 px (menus), 48–64 px (browser pages, locked screen), 128 px (About) |
| Installer and listings | Full-bleed 1024 px master per the store and notarization requirements |

The icon must stay distinguishable from the other Millsway icons in a dock or taskbar that holds several: a different tile colour and a different symbol. Colour is not the only difference. The icons are tested side by side at 16, 24 and 32 px under grayscale and simulated colour-vision deficiencies, and a reviewer must be able to tell them apart by shape alone.

## 3. Architecture and trust boundaries

```text
Window A: React/TypeScript       Window B: React/TypeScript
        | typed messages                 | typed messages
        +------------- native windows and C++ coordinator ----------+
                      | sessions, policy, drafts, sync, calculations |
                      +-- OS credential store    +-- SQLCipher       |
                      +-- system browser / OS update adapter         |
                      +-- authenticated HTTPS ----------------------+
                                         |
                        ASP.NET Core team service
                       /          |              \
             PostgreSQL 18   encrypted objects   secret store
                    |             |              |
               isolated backups   +-- workers: accounts, providers,
                                      AI, exports and retention
```

**Desktop.** One coordinator per OS user and installation, multiple isolated views; a second launch hands off only a validated open intent. A window has immutable account/team binding and a changing company/listing context generation. The Win32/C++ host supplies menus, WebView2 Evergreen and native dialogs; the AppKit/Objective-C++ adapter supplies the same operations via WKWebView. Keep platform code out of research rules. Build the portable core as C++20 with CMake. No app-local HTTP server for UI assets.

| Module | Owns | Must not own |
|---|---|---|
| React shell and component library | Accessible rendering, typed form state, navigation, presentation of cached results, focus, strings, chart/table switch | Tokens, file paths, keys, direct networking, business authority, durable drafts |
| Host adapter | Native windows, origin validation, OS credential access, browser handoff, secure file picker, install/update events | Team authorization or independent calculation logic |
| C++ coordinator | Window contexts, command dispatch, one draft writer per record per device, durable transactions, network session, sync, cancellation and offline policy | Provider credentials, raw SQL from UI, interpretation of AI content as commands |
| Calculation boundary | Pure versioned C++ routines on background workers, input references and reasoned missing results. Use the same engine through a narrow native ABI on the service when validating derived research. | Network calls, implicit conversion, changing saved inputs or trusting UI-calculated values |
| Team service | One modular deployable API plus background worker from the same release. Identity, membership, grants, versioning, sync, policy, notices, diagnostics and storage interfaces | Trusting a desktop-supplied role, accepting an unversioned research write, serving other teams' files |
| External adapters | Explicit provider and AI contracts, entitlement checks, export rendering, email, key and backup interfaces | Direct UI access, storing raw requests in logs, bypassing current grants |

Use a shared component library of semantic React controls, native HTML and CSS tokens, not a second UI toolkit. Keep ephemeral view state in React reducers and one per-window external store subscribed to native state changes. Derive button availability from capabilities; service enforcement is independent. Version feature schemas, calculations and migrations together. Background results carry the input version and context; discard late results. Recalculation must not mutate the stored model.

### 3.1 React to C++ contract

Only signed, bundled UI content loads in the privileged main frame. Use an isolated virtual host on Windows and a registered local resource scheme on Mac, restricted to a packaged asset manifest. Use an InPrivate/nonpersistent web data store, prohibit remote scripts, frames, connections, object embeds, arbitrary navigation, downloads and popups. Disable persistent storage, autofill and production developer tools. Render untrusted fields as text; open authorized external HTTPS links in the default browser after user action. Do not expose generic native objects, path access, SQL, an arbitrary fetch method or executable script strings.

WebView2 web messages and WKScriptMessageHandlerWithReply carry the same versioned JSON envelopes. Validate source, top frame, schema, payload size (1 MiB per control message) and active context before dispatch. Stream files outside the renderer using single-purpose opaque handles. Page results; never pass a file or secret through the bridge.

| Envelope | Mandatory fields and meaning |
|---|---|
| Command | `protocol`, unique `requestId`, registered `operation`, native-issued `windowId` and `generation`, validated `payload`. Native resolves account/team and verifies record ownership; supplied IDs are selectors only. |
| Reply | Echo request, window and generation. Exactly one of typed `result` or `error` containing category, message key, safe arguments, work state, available actions and random support ID. |
| Event | `eventId`, `windowId`, `generation`, `kind` and scoped data. Events include session changed, sync changed, record advanced, draft durable, rights changed and update ready. Deduplicate event IDs; request a fresh projection after a gap. |

| Operation group | Request → result |
|---|---|
| `shell.open`, `shell.switch`, `window.restore` | Registered destination or target team, disposition and expected context → verified route or confirmation model, then new generation. |
| `search.query`, `record.read`, `panel.select` | Query and page token, record/version or panel and reference → filtered rows, record or panel projection with capabilities. |
| `draft.edit`, `draft.review`, `draft.discard` | Record, base version, editor sequence and field change, or draft ID and expected sequence → durable sequence, comparison, or confirmed removal. |
| `record.submit`, `record.check` | Reviewed draft/sequence, expected team version and submission ID → confirmed revision, pending, conflict, no change or denial. |
| `settings.list`, `settings.change`, `sync.refresh`, `support.preview` | Scope and optional expected setting version/value → typed projection, saved setting, sync progress or sanitized local preview. |

Reject malformed or unknown operations explicitly. On navigation, cancel reads, release subscriptions, clear selection and increment generation before rendering the destination. Reject old replies even when they reference the same ticker. A submitted write belongs to its original scope until resolved; changing screens never cancels it as if the server had not accepted it.

### 3.2 Service boundary

Versioned HTTPS API under `/v1`. Use typed JSON with explicit required/nullable fields, opaque IDs, decimal strings, UTC instants and cursor pagination. Generate and verify the desktop transport contract against the service description. Every request resolves the active session, device, account, team membership, effective method/verification policy, current grant and feature permission before reading or writing scoped data. Authorize again at dispatch and delivery for queued work. Rate-limit per member and team, then per provider entitlement, with a retry time. No external calls by the desktop except session, version/update and explicit browser handoffs.

| Resource (team operations under `/teams/{team}`) | Inputs and results |
|---|---|
| Account, teams, invitations, members, grants, devices | Authenticated creation, redemption, transfer, membership change and revocation commands. Return only allowed accounts/teams or safe capability changes. A grant change is an audited event, not a research revision. |
| `GET session` | Current membership, allowed features, grant generation, policy version, server UTC and bounded offline lease. No provider/AI secret. |
| `GET bootstrap`, `GET changes?after=…` | Authorized snapshot and high-water cursor, then ordered change pages with next cursor, more flag and current access generation. `GET …/records/{id}` returns authorized projection and version. |
| `POST companies/{company}/records/{id}/revisions` | Expected base, record type/schema, stable field/row changes, optional reason, action and submission ID. Return saved version/time and affected IDs, no change, or conflict. |
| `GET submissions/{id}`, `GET …/history` | Own scoped receipt or known-not-accepted status; ordered permitted versions and field changes. A receipt never reopens access to a revoked record. |
| Settings, notices, files and export jobs | Expected revision on settings; personal read markers; checked stream handles for files. Revalidate grants and entitlements at retrieval. Never expose object store credentials. |

Return a stable error category, safe message key, work state and correlation ID. `401` requires session renewal or sign-in; `403` denies a known action; inaccessible objects return the same `404` as absent ones. `409` requires comparison, `410` on an expired cursor requires bootstrap, `422` supplies field issues, `426` requires update, `429` supplies retry time. A timeout or `5xx` after a write is **not** proof of failure. Automatic retries are for reads or receipt lookup, not publishing a draft.

**Service address.** Compile the team service address into each build for its release channel. The app has no user-editable server address. Only development and test builds accept an override, by environment variable or command-line flag. Release builds ignore both.

**Worked boundary case.** A private edit to record R in window A has base 4 and local sequence 12. The user confirms submission S. The service commits revision 5, but the reply is lost. While confirmation is pending, the user makes edit 13. After restart and access checks, the receipt for S confirms revision 5 through sequence 12. Edit 13 remains a private draft against 5. If another member has since saved 6, show 5, 6 and the draft together. A second confirmation uses a new submission ID against 6. A duplicate reply for S can neither create version 7 nor clear edit 13.

#### Step 4 connectors

Service only in 00. Register one synthetic test connector. Desktop connector screens wait for 03A and 03B.

- An Owner-only API binds, rotates and retires vault references. Audit reference versions, never raw keys. Development and Test use a local file-backed vault with synthetic credentials.
- Check entitlements, including expiry, at each call and again at retrieval.
- Apply configurable rate limits in order: member, team, entitlement. Return `429` with a retry time. Use test values only in 00.
- Use test markers to trace synthetic calls for Z12.

## 4. Identity and access

**Amendment 8 · Approved.** The account and team service is shared with other Millsway apps as specified in their own repositories. Each browser page opens with the icon and name of the app that requested sign-in. The delete-account note (`account.deleteNote` in [step 3 screen text](#step-3-screen-text)) names the Millsway account and adds one sentence: “Deleting it also ends your sign-in to every other Millsway app that uses it.”

**Browser pages.** The team service renders **ASP.NET Core 10 Razor Pages** (`.cshtml` and C# PageModels) using Identity and the same membership services as the API. Open them in the system browser, never the privileged WebView. React shows a waiting state, **Cancel** and **Retry**; the desktop never collects passwords, authenticator keys or recovery codes. Use a single column up to 480 logical px wide, section 2.3 tokens, a page heading, labelled fields, linked validation summary, one primary action and a cancel/back link. Support keyboard, screen readers and 200% text.

| Browser page | Actions and outcome |
|---|---|
| Sign in / create account | At first sign-in offer every method available in the deployment. Require an account display name at sign-up (1–80 characters); prefill it from the work account's name when applicable. Require email verification and offer password reset. Resume the original authorization request after verification; show a fresh start for expired requests. |
| Two-step verification | Set up by QR or manual key, confirm a code and save recovery codes. Returning users can enter a code or choose recovery. Announce errors without echoing secrets. |
| Account and security | Edit the account display name and manage verified contact, methods and recovery. Confirm sensitive changes as below. The desktop retains team administration and device lists; refresh it after browser changes. |
| Invitation | Opening the link cannot accept it. After verified address match show team, address, expiry and **Join team** / **Cancel**. Recheck on submit. After joining, refresh memberships in the app; never switch teams automatically. |

Serve pages over HTTPS with secure, HttpOnly session cookies, no caching or third-party assets. Use antiforgery-protected POSTs for form changes. Only resume a validated authorization request or a local destination. An email link opened independently ends with **Return to the app**, not an invented desktop callback. Test cancelled, expired, wrong-account and repeated submissions.

**Flow.** Use ASP.NET Core Identity for accounts, password hashing, verification and recovery, with OpenIddict as the service's authorization server. The native public client opens the system browser with authorization code and PKCE (S256), one-use state, nonce and a bound loopback redirect on an ephemeral port. Use a literal loopback address, validate the callback, close the listener on completion/cancel/timeout. Only the code returns to the client. Exchange it in C++; do not log URL queries. No desktop client secret. Access tokens last 10 minutes; rotate revocable refresh tokens at use, bound to the account/device session. Store tokens only in the OS credential store, never in React or the research database. Check live session state even for unexpired tokens.

### Device sessions

Refresh sign-in expires after 30 days unused or 90 days total, whichever comes first. Require browser sign-in again and keep local drafts. Account deletion, authenticator changes and password changes require **fresh verification**: the user must have signed in within the last 10 minutes.

**Signing in again.** When the same account completes a new sign-in on the same app installation, end that installation's previous device session and revoke its refresh tokens. **My devices** immediately shows a single entry for that installation. Other installations remain signed in. After a sign-out, returning still requires a full sign-in as a new device. See [account deletion on other devices](#6-synchronization-offline-access-and-recovery) and [account email wording](#account-email-wording).

**Computer identifier · Amendment 8 · Approved.** When more than one Millsway app is installed on a computer, each records the same random computer identifier in a per-user, non-secret file, so My devices can show that computer once. The identifier grants no access, never replaces a session and is not derived from the computer's name or hardware.

### Common-password list

Passwords must be 12–128 characters, with no composition rules. Reject passwords on the bundled common-password list or containing the account's email address.

Bundle the SecLists file `Passwords/Common-Credentials/Pwdb_top-1000000.txt` with the service after filtering it to entries of 12–128 characters. Shorter entries already fail the minimum length. Ignore case when comparing a password with the list: reject `Password1234` just like `password1234`.

Filtering the [reviewed source](#10-technology-and-license-references) by character count, not byte count, yields 31,116 entries (442,740 bytes, roughly 0.5 MB).

### Attempt and email limits

| Action | Limit |
|---|---|
| Password sign-in | Five wrong passwords lock password sign-in for 15 minutes. Give the same response whether or not the account exists. |
| Second step | Five wrong authenticator or recovery codes lock the second step for 15 minutes. |
| Verification, reset or contact-change emails | At most 3 per address per hour. |
| Invitations | At most 50 per team per day. |

Step 4 uses [configurable test values](#step-4-connectors) for rate limits. No production values are set in 00.

### Verification and team entry

1. Every account, including a work account, must verify its email through the app's own link before team use. Verification links last 24 hours. Password reset, contact change and account deletion each require an email confirmation link valid for 1 hour. All these links are single-use; a newer link invalidates the older one. Return the same request acknowledgement regardless of account existence. Do not use email alone to waive a required second step.
2. Apply the team's sign-in method and two-step rules on team entry. Allow Microsoft organizational accounts and Google Workspace for that team only if enabled by the team. The service owns provider callbacks, validates the issuer, audience, signature, expiry, nonce and organization claim, and links by immutable issuer and subject after authenticated confirmation, never by matching email alone. Reject consumer accounts. Sign-in does not imply membership or a grant.
3. Evaluate the destination team's mode (optional, Owners or everyone), member role and any personal two-step enrollment. A provider adapter may confirm MFA only from validated evidence for this authentication: for example, a trusted Microsoft `amr` containing `mfa` on a token issued to this service, bound to the same user and transaction. Do not require a claim a provider does not issue. Google `hd` proves hosted-domain context, not MFA. No evidence, ambiguous evidence or password sign-in when MFA is required → app verification. Never use “MFA enrolled”, a client flag or an email domain as proof. Record method, verification source and time, not challenge values.
4. For app verification show the authenticator setup QR and manual key in the secure account page, verify the first code, then display 10 single-use recovery codes of 10 characters each, once. Protect the authenticator secret in service key storage, store only hashed recovery codes, consume atomically, invalidate old codes on regeneration. Reject replay and rate-limit. Recovered sessions require re-enrollment before resuming protected work. If the member loses both the authenticator and all recovery codes, 00 offers no reset of the second step. Operator-assisted reset is a deployment decision. Owners can see method and verification status, never codes.
5. Disable a method only with a working alternative for the team and a verified remaining Owner. On the next sign-in or team entry enforce the current method. Keep inaccessible data locked, not deleted merely because a method changed. Changing team may require another sign-in; no inherited access.

**Teams and invitations.** Team creation and first Owner membership are one transaction. Team names are 1–80 characters and need not be unique. Owners can rename the team; audit each rename. Invitations are team- and verified-address-bound, single-use, expire at seven days by service time, and are invalidated by resend or cancellation. Joining creates a membership and zero grants. Multiple teams use separate member IDs and policies.

**Company grants.** The [01A company grant](../../features/workspace/01a-team-collaboration.md#access-by-company) applies to Owners too. A Viewer can read and comment. Editing research or sharing a draft requires an Editor grant. Restoring an earlier version requires both team ownership and an Editor grant for that company, with a reason. Owners can always change grants, including their own, without reading the underlying research. Audit every grant change separately from research history. Enforce narrower feature permissions independently.

**Ownership and departure.** Any Owner can offer ownership to a member. Acceptance makes the member an additional Owner. Any Owner can step down or remove another Owner as long as at least one Owner remains. The next Owner must accept before the last can leave, step down, be removed or delete their account; serialize concurrent ownership changes and removals. Leaving clears only that membership. Account deletion revokes sessions, removes contact, sign-in and external identity data and disconnects memberships. Record the account's display name at each save. Preserve prior author IDs and display names at save, labelled **Former member**. Apply deletion records after recovery before serving restored data.

**Device sign-out.** When an Owner signs out a member's device, revoke access on that device for that team only. When a member signs out their own device, end the entire device session. In either case, revalidation purges the affected local data as in section 6. To regain access, sign in fully as a new device. This differs from ordinary refresh expiry, which keeps drafts.

## 5. Persistence and team saves

### 5.1 Logical records

All team-owned keys and foreign keys include team ID. Company data additionally requires company ID; no raw cross-team link. Use PostgreSQL constraints and forced row-level security for scoped tables with a non-owner, non-bypass application role and transaction-local context. Default deny if scope is absent. Keep secrets and authentication material separate from research and event payloads.

| Group | Required keys, fields and invariants |
|---|---|
| Identity | Account, verified contacts, external identity (unique issuer + subject), device, session and verification event. One member ID per account/team while active. Former member IDs cannot be reassigned. |
| Team policy | Team, membership and owner status, invitation token digest/expiry/state, company grants, grant generation, device revocations and access events. Unique active grant per member/company. |
| Research | Record head (company, type, record ID, schema version, current revision, frozen flag), immutable revision (number, predecessor, author/member and name at save, service UTC, action, reason, original base, reviewed/restored revision), ordered field changes with old/new values, units, periods and evidence references. |
| Reliability | Unique submission receipt per team/member/submission ID with request fingerprint and outcome, ordered team change log, per-team commit counter, transactional outbox and worker checkpoints. No draft bodies in receipts. |
| Preferences and events | Personal settings and navigation per member/team, team setting definitions and versioned values, separate settings audit, notices with audience and seen markers. Comments and access events have their own identities and timestamps. |
| Restricted data | File metadata, opaque object ID, ownership and retention references, provider entitlements and expiry, key vault references, backup manifest and deletion ledger. Do not put prohibited provider fields into durable revisions. |

**Local data.** Use a SQLCipher database per deployment/account/team/device. Keep the permitted library index, opened content, draft journal, receipts awaiting confirmation, sync cursor and access generation, view state, file chunks and expiry metadata scoped by member and company. Separate disposable cache tables from private drafts; cache eviction never removes drafts. Use an opaque directory name and a distinct random key per database held as a non-roaming OS credential (Windows Credential Manager or macOS Keychain). Keep bootstrap identity metadata minimal and protected. Disable web storage and plaintext temporary files except for the [explicit viewer handoff](#step-4-files). Exclude private caches from app-managed backup and roaming.

**SQLCipher crypto provider.** On macOS, build SQLCipher with Apple's CommonCrypto, which is part of the system and adds no dependency. On Windows, use OpenSSL 3 LTS, currently the 3.5 series, built in CI from pinned source for both x64 and ARM64. Include the OpenSSL license in the app's third-party notices. Section 10 lists the sources.

**Continuous local protection.** Route every edit, including paste, undo, field removal and incomplete numeric input, to a single ordered writer without a timer. Identify draft by member/device/team/company/record; retain base revision, raw input, selection, local time and increasing edit sequence. A second window on the same record can focus the existing editor or view read-only, never create a competing writer. Commit the change in a durable transaction (WAL, synchronous FULL, platform full flush where supported) before acknowledging the edit as protected. Preserve later edits when an earlier save completes. Keep IME composition separate until committed.

Show **Protecting changes** while pending, **Private draft · On this device** only after acknowledgement. Block navigation, shutdown initiated by the app and updater handoff until the writer drains. On write failure retain the buffer, stop accepting further edits, show the last durable point and Retry; do not claim recovery of text the OS never delivered or the disk did not commit. On an unclean restart compare the journal with receipts and offer recovery, never auto-share. Crash tests include termination inside the write path, not just after blur. If visible committed input is lost, Z16 fails.

### 5.2 One write path for every feature

1. **Review.** Capture an immutable copy of the draft through sequence N. Display the original and draft changes, including removed rows, with units and evidence. Explicit **Save to team** or **Share** generates one submission ID, recorded locally before dispatch. A keystroke is not a team save.
2. **Check.** In one service transaction recheck current session, membership, grant, action, storage entitlement ([per-file cap only in 00](#step-4-files)), record schema and required reason. Serialize permission changes against the affected write. Look up the receipt before comparing the head. Identical retries return the same outcome; reject reuse for different content.
3. **Compare.** Lock the head. Creation uses base 0; an existing record requires exact current revision. On mismatch return the latest permitted revision for three-way comparison. Even disjoint stale changes require explicit reconciliation. An unchanged submission produces a receipt but no revision. A frozen record rejects edits and restores in place.
4. **Commit.** Store one new revision (first is 1), changes, field attribution, new head, receipt and sync event atomically. Service time is UTC; version order is authoritative. Last changed by on untouched fields does not change. A restore is a new attributed save of the selected content against the current head, with a required reason. An amendment to an immutable filing or report creates a linked new record, not an overwrite.
5. **Confirm.** Show **Shared · vN** only on a matching receipt. Clear only covered draft changes; if the researcher continued typing, retain and rebase that local tail for review. On a lost reply display **Confirmation pending**, resolve the same ID, and never invent a new save. If definitively absent, allow explicit retry using the original ID and payload; if uncertain keep pending. Keep receipt identity at least as long as the associated record can be resubmitted. Never recover deleted content from a receipt.

No feature may write research directly to a table or external store outside this mechanism. Frozen published reports, snapshots and imported filings use the same creation path once. Field history, status versions, comments, private conversations, personal positions, grants and settings have distinct event types; only research changes advance their corresponding research head.

#### Step 4 files

Exercise file access through the test-only sample record. The production file screen belongs to 03.

- Upload at share time and tie each upload to the submission. Delete unreferenced uploads after 24 hours.
- Allow only PDF, PNG, JPEG, CSV, TXT, DOCX, XLSX and PPTX in 00. Feature 03 can extend the list.
- Enforce the 100 MB per-file cap. There are no plans in 00, so no team quota applies yet and storage usage stays hidden. This does not change the plan quota in 04.
- **Tradeoff explicitly accepted by the user:** cache files in an encrypted sidecar per team database. Opening a file in the default viewer requires a temporary readable copy outside the encrypted store. Put it in an app-owned temporary folder. It can remain readable after the viewer closes. Delete it at the next app launch and on any purge.
- The service uses an encrypted local filesystem adapter in Development and Test. The production object store comes at deployment.

## 6. Synchronization, offline access and recovery

**Strategy:** saved changes, not live co-editing. One coordinator per team across windows. Pull changes immediately after login, foreground, reconnect and confirmed save, and every 10 seconds while connected (including an open background app). Coalesce overlapping requests. Apply each page atomically with its cursor. Measure end-to-end visibility, not merely delivery. No changes from a remote save may overwrite a private draft.

| State | Entry and visible behavior | Exit |
|---|---|---|
| Syncing | Check signed minimum version first, then revalidate session, grants, role and lease. Freeze publication. Display last completed sync, not start time. | Drain to a fixed high-water mark; if access changed restart the affected scope. |
| Online | Current grant and completed catch-up; new remote heads update clean views. Dirty views receive a comparison notice. | Failed reachability → Offline. Explicit denial → lock or purge, never pretend to be offline. |
| Offline | Valid lease only. Show expiry and last sync. Permit authorized cached reading and private editing; no grants, team saves, restores, shared replies, external queries or fresh exports. | Reconnect → Syncing; lease expires → Locked. |
| Locked | Hide research, including all windows and panels. Retain encrypted drafts on ordinary expiry. Show reason, sign-in/update path and Retry. | Successful revalidation restores permitted access; definitive removal purges affected content. |
| Update required | No team session, refresh, sync or uploads below the floor. Show release notes and **Update**. Use only previously allowed offline access until expiry. | Verified compatible restart, then session and grant checks. |

**Cursor correctness.** In each mutation transaction increment a locked per-team counter in commit order, append ordered changes and commit together. Do not use timestamps or uncommitted sequence allocation as the cursor. First sync takes a consistent snapshot and boundary, installs the granted company index and opened projections, then fetches later changes. Bind opaque cursors to team/member, access generation and snapshot boundary. Scan up to 200 changes per page; advance past filtered rows without leaking their identities or counts. A grant expansion fetches a fresh authorized baseline. On loss, purge first; never send an old unauthorized delta. An expired or incompatible cursor refreshes projections from a new snapshot, **not** a reset of local drafts. Reapply pending receipt lookups and compare drafts after the final page, before enabling Share. Preserve working state across interrupted pages and repeat idempotently.

### Step 4 lease trust

Use ECDSA P-256, as for the version policy, with key IDs for rotation. The service keeps the signing key in its key storage. Compile the deployment's lease public keys into each desktop build per release channel. Development and test builds accept a test-key override; release builds ignore it. Until deployment the release key set is empty, so release builds cannot validate a lease and do not allow offline access.

**Offline lease.** Issue the device/member/team a signed policy with authorized scopes, server time, absolute expiry and policy generation; verify with the installed trust key. Default 7 days, configurable 1–30; never extend on local use, failed check or mere update. Compare trusted elapsed time including sleep, persisted last observed time and wall clock. On clock rollback or unverifiable lease fail closed until online. Check on launch, wake, entry, edit and at the expiry timer. Show full days rounded up and exact time in details, hours in the final day, then Locked. Keep **last successful sync** distinct from **access last validated**. Apply a changed limit on next contact.

**Revocation before replay.** On reconnect reconcile all locally known memberships and device state, not just the foreground team. On full removal close affected windows, cancel work, invalidate subsequent replies, destroy the scoped credential and remove database, sidecars, files, previews and unshared drafts. For company revocation purge that company's rows, draft history, indexes, cached references and files, including migration copies; compact into a fresh encrypted database and retire the old key. Interruptions leave a durable purge marker that prevents reopening until cleanup finishes. A downgrade to Viewer blocks sharing, without treating it as total revocation. Never purge on a timeout. A disconnected computer cannot discover removal before contact; lease expiry bounds access.

**Deleted account on other devices.** When another signed-in device next contacts the service and learns that the account was deleted, apply the remote sign-out procedure above before replaying changes. Wipe that account's local data across all its teams, including unshared drafts. Leave other accounts untouched. A sign-in prompt that leaves the encrypted data in place is not sufficient. Ordinary session or offline expiry still keeps drafts.

**Service deployment and backups.** One logical service per deployment. Package stateless API and worker as independently runnable processes. Use a TLS entry point, at least two healthy API replicas in separate failure domains for production, a PostgreSQL primary with failover standby, encrypted private object storage, a managed or self-operated secret store and an account-mail adapter. Run jobs from a transactional outbox with deduplication; never send research to mail. No vendor dependency in domain code. A local deployment uses the same contracts, fake identity/connector fixtures and a captured mail sink; no real vendor credentials.

Encrypt connections, database volumes, objects, backup sets and service secrets. Use separate service identities and key access for production and recovery. Provider/AI keys are provisioned directly into the deployment vault by a trusted operator or authorized server-to-server integration. Owner settings bind, rotate or retire opaque references and show state only; never type or retrieve raw keys in a desktop form. Audit safe reference versions, not secrets. No key material in backup exports.

Take consistent database and referenced file manifests daily (keep 30 days) and weekly (keep six months) in a separately protected store. Archive database changes between backups and retain necessary object versions; distinguish deletions from corrupt or incomplete copies. Keep non-storable provider cache outside backups. Include shared research, history, settings, files, comments and shared conversations; exclude local drafts. Alert when the last restorable point is over 12 hours old; escalate before 24 hours. Test isolated restore monthly and after storage changes. An authorized Owner request specifies scope, date and reason; stage and validate a single-company or team copy, preserve a reversible pre-restore point, apply current access, deletion and license rules, audit the swap and invalidate affected cursors. Do not resurrect sessions or revoked grants. Do not treat version history or the 30-day Deleted area as backups.

## 7. Settings, notices and support

**Personal:** appearance, number/date locale overrides, per-team layout and last position, device-local window geometry, notification preferences and diagnostic consent. **Team:** Owner-only methods, membership, two-step policy, connector state, assistant/web switches, storage usage and limits. **Company:** routes to the owning features for peers, reference model and valuation options; editing requires an Editor grant, including for Owners. Do not duplicate a company's data in team settings.

**Format overrides.** Personal settings have two separate choices: **Number format** and **Date/time format**. Each is **Match system** by default, or one of 14 regional formats:

- English: United States, United Kingdom, Canada, Australia, India (`en-US`, `en-GB`, `en-CA`, `en-AU`, `en-IN`)
- German: Germany, Switzerland (`de-DE`, `de-CH`)
- French (France), Spanish (Spain), Italian (Italy), Dutch (Netherlands), Swedish (Sweden), Japanese (Japan), Chinese (China) (`fr-FR`, `es-ES`, `it-IT`, `nl-NL`, `sv-SE`, `ja-JP`, `zh-CN`)

They change formatting only, not the interface language or time zone.

### Team limits

Each definition supplies stable ID, feature, unit, comparator, default, domain, editor and explanatory text. Display **Limit · Feature · Default · Current · Last changed by / when · Edit**; initial values show **Default · No changes**. Reset uses the same preview and version check as editing. Reject invalid input before saving and on the service. A reason for a limit change is optional, never required. Record old/new, UTC, authenticated member, any reason given and revision, notify affected clients and recompute live warnings without rewriting historical snapshots. Never treat an unregistered setting as a guessed default.

| Limit rows | Default and validation | Feature |
|---|---|---|
| Offline access | 7 days; integer 1–30 | 04 |
| AI conversation lifetime | 1 year. A whole number of days (30–3,650), calendar months (1–120) or calendar years (1–10), or Unlimited. One month means one calendar month or 30 days, whichever is later. No deletion without 14 days' notice | 03B, 04 |
| Implied vs reported revenue | Absolute difference over 5%; 0–1,000% | 10 |
| Largest holder / top ten | Over 20% / over 50%; each 0–100% | 11 |
| Price freshness | Older than 7 days; whole days 0–3,650 | 13 |
| Receivables, inventory and bookings growth gaps | Separate rows, each over 10 percentage points; each 0–1,000 points | 14 |
| Adjusted vs reported EPS gap widening | Over 20 percentage points; 0–1,000 points | 14 |
| Terminal value share | Over 75%; 0–100% | 17 |
| Valuation methods spread | Highest middle more than 2 times lowest; multiplier 1–100 | 18 |

Percentages, percentage points and the multiplier accept up to 2 decimal places. The ranges above are the validation rules for both the 00 settings form and the service. Register all 12 individual settings above in 00, including two ownership rows and four separate growth/EPS rows. Test boundaries, precision, reset and audit for each. Offline access takes effect from step 4, when leases arrive; other features consume their saved settings when built. This does not implement those features. Feature 11 mentions adjustable flags but its cluster example fixes three insiders in 30 days; 14 also has nonnumeric checks. **Do not invent controls** for these or an AI usage allowance without an approved definition. When their designs are reached, settle configurability with the user and extend this one registry. Keep plan quotas and the fixed 100 MB file cap distinct from Owner-adjustable limits.

**Edit-dialog wording · Amendment 5 · Approved.** Use the label and explanation below for each stable ID. Show the current value, default and unit separately as in section 2.2. The spec references are not part of the dialog text.

| Stable ID | Label | Edit-dialog explanation | Spec |
|---|---|---|---|
| `offline_access` | Offline access | Sets how long each computer can use this team's encrypted local copy after the app last verified access. When the limit expires, research locks until the app verifies access online again. Private drafts stay on the computer. Changes apply when each computer next connects. | [04](../../features/workspace/04-data-protection-and-recovery.md#signing-in-and-staying-signed-in) |
| `ai_conversation_lifetime` | AI conversation lifetime | Sets the maximum age of an AI conversation. Its owner gets 14 days' notice before deletion under this limit, even if you shorten it. Unlimited turns off deletion based on age. | [03B](../../features/workspace/03b-ai-research-chat.md#records), [04](../../features/workspace/04-data-protection-and-recovery.md#deleting-and-restoring) |
| `implied_vs_reported_revenue` | Implied vs reported revenue | Compares a product's implied revenue (average selling price times units sold) with its reported revenue for the same period and currency. Shows “Does not reconcile” if the difference in either direction exceeds this percentage of reported revenue. If currencies differ or reported revenue is missing or zero, it shows “Not checked”. | [10](../../features/measuring/10-unit-economics-and-customers.md#price-and-volume) |
| `largest_holder` | Largest holder | Flags concentrated ownership when the largest shareholder holds more than this percentage of shares on the selected date. The flag never blocks work. | [11](../../features/measuring/11-ownership-and-workforce.md#shareholders) |
| `top_ten_holders` | Top ten holders | Flags concentrated ownership when the ten largest shareholders together hold more than this percentage of shares on the selected date. The flag never blocks work. | [11](../../features/measuring/11-ownership-and-workforce.md#shareholders) |
| `price_freshness` | Price freshness | Labels a price as stale when its “as of” date is more than this many days ago. | [13](../../features/financial/13-stock-details-and-peer-comparison.md#rules-and-edge-cases) |
| `receivables_growth_gap` | Receivables growth gap | Flags the latest fiscal year when growth in accounts receivable exceeds revenue growth by more than this many percentage points. | [14](../../features/financial/14-financial-history-and-red-flags.md#red-flags) |
| `inventory_growth_gap` | Inventory growth gap | Flags the latest fiscal year when inventory growth exceeds growth in the cost of goods sold by more than this many percentage points. | [14](../../features/financial/14-financial-history-and-red-flags.md#red-flags) |
| `bookings_growth_gap` | Bookings growth gap | When bookings are tracked, flags the latest fiscal year if revenue growth exceeds bookings growth by more than this many percentage points. | [14](../../features/financial/14-financial-history-and-red-flags.md#red-flags) |
| `adjusted_eps_gap` | Adjusted vs reported EPS gap | For each year, the app subtracts reported earnings per share (EPS) from adjusted EPS and divides the difference by the absolute value of reported EPS. It flags the latest fiscal year if this gap widens by more than this many percentage points from the prior year. | [14](../../features/financial/14-financial-history-and-red-flags.md#red-flags) |
| `terminal_value_share` | Terminal value share | Warns when the discounted terminal value accounts for more than this percentage of enterprise value. The warning never blocks work. | [17](../../features/financial/17-discounted-cash-flow-and-sensitivity.md#valuation) |
| `valuation_methods_spread` | Valuation methods spread | Shows “Methods disagree widely” and names both methods when the highest middle result among available methods exceeds the lowest middle result multiplied by this value. The warning never blocks work. | [18](../../features/financial/18-valuation-comparison.md#range-chart-and-table) |

### Step 4 notices

| Recipient | In-app events in 00 |
|---|---|
| Affected member | Company access granted, changed between Viewer and Editor, or removed; ownership offered to that member; that member's team role changed. |
| Owners | An ownership offer was accepted or declined; a member joined or left the team; a team limit changed. |

The bell offers **All** and **Unread** filters and **Mark all read**. Each link opens the related Settings screen. Links to research records come with later features. Keep notices for 90 days. Personal notification preferences stay hidden in 00. The build chat drafts the wording for design review.

**Notices.** Store in-app events with audience, source ID, safe label, creation time and per-member read status. Recheck grants at listing and activation. Deduplicate by event and member. Feed the same permitted events to 19's Since your last visit; first visit is empty. No external push or research email. Only invitation, sign-in, security/account change and password-reset templates can reach the mail worker. Templates accept typed account fields, not arbitrary text, notes, company labels or attachments. Send retention warnings in-app.

**Security emails.** Send an email when a password is changed or reset, two-step verification is turned on or off, recovery codes are regenerated, a recovery code is used, a new device signs in, a work account is linked or unlinked, or an account is deleted. For an email address change, notify both the old and new addresses. Show team membership and company grant changes in the app only; do not email them.

### Account email wording

Reviewed against the [14 templates](https://github.com/ChibikeEchendu1/stock-research-desktop/blob/7a939832496114d298db647444985a11b070321d/service/domain/Mail/MailTemplates.cs) and [field catalog](https://github.com/ChibikeEchendu1/stock-research-desktop/blob/7a939832496114d298db647444985a11b070321d/service/domain/Mail/MailCatalog.cs) at `7a93983`. The copy below replaces the wording there, not the events or recipients. Use plain text. Braces mark existing account fields or the fixed passages defined below. Keep names and labels on one line. Use the service's actual UTC times, for example `1 January 2027 at 09:00 UTC`. Never include research, attachments, passwords, authenticator secrets, recovery codes, session tokens or keys.

**Amendment 8 · Approved.** The account service is shared with other Millsway apps (section 4), so an account message cannot name one app. These tables say “Millsway” and “your Millsway account” where the reviewed wording said “Stock Research”, and invitations say “a team on Millsway”. Only `new_device` names an app, through the typed field `{appName}`, which carries one of the allowlisted product names from the app that signed in, for example “Millsway Analyst”. The messages call a device a computer, so that every Millsway app sends identical account messages. Events, recipients, links and lifetimes are unchanged.

**Requests and invitations.** Put `{link}` on its own line. It is the only action link. Use the expiry set at issue, not a new interval from delivery. For the four account requests, replace `{expiry}` with “Only the latest link for this request works. You can use it once, before {expiresAt}.” A resent invitation replaces the old one; cancellation invalidates it.

| Template and lifetime | Subject | Body |
|---|---|---|
| `invitation` · 7 days | You have been invited to a team on Millsway | {inviterName} invited you to join the team "{teamName}" on Millsway. Open the link and sign in with this email address to review the invitation. {link} You only join if you select "Join team". The invitation expires on {expiresAt}. If you weren't expecting it, ignore this email. |
| `verify_email` · 24 hours | Verify your email address for Millsway | Hello {displayName}, please confirm your email address for Millsway. Open the link and select "Verify email address". {link} {expiry} If you didn't request verification, ignore this email. |
| `reset_password` · 1 hour | Reset your Millsway password | We received a request to reset your Millsway password. Open the link to choose a new password. {link} {expiry} If you didn't request a reset, ignore this email. The request alone doesn't change your password. |
| `change_email_confirm` · 1 hour | Confirm your new email address for Millsway | To use this address for your Millsway account, open the link and select "Change email address". {link} {expiry} If you didn't request this change, don't open the link. |
| `delete_account_confirm` · 1 hour | Confirm deletion of your Millsway account | To delete your Millsway account, open the link, sign in again if asked and select "Delete my account". Opening the link alone won't delete your account. {link} {expiry} After deletion, other signed-in computers will erase this account's local data, including unshared drafts, when they next connect to Millsway. If you didn't request this, don't open the link. |

**Security notices.** These report completed events and contain no links. Replace `{safety}` with “If this wasn't you, open your Millsway app directly. In My devices, sign out any computer you don't recognize. If you use a Millsway password, reset it from the sign-in page. If you belong to a team, tell a team Owner.” Send `email_changed` to both addresses without printing either address in the body.

| Template | Subject | Body |
|---|---|---|
| `email_changed` | Your Millsway email address was changed | The email address for your Millsway account changed on {occurredAt}. We sent this notice to both the old and new addresses. {safety} |
| `account_deleted` | Your Millsway account was deleted | Your Millsway account was deleted on {occurredAt}. Your sign-in and contact details were removed. Work you shared stays with your teams under the name recorded at each save, marked Former member. Other signed-in computers will erase this account's local data, including unshared drafts, when they next connect to Millsway. |
| `password_changed` | Millsway password update | {passwordEvent} {safety} |
| `two_step_changed` | Two-step verification changed on your Millsway account | {verificationEvent} {safety} |
| `recovery_codes_regenerated` | New recovery codes for your Millsway account | New recovery codes were created for your Millsway account on {occurredAt}. Your old codes no longer work. {safety} |
| `recovery_code_used` | A recovery code was used on your Millsway account | A recovery code was used for your Millsway account on {occurredAt}. Unused codes at that time: {remaining}. To finish signing in with a recovery code, you need to set up your authenticator again. {safety} |
| `new_device` | New sign-in to your Millsway account | Someone signed in to your Millsway account on {occurredAt}. App: {appName}. Computer: {deviceName} ({platform}). {safety} |
| `work_account_linked` | A work account was linked to your Millsway account | A {provider} work account was linked to your Millsway account on {occurredAt}. You can use it to sign in where your team allows it. {safety} |
| `work_account_unlinked` | A work account was unlinked from your Millsway account | A {provider} work account was unlinked from your Millsway account on {occurredAt}. You can no longer use it to sign in to this account. {safety} |

Use these fixed sentences for the existing variants. They are not new fields or email triggers.

| Passage | Existing field value | Sentence |
|---|---|---|
| `{passwordEvent}` | `change=changed` | Your Millsway password was changed on {occurredAt}. |
| `{passwordEvent}` | `change=reset` | Your Millsway password was reset on {occurredAt}. |
| `{passwordEvent}` | `change=added` | A password was added to your Millsway account on {occurredAt}. |
| `{verificationEvent}` | `state=turned_on` | Two-step verification was turned on for your Millsway account on {occurredAt}. |
| `{verificationEvent}` | `state=turned_off` | Two-step verification was turned off for your Millsway account on {occurredAt}. |
| `{verificationEvent}` | `state=authenticator_replaced` | A new authenticator was set up for your Millsway account on {occurredAt}. Your previous authenticator and old recovery codes no longer work. |

Keep the existing footer on all 14 messages, with the new name: “Millsway account email. You can't reply to this message.”

### Errors and diagnostics

**Error language.** Every error includes event, work status and actionable next step. A support ID may follow, never replace the message. Use an inline error for a field, a persistent banner for lost access/connectivity, and a blocking dialog only for a required decision.

| Condition | Example |
|---|---|
| Lost acknowledgement | “We couldn't confirm your save. Your draft is on this device. Check the save before trying again.” |
| Storage full | “This device is out of space. Edits since 10:42 may not be protected. Keep this window open, free space and retry.” |
| Changed access | “You can now view but not edit. Your draft is still private. Ask an Owner for edit access.” |
| Removal | “Access ended. Local copies and unshared drafts for this team were removed. Contact an Owner if this was unexpected.” |
| Locked | “Offline access expired. Your drafts are still on this device. Reconnect and sign in to continue.” |
| Required update | “This version can no longer connect securely. Your drafts are safe on this device. Update and restart to reconnect.” |

**Diagnostics.** Separate mandatory local technical logs from optional reporting. Use a closed event schema: UTC time rounded down to the minute, build, OS family/major, module, allowlisted event/category, elapsed-time bucket and random correlation ID. The buckets are under 100 ms, 100 ms to under 1 s, 1 s to under 10 s, 10 s to 60 s inclusive, and over 60 s. No raw exceptions, stack memory, screenshots, dumps, request bodies, paths, URLs, identifiers of people/teams/companies, names, tickers, file contents, provider data, AI text, passwords, keys or tokens. Apply at source including native, proxy and worker logs. Rotate locally at 1 MiB, keep five files; restrict access to the active OS user. Preview the exact sanitized bundle before explicit export.

Use a first-party, schema-validated endpoint for optional diagnostics, not a third-party crash service. Off by default and off on unknown consent. An unclean-exit marker can generate a coarse crash event next launch, never a dump. Show the field list and sample before consent. Check consent at collection and dispatch; on opt-out stop collection, cancel unsent uploads and clear the optional queue. Reject unrecognized fields. Store accepted events separately, without cross-team identifiers, for at most 30 days from service receipt. Expire them by that deadline and exclude them from team backups. Do not rely on opt-in telemetry to measure uptime.

### Step 3 screen text

**Amendment 7 · Approved.** Review baseline: [English screen strings](https://github.com/ChibikeEchendu1/stock-research-desktop/blob/bd1b2ffdbe8fbbe9f0f54d5b4e8ead2ddc27fbff/desktop/ui/src/strings/en.ts) and [Team limits table](https://github.com/ChibikeEchendu1/stock-research-desktop/blob/bd1b2ffdbe8fbbe9f0f54d5b4e8ead2ddc27fbff/desktop/ui/src/screens/settings/Limits.tsx#L96) at `bd1b2ffdbe8fbbe9f0f54d5b4e8ead2ddc27fbff`. For step 3 wording not already specified in this design, keep the English text at that revision except as listed below. This review excludes account emails, team-limit edit dialogs and later additions, including step 4 notices. It does not change the operations behind the messages.

**Feature column.** Show the [roadmap names](../../README.md) for **every** feature in each [limit definition](https://github.com/ChibikeEchendu1/stock-research-desktop/blob/bd1b2ffdbe8fbbe9f0f54d5b4e8ead2ddc27fbff/contracts/settings/team-limits.json), in order. Keep the codes in the registry, not in the displayed text. Each ID still has its own row.

| Stable ID | Feature |
|---|---|
| `offline_access` | Data protection and recovery |
| `ai_conversation_lifetime` | AI research chat, Data protection and recovery |
| `implied_vs_reported_revenue` | Unit economics and customers |
| `largest_holder`, `top_ten_holders` | Ownership and workforce |
| `price_freshness` | Stock details and peer comparison |
| `receivables_growth_gap`, `inventory_growth_gap`, `bookings_growth_gap`, `adjusted_eps_gap` | Financial history and red flags |
| `terminal_value_share` | Discounted cash flow and sensitivity |
| `valuation_methods_spread` | Valuation comparison |

**Two rules for error messages.**

1. Use at most one work-status sentence per message, and only one that fits the action. Count a status already in the main text, even if a `work.*` string says it differently. For example, an unconfirmed settings change is not a research draft. For a lost research save acknowledgement, use the draft-specific example above when the draft is protected.
2. Say local data **was removed** only after removal finishes. While it is still being removed, including when cleanup must resume at the next start, use the pending wording. This also applies to `work.removed` and the removal example above. Ordinary sign-in expiry keeps private drafts; it is not a sign-out.

**Sign-out messages.** The service error and start screen use the same wording for a full sign-out. The table distinguishes pending from completed [section 6 cleanup](#6-synchronization-offline-access-and-recovery). The `work.removed` rows are status sentences, not additions to the complete messages.

| Key | Cleanup | Reviewed text |
|---|---|---|
| `error.service.sessionEnded`, `outcome.session_ended` | Pending | This device was signed out of all your teams. The app will finish removing local copies and unshared drafts before you can reopen any of your teams on this device. Sign in again to continue. This device will appear as new in My devices. |
| `error.service.sessionEnded`, `outcome.session_ended` | Complete | This device was signed out of all your teams. Local copies and unshared drafts for your teams were removed from this device. Sign in again to continue. This device will appear as new in My devices. |
| `error.service.deviceSignedOut` | Pending | An Owner signed this device out of this team only. The app will finish removing this team's local copies and unshared drafts before you can reopen the team here. To return, sign in again as a new device. |
| `error.service.deviceSignedOut` | Complete | An Owner signed this device out of this team only. Local copies and unshared drafts for this team were removed from this device. To return, sign in again as a new device. |
| `work.removed` | Pending | The app is removing local copies and unshared drafts from this device. |
| `work.removed` | Complete | Local copies and unshared drafts were removed from this device. |

**Settings, search, drafts and recovery.** The personal settings note identifies the displayed copy, not a queued change. The existing test search announcement `search.openLater` stays “{name} can’t be opened from search yet.” The editor's protection status refers to the last acknowledged write, not the last keystroke.

| Key | Reviewed text |
|---|---|
| `settings.timeZone` | Times are shown in this device's time zone ({zone}). |
| `settings.personal.device` | Showing the personal settings saved on this device. |
| `draft.failed` | Editing is paused. Your text up to {time} is protected on this device. |
| `draft.failedNone` | Editing is paused. No changes to this record have been protected on this device yet. |
| `draft.goToWriter` | Go to the editing window |
| `sample.hint` | Test build only. Your edits start as a private draft on this device. |
| `recovery.notice.one` | You have 1 private draft on this device. Choose what to do with it. |
| `recovery.notice.other` | You have {count} private drafts on this device. Choose what to do with them. |
| `recovery.localEdit` | Last edited on this device |
| `recovery.discardBody` | This will erase the private draft from this device. You can’t undo this. The team version won’t change. |
| `recovery.kept` | {title} stays a private draft on this device. |

**Errors and work status.** Use the existing required-update example above for `error.service.updateRequired`.

| Key | Reviewed text |
|---|---|
| `error.service.outcomeUnknown` | The team service didn’t confirm your change. Check whether it took effect before trying again. |
| `work.pending_confirmation` | We couldn’t confirm whether your change took effect. |
| `error.service.denied` | You don't have permission to do that. Nothing was changed. Ask an Owner if you need access. |
| `error.service.lastOwner` | A team needs at least one Owner. Nothing was changed. Offer ownership to another member and wait for them to accept, then try again. |
| `error.service.noOwnerCanSignIn` | That change would leave no Owner able to sign in to the team. Nothing was changed. Keep a sign-in method that at least one Owner can use. |
| `error.service.changed` | Someone else changed this first. Your change wasn’t saved. Review the latest version before trying again. |
| `error.category.cursor_expired` | This device's copy of team data needs a full refresh. |
| `error.local.draftOutOfOrder` | The app skipped an edit that arrived out of order. Check the text in the editing window. |
| `error.local.notWriter` | This window can’t edit the record. Your edit wasn’t saved. Go to the editing window to continue. |
| `error.local.storageFull` | This device is out of space. Keep this window open, free up space, then try again. |
| `error.local.storageFailed` | The app couldn’t save this change on this device. Try again. |
| `error.local.unavailable` | The app couldn’t access storage on this device. Open Help for next steps. |

**Account and team confirmations.**

| Key | Reviewed text |
|---|---|
| `account.lastOwner` | You are the only Owner of {team}. Before you can leave, offer ownership to another member and wait for them to accept. |
| `ownership.lastOwner` | You are the only Owner. Before you can step down or leave, offer ownership to another member and wait for them to accept. |
| `account.deleteNote` | Continue in your browser to delete your Millsway account. You’ll need a recent sign-in and email confirmation. Deleting it also ends your sign-in to every other Millsway app that uses it. Each signed-in device will erase this account’s local copies and unshared drafts when it next connects. Work you shared stays with your teams, marked Former member. |
| `leave.body` | You will lose access to {team} and its companies. Each device will remove this team’s local copies and unshared drafts when it next connects. To return, an Owner must invite you again. |
| `signOut.body` | Signing out ends your session on this device for every team. Your local copies and unshared drafts on this device will be erased. To return, sign in again as a new device. |
| `member.removeBody` | {member} will lose access to {team} and its companies. Their devices will remove this team’s local copies and unshared drafts when they next connect. Research they already shared stays with the team. |
| `memberDevices.signOutBody` | {member} will lose access to {team} on {device} only. When that device next connects, it will remove this team’s local copies and unshared drafts. Other teams aren’t affected. To return, the member must sign in there again as a new device. |
| `grants.removeBody` | {member} will lose access to {company}. Their devices will remove this company’s local copies and unshared drafts when they next connect. Research they already shared stays with the team. |
| `ownership.stepDownBody` | You’ll stay a member with your current company access. You’ll no longer be able to restore earlier research versions or manage the team’s name, members, invitations, company access, ownership, sign-in rules or limits. |
| `policy.conflict` | Someone else changed the sign-in rules. Your changes are still in the form and haven’t been saved. Compare them with the latest rules before saving again. |

## 8. Installation, update and export components

| Platform | Packaging and support | Update path |
|---|---|---|
| Windows 11 | Store-distributed MSIX for x64 and ARM64, Windows Desktop target, minimum `10.0.22000.0`. Declare requirements in the Store and package. Validate WebView2 Evergreen before constructing the UI; show a native repair path if unavailable. | Use Store-managed updates and StoreContext to discover and stage permitted downloads. Save window/draft state, apply at the restart boundary and verify the installed build. If system policy prevents silent installation, show the required Store action rather than claiming success. |
| macOS | Three latest generally available major versions, recalculated for every release; at this review 27, 26 and 15. Apple silicon and compatible Intel Macs. Developer ID signed app with hardened runtime, signed per-user installer targeting `~/Applications`, OS range check, Apple notarization and stapled tickets. | Sparkle 2, signed release feed artifacts over HTTPS, automatic checks/downloads and installation on quit/relaunch. Check version, OS compatibility, update signature and app signing identity before replacement. |

Provide a plain-language support explanation on the download/Store listing and installer compatibility path. Do not silently narrow hardware support to make a test pass. Recheck the OS list, package eligibility, release certificates and consent behavior on clean devices for each release. Signing identities, Store publishing and Apple program access are future release prerequisites, not acquired by this design.

**Security floor.** Publish a signed OS/channel policy at a separate update endpoint containing minimum build, compatible release, expiry, reason and release notes. Use platform verification libraries and a pinned release trust root. Publish the new installer before raising the floor. Before opening a team connection check policy freshness, never lower a known floor on an older response, and fail to offline mode if the policy cannot be verified. No team traffic below a known minimum. Ingress rejects a stale client before any team operation if the minimum changes during a session; close streams and switch to Update required. The update endpoint is still reachable. An outdated app cannot renew its offline lease.

**Safe restarts.** Never interrupt unresolved local writes. Stage separately, verify, flush, close and reopen. For a schema change, create a protected migration copy, migrate transactionally, verify record and draft identities, content, sequences and pending receipts, then switch the active pointer. On failure keep the original encrypted store and offer Retry/Repair; do not replace it with an empty database, downgrade an incompatible schema or bypass the security floor. Purge obsolete copies after successful validation. Show What changed once per installed build. A failed download or policy-blocked install remains visible and retryable.

**Shared output contracts in 00.** Apache ECharts supplies plots from a typed, permission-filtered series model; the accessible table uses exactly the same rows. The service prepares an authorized immutable export projection (snapshot/version, labelled series and values, evidence, omissions, limitations, attribution and report state). Recheck permission and redistribution rights when queuing and releasing an output; delete temporary files on success, cancellation or failure.

**Renderer choices for 20, not implementation in 00.** Render PDF with Playwright for .NET and isolated headless Chromium using local print templates; generate chart images from the same series. Generate Word via Open XML SDK with real headings, tables, image descriptions and footers. Never run uploaded markup or fetch external resources in the renderer. Feature 20 owns required page statements, draft watermark, publication and Viewer access to published reports; 04's separate company export remains unavailable to Viewers.

## 9. Verification and release gates

**Reference setup for acceptance.** Windows 11 x64 laptop (four cores, 16 GB RAM, SSD, integrated graphics) and MacBook Air M1 with 16 GB and SSD. Also run compatibility suites on Windows ARM64, supported Intel Macs and each supported macOS major. Use release builds, default security and encryption, 100% and 200% scale, a single and a mixed-scale dual monitor. Run offline, with a controlled 100 ms round trip, and under disconnection/recovery. Exercise two users on separate operating systems plus a Viewer, a second team, a restricted company and duplicate tickers. Native packaged-host runs are required; simulated browsers alone do not establish accessibility, performance or installation.

Use C++ unit and storage fault tests, React component and keyboard tests, shared message fixtures against both hosts, service integration tests against PostgreSQL, and native automation plus human screen-reader checks. Exercise migrations from every supported schema. Inject power loss, simultaneous saves, grant revocation during a fetch, disk-full and update failures. Use synthetic data and stub external adapters. Store only sanitized timing and scenario evidence. Feature-specific data cannot be claimed as verified by a placeholder.

### Performance protocol (Z24)

Prepopulate 5,000 granted companies, restricted decoys, topic metadata and a cached selected company; no external provider dependency. Use a five-year, three-scenario fixture with eight initial quarters and 20 revenue lines for cross-platform timing. Run 30 measured trials per platform and scenario, reset to the same saved state, include cold process launches with warm data and report median, p95 and maximum. Investigate **any** miss; do not average platforms or replace a target with a percentile. Record the hardware, build, input scale and conditions. Final forecast and sensitivity sign-off requires the approved 15 and 17 implementations and their representative fixtures.

| Measure | Start → end | Required |
|---|---|---|
| Startup | OS launch → interactive, named shell with working search, not splash | ≤3 s |
| Search | Committed keystroke including debounce → correct, selectable granted results | ≤1 s |
| Company | Open command → interactive cached context and first view | ≤2 s |
| Forecast | Accepted driver change → linked statements, scenarios and checks visibly updated | ≤0.5 s |
| Sensitivity | Input change → all 25 cells and ranked bars/table ready, saved model unchanged | ≤2 s |
| Shared change | Service commit → second online client's correct visible revision or conflict notice | ≤30 s; test just after a poll and during pagination |
| Availability | Continuous synthetic authenticated read and reversible write probes per minute from two independent locations. Count unavailable time including unannounced outages; exclude only preannounced maintenance from numerator and denominator. Treat missing evidence as unknown, not success. | ≥99.5% each calendar month; 216 minutes maximum outage in a 30-day month without exclusions |

### Acceptance evidence by criterion

Every row is a planned verification, not a claim that software exists. Capture platform/build, fixture, expected and observed outcome and sanitized evidence for each. When a dependency is absent, record “not yet verified”, not a pass.

| ID | Exercise | Pass condition |
|---|---|---|
| Z1 | Fresh installs across the support matrix; repeat on Windows 10 and the fourth-newest Mac release. | Supported builds launch; unsupported installs are refused with a useful explanation. |
| Z2 | Verify Store package identity and notarized Mac app/installer offline and online on clean standard-user devices. | Valid signatures and tickets, no trust or unknown-developer warnings, no elevation where per-user supported. Ordinary OS consent is allowed. |
| Z3 | Resize, zoom, go offline, reconnect and inspect all workspace routes. | Team, search, account, status, true last sync and remaining access stay visible and readable. |
| Z4 | Use both platform shortcuts with 5,000 entries, overlapping tickers and inaccessible peers. | Only granted team matches and permitted topics; no restricted hints or stale responses. |
| Z5 | Open two companies on different monitors, change topic and resize, restart, then disconnect one display. | Correct team, bounds and topics return; missing display does not strand a window. |
| Z6 | Create team, accept immediately, cancel/resend, try old invitation and try at seven days. | Creator is first Owner; only a valid invitation joins once and creates no grant. |
| Z7 | Switch A to B with two windows and a draft; cancel, then confirm, then remove A remotely. | One prompt, no mixed content, correct restored titles, no draft sharing; only A is purged. |
| Z8 | Test password and each allowed/disabled work method under optional, Owner-only and everyone policies; change policy. Sign in again on one installation with another still signed in. | Only permitted methods enter the team and the appropriate second step applies. One entry for the installation; its old session and refresh tokens no longer work. The other installation stays signed in. |
| Z9 | Attempt last-Owner deletion, transfer, then delete with another signed-in device offline. Reconnect it and inspect authentication, contacts, local data and prior versions. | Last Owner protected; sign-in removed and former-member attribution preserved. At next contact the other device purges the deleted account's data and drafts across teams, not another account's data. |
| Z10 | Request unauthorized company data directly and via links, objects, changes and export; revoke during sync. | No object, name, count or queued payload disclosed; writes refused and local scope purged. |
| Z11 | Run the save contract for every registered type, including no-op, lost acknowledgement, concurrent edits, restore and frozen create. | Exactly one attributed version per accepted change, correct field history, no duplicates or immutable edits. |
| Z12 | Trace synthetic connector invocations and inspect local storage, messages, logs and bundles using test markers. | All provider/AI calls originate on the service; no credential reaches the desktop. |
| Z13 | Compare the registry and rendered limits; edit, reset and race a change; repeat as non-Owner. | Complete default/current/unit/feature/change metadata, audited atomic changes, no unauthorized edits. |
| Z14 | Capture all 14 templates and their wording variants, plus attempted mail for membership, grants, mentions, research, retention and flag changes. | Subjects, bodies, recipients and link expiries match sections 4 and 7. No research or secrets; other notices remain in-app. |
| Z15 | Exercise each error category including disk full, conflicting save, expiry and lost response. | Every message describes event, actual work state and a usable next action. |
| Z16 | Force quit mid-typing, paste, undo and during save; restart offline and online, then expire and revoke access. | Recover committed unsaved input under correct identity, no automatic share; expiry retains, revocation removes. |
| Z17 | Seed all excluded data classes into synthetic workflows, failures and filenames; inspect rotated logs, preview, bundle and reports. | No excluded values, raw dumps or unapproved fields anywhere. |
| Z18 | Fresh profile, opt in, queue offline, opt out and reconnect. | No default collection/transmission of optional diagnostics; queued data cleared and no later upload. |
| Z19 | Stage a signed update with private drafts and pending receipts; interrupt download, migration and restart. | Normal path applies on restart with notes; faults preserve intact data and a recoverable path. |
| Z20 | Raise the signed floor above the installed build, monitor traffic, work offline, expire lease and update. | No team connection below the known floor; update available, offline limit respected, drafts intact. |
| Z21 | Complete all flows by keyboard with Narrator and VoiceOver, high contrast, reduced motion and enlarged text. | Logical focus and labels, usable 200% layout, no pointer-only actions or AA contrast failures. |
| Z22 | Inspect every chart and status without colour, including missing values and the high-contrast theme. | Table and plot agree; shape/text identifies all states and series. |
| Z23 | Switch OS locale, each of the 14 number and date/time overrides independently and time zones around midnight and daylight-saving transitions. | Correct separators, local instants, unchanged fiscal dates, visible currency and units. |
| Z24 | Execute the seven measurements above, including an observed full service month. | Each bound met separately. A local benchmark cannot certify monthly availability. |
| Z25 | Supply verified organizational MFA, unconfirmed evidence, password, recovery and reused recovery code. | No double challenge after trusted proof; otherwise required app step, successful single-use recovery only once. |

**Additional release evidence:** monthly isolated restore and rollback; seven-day and 1/30-day boundaries across sleep, restart and clock changes; same account on two devices; grant downgrade while a draft is open; quota and retention expiry during sync; menu equivalence, crash recovery and real sign-in provider integration under authorized test tenants before release. No purchases or external sign-ups are part of this design.

## 10. Technology and license references

Official sources reviewed 31 December 2026. The major versions below are the selected compatibility baselines. Release links identify reviewed versions, not permanent patch pins. At implementation lock exact supported, patched releases within those lines. Bring a major-version change or unsupported baseline back for review rather than silently substituting it. Section 1.2 governs tool installation. Verify distribution terms, third-party notices and both platform matrices again before every release. Keep required notices accessible in Help and distribution documentation.

| Choice | Evidence and obligation |
|---|---|
| Common-password list | SecLists [Pwdb_top-1000000.txt](https://github.com/danielmiessler/SecLists/blob/f79c915b715cd42f08358999605e04fa0874dfe3/Passwords/Common-Credentials/Pwdb_top-1000000.txt) · [MIT license](https://github.com/danielmiessler/SecLists/blob/f79c915b715cd42f08358999605e04fa0874dfe3/LICENSE). Include the full MIT notice, including the copyright notice, in the service's third-party notices with the filtered file. |
| Build environment | [CMake license](https://cmake.org/licensing/) (BSD 3-Clause), [.NET SDK license](https://github.com/dotnet/sdk/blob/main/LICENSE.TXT) (MIT) and the PostgreSQL terms below. Use [standard GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners#standard-github-hosted-runners-for-public-repositories) for this public repository; verify labels and image capabilities before use. No paid runners. |
| Browser pages | ASP.NET Core 10 [Razor Pages](https://learn.microsoft.com/en-us/aspnet/core/razor-pages/?view=aspnetcore-10.0), [Identity](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-10.0) and [form protection](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery?view=aspnetcore-10.0), under the ASP.NET Core license below. |
| Windows host | Microsoft [Evergreen deployment](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/distribution), [local content](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/working-with-local-content), [private profiles](https://learn.microsoft.com/en-us/microsoft-edge/webview2/reference/win32/icorewebview2controlleroptions), [message security](https://learn.microsoft.com/en-us/microsoft-edge/webview2/concepts/security) and [Credential Manager](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-credwritew). Use the installed runtime; review Microsoft SDK/loader redistribution terms for the chosen SDK. |
| Mac host | Apple [WKWebView](https://developer.apple.com/documentation/webkit/wkwebview), [local schemes](https://developer.apple.com/documentation/webkit/wkurlschemehandler), [message replies](https://developer.apple.com/documentation/webkit/wkscriptmessagehandlerwithreply), [nonpersistent store](https://developer.apple.com/documentation/webkit/wkwebsitedatastore/nonpersistent()) and [Keychain](https://developer.apple.com/documentation/security/keychain-services). System frameworks, subject to Apple SDK terms. |
| UI and charts | [React 19](https://github.com/react/react/releases/tag/v19.3.1) ([MIT](https://github.com/react/react/blob/main/LICENSE)), [TypeScript 7](https://github.com/microsoft/TypeScript/releases/tag/v7.1.2) ([Apache 2.0](https://github.com/microsoft/TypeScript/blob/main/LICENSE.txt)), [Apache ECharts 6](https://github.com/apache/echarts/releases/tag/6.1.0) ([Apache 2.0 and notices](https://github.com/apache/echarts/blob/master/LICENSE)). Bundle locally; retain applicable notices. |
| Local database | [SQLCipher 4](https://github.com/sqlcipher/sqlcipher/releases/tag/v4.22.0), [Community license requirements](https://www.zetetic.net/sqlcipher/community/), [C/C++ API](https://www.zetetic.net/sqlcipher/sqlcipher-api/) and [SQLite durability](https://www.sqlite.org/pragma.html#pragma_synchronous). Build Community from source; include full BSD-style notice and dependency licenses. Do not mistake plain SQLite for encrypted storage. |
| SQLCipher crypto providers | Reviewed 1 January 2027. SQLCipher 4.22.0 includes [CommonCrypto](https://github.com/sqlcipher/sqlcipher/blob/v4.22.0/src/crypto_cc.c), [OpenSSL](https://github.com/sqlcipher/sqlcipher/blob/v4.22.0/src/crypto_openssl.c) and LibTomCrypt providers. On Windows, use [OpenSSL 3.5 LTS](https://github.com/openssl/openssl/releases/tag/openssl-3.5.10), supported until 8 April 2030 ([release strategy](https://openssl-library.org/policies/releasestrat/), [downloads](https://openssl-library.org/source/)). It is under [Apache 2.0](https://github.com/openssl/openssl/blob/openssl-3.5.10/LICENSE.txt) ([license page](https://openssl-library.org/source/license/)). Include that license in the app's third-party notices. OpenSSL 4.0 and 4.1 are not LTS releases. On macOS, use Apple's system [CommonCrypto](https://github.com/apple-oss-distributions/CommonCrypto), subject to Apple SDK terms. |
| Service | [.NET 10 LTS policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core), [ASP.NET Core MIT](https://github.com/dotnet/aspnetcore/blob/main/LICENSE.txt), [PostgreSQL supported releases](https://www.postgresql.org/support/versioning/), [PostgreSQL license](https://www.postgresql.org/about/licence/), [row security](https://www.postgresql.org/docs/18/ddl-rowsecurity.html), [recovery](https://www.postgresql.org/docs/18/continuous-archiving.html) and [Npgsql license](https://github.com/npgsql/npgsql/blob/main/LICENSE). Keep the service current on supported patches. |
| Authentication | [OpenIddict 7](https://github.com/openiddict/openiddict-core/releases/tag/7.10.1) ([Apache 2.0](https://github.com/openiddict/openiddict-core/blob/dev/LICENSE.md)), [PKCE](https://documentation.openiddict.com/configuration/proof-key-for-code-exchange.html), [native OAuth](https://www.rfc-editor.org/rfc/rfc8252.html), [authentication method references](https://www.rfc-editor.org/rfc/rfc8176.html), [Microsoft identity tokens](https://learn.microsoft.com/en-us/entra/identity-platform/id-token-claims-reference), [Microsoft access-token claims](https://learn.microsoft.com/en-us/entra/identity-platform/access-token-claims-reference), [Google OIDC](https://developers.google.com/identity/openid-connect/openid-connect) and [ASP.NET authenticator support](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity-enable-qrcodes?view=aspnetcore-10.0). |
| Release | [Windows 11 releases](https://learn.microsoft.com/en-us/windows/release-health/windows11-release-information), [MSIX minimum](https://learn.microsoft.com/en-us/uwp/schemas/appxpackage/uapmanifestschema/element-f-targetdevicefamily), [Store updates](https://learn.microsoft.com/en-us/windows/msix/store-developer-package-update), [silent staging](https://learn.microsoft.com/en-us/uwp/api/windows.services.store.storecontext.trysilentdownloadstorepackageupdatesasync), [SmartScreen](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation); Apple [macOS list](https://support.apple.com/en-us/109033), [installer checks](https://developer.apple.com/library/archive/documentation/DeveloperTools/Reference/DistributionDefinitionRef/Chapters/Distribution_XML_Ref.html), [notarization](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) and [first-open consent](https://support.apple.com/en-us/102445); [Sparkle 2](https://github.com/sparkle-project/Sparkle/releases/tag/2.11.2) ([MIT plus third-party terms](https://github.com/sparkle-project/Sparkle/blob/2.x/LICENSE), [configuration](https://sparkle-project.org/documentation/customization/)). |
| Export | [Playwright .NET 1](https://github.com/microsoft/playwright-dotnet/releases/tag/v1.66.1) ([binding license](https://github.com/microsoft/playwright-dotnet/blob/v1.66.1/LICENSE), [driver license](https://github.com/microsoft/playwright/blob/main/LICENSE), [PDF API](https://playwright.dev/dotnet/docs/api/class-page#page-pdf)), [Chromium license](https://github.com/chromium/chromium/blob/main/LICENSE) plus bundled component notices, [Open XML SDK 3](https://github.com/dotnet/Open-XML-SDK/releases/tag/v3.5.1) ([MIT](https://github.com/dotnet/Open-XML-SDK/blob/main/LICENSE)). Review font embedding rights separately. |

## 11. Review boundary

The user selected portability rather than a hosting vendor or region. Before real deployment, document the operator, locations, costs, backup isolation, signing identities, email transport, credential provisioning and availability monitoring. Report measured availability after deployment. Do not present local mocks as production readiness. The global provider, AI/web services and first-release scope remain separate [product decisions](../../decisions.md#open-decisions).

The user approved this design for 00, including build amendments 1–8, against the specification linked above. Before building, the build chat rechecks the gate and needs the user's **go**. Each later feature must be scoped and its design approved separately, one at a time. Any new product requirement goes back to the specification owner.
