# Product decisions

[Project overview](../README.md) · [Feature roadmap](README.md) · [Company workspace](features/workspace/01-company-workspace.md)

## Confirmed requirements

| Topic | Decision |
|---|---|
| Platforms and stack | Build a Windows and macOS desktop app using C++ and React. Finish the plan before implementation. |
| [Team access](features/workspace/01a-team-collaboration.md) | Maintain one searchable library with explicit company grants. Assign Editor or Viewer separately per company. Owners manage membership and grants. Viewers can comment and reply but cannot edit research. Editors and Owners can resolve and reopen discussions. |
| Version history | Record each save's author, time and field changes. Keep earlier versions and warn about conflicting edits. Only an Owner with company access can restore a version, as a new save with a required reason. |
| [Research progress](features/workspace/02-guided-research-and-progress.md) | Share topic status per company with attribution. Use Not started, In progress, Ready for review, Complete and Not applicable (reason required). Any Editor or Owner may mark Complete. Editing a Complete topic keeps it Complete with an **Edited since complete** flag. Count research topics only, overall and by area, excluding Not applicable and rounding down. No assignments; coordinate in comments. |
| [Sources and evidence](features/workspace/03-sources-and-evidence.md) | Every number is Sourced, an Estimate, an Assumption or Calculated; estimates and assumptions need an explanation. Missing evidence warns but never blocks status. Keep dated links with locations and optional uploaded files under company access; no automatic page copies. First-hand team observations are valid sources. Ship an original, release-verified starter directory; Editors and Owners add team links and only Owners retire them. |
| [Data providers](features/workspace/03a-financial-data-providers.md) | Start with SEC EDGAR and OpenFIGI. Shortlist Twelve Data and EODHD for global profiles, statements and prices, chosen after written confirmation of terms. A shared team service holds provider keys and makes all provider calls. Save provider data only where terms allow; otherwise cache it for the permitted period. Enforce recorded entitlements, including on export. |
| [Protection and recovery](features/workspace/04-data-protection-and-recovery.md) | Encrypt service and local data; keep keys off teammates' computers. Daily backups kept 30 days, weekly kept 6 months. Deleted companies recoverable by Owners for 30 days. Offline limit 7 days, adjustable 1-30. Two-step verification is a team choice. 100 MB per upload within a team quota. AI conversations kept 1 year by default, adjustable from 30 days to unlimited, with 14 days' notice. Owners and Editors with company access can export a company. |
| [Company profile](features/business/05-company-and-leadership-profile.md) | Six topics: leadership and board, history, products and services, catalysts and drivers, long-term and cyclical trends, target markets. Flexible leader list with roles and dated tenure; optional board independence and committees from filings. One shared product list reused by later topics. Catalysts record expected timing, status and outcome. No leader communication rating. |
| [Operations](features/business/06-operations-and-supply-chain.md) | Six topics: production, sales channels, suppliers, commodity exposure, R&D, intellectual property. Shared supplier list linked to products. Suppliers and commodities carry a dependency level (Low, Medium, High, Unknown); Unknown is neutral but listed for follow-up. Highlight a product when any linked supplier is High. IP recorded as notes per product. |
| [Risks and disclosures](features/business/07-risk-and-disclosure-review.md) | One shared risk list across legal, regulatory, ethics and filing-change topics. Severity and likelihood (Low, Medium, High, Unknown) shown separately, set by any Editor or Owner. The app compares two SEC filings side by side and highlights changes; teammates record findings. The AI panel can read risks, with a legal-advice note. No legal-service referrals. |
| [Competition and strategy](features/business/08-competition-and-strategy.md) | Thirteen topics. Competitors are linked library profiles with reusable research; a competitor profile created from a company's research inherits that company's grants. Side-by-side comparison grids for competitors, customer experience, hiring, barriers and sales. Structured Five Forces (separate pressure ratings), product life cycle, growth-share matrix and SWOT. Packaging folded into Customer experience. Branded course frameworks replaced with original prompts. |
| Offline work | Keep local drafts private. Recheck access, compare against the latest version and require explicit review before sharing on reconnect. |
| Company identity | Share a company profile across listings. Keep ticker, exchange and trading currency specific to each listing. Allow manual profiles marked unverified until confirmed. |
| Financial data | Integrate directly with financial data providers. Search by company name or ticker and show team results separately from provider matches in the same view. |
| [AI research chat](features/workspace/03b-ai-research-chat.md) | Answer questions about the selected company with inspectable sources; report missing evidence; never edit research or recommend trades. Use a cloud AI service called only through the shared team service. Read saved research and files plus web search labeled separately. Send provider data only where terms allow. Editors and Owners only. Conversations are private with optional sharing, kept until deleted within an Owner-set team maximum. |

## Open decisions

| Review | Questions to resolve |
|---|---|
| Global data provider | Twelve Data or EODHD, after confirming seats, storage, attribution, exchange fees and distribution rights in writing. |
| AI and web search services | Select services meeting the 03B requirements: no training on team data, stated retention and processing location, and business terms. |
| Technical approach | Qt 6, Qt WebEngine, Qt WebChannel, TypeScript and SQLite are candidates, not selections. Shared service, synchronization, hosting and backup services remain open. |
| Feature reviews | Decide data entry and imports, model assumptions and report formats within the relevant specifications. |
| First release | Choose the smallest useful set of features and later phases independently of the documentation order. |
