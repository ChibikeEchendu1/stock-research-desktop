# Product decisions

[Project overview](../README.md) · [Feature roadmap](README.md) · [Company workspace](features/workspace/01-company-workspace.md)

## Confirmed requirements

| Topic | Decision |
|---|---|
| Platforms and stack | Build a Windows and macOS desktop app using C++ and React. Finish the plan before implementation. |
| Team research | Maintain one searchable library. Save revisions and warn about conflicting edits rather than overwriting others' work. |
| Company identity | Share a company profile across listings. Keep ticker, exchange and trading currency specific to each listing. Allow manual profiles marked unverified until confirmed. |
| Financial data | Integrate directly with financial data providers. Search by company name or ticker and show team results separately from provider matches in the same view. |
| AI research chat | Answer questions about the selected company with inspectable sources. Report missing evidence. Do not edit research. |

## Open decisions

| Review | Questions to resolve |
|---|---|
| 01A · Team collaboration | Who can view, edit, verify or restore research? How will shared storage, synchronization, offline edits and conflicts work? |
| 03A · Financial data providers | Which providers cover the target markets? What can the team retrieve, cache and share under the applicable terms? |
| 03B · AI research chat | What evidence may be sent to a service, where may it be processed, and who can access chat history? |
| 04 · Data protection | How will the team protect, back up and recover research and revision history? |
| Technical approach | Qt 6, Qt WebEngine, Qt WebChannel, TypeScript and SQLite are candidates, not selections. A local database alone does not define team sharing. |
| Feature reviews | Decide data entry and imports, model assumptions and report formats within the relevant specifications. |
| First release | Choose the smallest useful set of features and later phases independently of the documentation order. |
