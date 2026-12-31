# 06 | Operations and supply chain

**Approved · Windows and macOS · Uses the shared product list from [05](05-company-and-leadership-profile.md) · Evidence rules in [03](../workspace/03-sources-and-evidence.md)**

## Purpose

Show how the company makes and delivers what it sells, who it depends on, which raw materials affect its costs, how it invests in new products, and how it protects them. The aim is to make concentrated dependencies visible, so the team can see where a single supplier, commodity or channel could hurt the business.

**Confirmed:** Production and sales channels are separate topics. A shared supplier list is linked to the products each supplier supports. Suppliers and commodities carry a dependency level: low, medium, high or unknown. Intellectual property is recorded as notes per product. Unknown dependency levels are neutral but listed for follow-up. A product is highlighted when any linked supplier is High.

## Topics in this feature

Each topic follows 02 (status, progress, notes, comments) and 03 (every number sourced or labeled).

| Topic | Captures | Adapted from step |
|---|---|---|
| Production | How each product is made: in-house or outsourced, locations, capacity notes, improvement plans | 19 |
| Sales channels | Direct and indirect channels, how competitors sell, future channel plans | 19 |
| Suppliers | Shared supplier list, linked products, dependency level | 20 |
| Commodity exposure | Raw materials whose prices affect the company, with dependency level | 21 |
| Research and development | Internal and outsourced R&D, locations, focus areas | 22 |
| Intellectual property | Trademark, patent and copyright notes for each product | 23 |

## Production

For each product from 05, the team records:

| Field | Notes |
|---|---|
| How it is made | **In-house**, **Outsourced**, **Mixed**, **Not applicable** (for example, a pure service) or **Unknown** |
| Where | Countries or facilities, if known |
| Key partners | Contract manufacturers, selected from the supplier list |
| Notes | Capacity, quality issues, automation, constraints |

Company-level notes cover facilities overall and how production might improve. A product marked Not applicable here does not need further production detail.

## Sales channels

A list of channels, each with:

| Field | Notes |
|---|---|
| Channel | For example direct online, company stores, direct sales team, distributors, resellers, marketplaces, partners |
| Type | Direct or indirect |
| Products sold | Selected from the product list |
| Share of sales | Optional; a percentage that is sourced or labeled under 03, or **Unknown** |
| Notes | Strengths, weaknesses and changes |

Separate notes cover how competitors sell and whether their channels are stronger, and how the company might sell in the future. Channel shares that are entered must not total more than 100%; if they total less, the remainder shows as **Unassigned**.

## Suppliers

**The shared supplier list.** Each supplier has a stable ID, name, what it supplies, location, the products it supports (linked to 05), relationship notes and reliability notes. A supplier can also be a contract manufacturer in Production.

**Dependency level.** Each supplier gets one of **Low**, **Medium**, **High** or **Unknown**, with a short reason, for example *"Only qualified source for the main chip; switching takes about a year."* Unknown is the default. The level is a team judgment, recorded and attributed like any other research. Unknown does not count as an evidence warning, but each topic lists its suppliers or commodities still marked Unknown under **Needs a dependency level** so the team can follow up.

**Views.** Teammates can see suppliers by product, or a product's suppliers with their levels. A product with **any** linked supplier marked High is highlighted as **Concentrated supplier risk**, naming the supplier or suppliers responsible.

**Reuse.** Later topics, such as bill of materials in 10, select from this list. A supplier referenced elsewhere cannot be deleted; it can be marked **Former**.

## Commodity exposure

A list of commodities whose prices affect the company, such as copper, oil, wheat or electricity. Each has:

| Field | Notes |
|---|---|
| Commodity | Name |
| How it affects the company | Input cost, selling price or both |
| Products affected | From the product list, or company-wide |
| Dependency level | Low, Medium, High or Unknown, with a reason |
| Hedging or pass-through | Whether the company hedges or passes price changes to customers, if known |
| Notes | Past impact, cited where possible |

If the company has no meaningful commodity exposure, the team marks the topic Not applicable with a reason, under 02. This feature records exposure; it does not fetch or chart commodity prices.

## Research and development

Notes on internal R&D (focus areas, locations, team size if known) and outsourced R&D (partners, locations, material arrangements). R&D spending figures belong to financial topics in 14; R&D notes can cite them.

## Intellectual property

For each product from 05, three optional note fields: **Trademarks**, **Patents** and **Copyrights**, plus a company-level note for IP that is not tied to one product. Notes can cite sources, such as an official registry entry recorded under 03.

The starter directory in 03 links to official trademark, patent and copyright search services. The app does not search registries itself or judge whether IP is valid or enforceable. The topic shows a standing note that IP questions may need a qualified professional.

## Rules and edge cases

| Situation | Required behavior |
|---|---|
| Company sells only services | Production can be Not applicable per product; commodities and IP topics may be Not applicable with a reason. |
| Product added later in 05 | It appears in Production and Intellectual property with empty fields, not as complete. |
| Product discontinued in 05 | Its entries stay, labeled discontinued. |
| Supplier referenced elsewhere is removed | Deletion blocked; mark Former instead. |
| Channel shares total over 100% | Saving is refused with an explanation. |
| Dependency level changed | Recorded with author, time and reason, under 01A. |
| Viewer | Read-only; can comment. |

## Workbook adaptation

| Step | What carries over | What changes |
|---|---|---|
| 19 · Production and distribution | How each product is produced, improvement ideas, direct and indirect sales, competitors' channels, future sales strategy | Split into Production and Sales channels. Linked to the shared product list instead of ten fixed slots. Optional channel shares. |
| 20 · Suppliers and components | Up to five largest suppliers with relationship, location and reliability | Unlimited shared supplier list linked to products, with a dependency level. |
| 21 · Commodities exposure | Up to five commodity exposures | Unlimited list with affected products, dependency level and hedging notes. |
| 22 · Research and development | Internal and outsourced R&D | Same scope; spending lives in financial topics. |
| 23 · Intellectual property | Trademark, patent and copyright details for up to ten products | Notes per product from the shared list, plus company-level notes. Registry links move to the 03 starter directory. |

## Acceptance criteria

| ID | Scenario | Expected result |
|---|---|---|
| O01 | Open Production for a company with 12 products. | All 12 appear from the shared list; none is treated as complete. |
| O02 | Mark a service product's production Not applicable. | It needs no further production detail. |
| O03 | Enter channel shares of 60% and 30%. | 10% shows as Unassigned. |
| O04 | Enter channel shares totaling 110%. | Saving is refused with an explanation. |
| O05 | Add a supplier linked to two products with dependency High and a reason. | Both products list the supplier with its level; the change is attributed. |
| O06 | A product has three suppliers: one High, one Low, one Unknown. | The product is highlighted as concentrated supplier risk, naming the High supplier. The Unknown supplier appears under Needs a dependency level, with no evidence warning. |
| O07 | Try to delete a supplier used in 10. | Deletion is blocked; it can be marked Former. |
| O08 | Add copper as an input-cost commodity, High, affecting one product. | It appears with its level, reason and linked product. |
| O09 | Add trademark and patent notes for a product with a registry citation. | Notes appear under that product with the citation. |
| O10 | A Viewer opens each topic. | All content is read-only; comments work. |

## Open questions for related features

- **10 · Unit economics:** How bill of materials uses the supplier list and commodity exposure.
- **14 · Financial history:** R&D spending figures.
- **19 · Dashboard:** Whether to show supplier and commodity dependency summaries.
