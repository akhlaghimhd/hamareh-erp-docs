# Documentation Contradiction and Correction Path v1.0

- **Date:** 2026-12-03
- **Status:** Locked governance record
- **Purpose:** Explicitly list incomplete/summary docs, resolve contradictions, and record the **correction path** so implementers never mix superseded schemas with current SSOT.

---

## 1. Classification of document quality

### A. Implementation-ready (use for new code)

| Area | SSOT documents |
|------|----------------|
| Product | ADR-MD-001, Domain Architecture, Table Def v1.0, Capability Catalog |
| Pricing | ADR-MD-002, Pricing Capability+Tables v1.0 |
| Inventory | ADD-05 v1.1, Inventory Table Def **v1.1**, Capability Catalog |
| Sales/Purch | ADD-06 v1.1, Sales_Procurement Table Def **v1.1**, Capability Catalog |
| Manufacturing | ADD-08 v1.1, Manufacturing Table Def **v1.1**, Capability Catalog |
| Marketing | ADD v1.0, Table Def **v1.1**, Capability Catalog |
| Channel | ADD v1.2, Wave Plan, Matrix, Interaction Rules, Tables v1.0 |
| Finance | ADR-FIN-*, FIN Capability Catalog, fin tables |
| Boundaries / Ownership | Boundary **v2.3**, Ownership Matrix **v1.2**, Readiness Index v1.0 |

### B. Incomplete or summary-only (do not treat as full build spec)

| Document | Gap | Correction path |
|----------|-----|-----------------|
| `Procurement_Sales_Table_Definitions.md` (Aug 2026) | `item_id`, no company_id, Lead under Sales era | **Superseded by** `Sales_Procurement_Table_Definitions_v1.1.md` |
| `mfg_production_table_definitions.md` | `item_id` / inv_items references | **Superseded by** `Manufacturing_Table_Definitions_v1.1.md` for product keys; keep file for work_center/routing history only |
| `Inventory_Logistics_Module.md` (narrative) | Pre-ProductCatalog item master language | Follow ADD-05 v1.1 + Inventory Table v1.1 |
| HR `01_hr_management_tables.md` | Tables only; no Capability/Wave | **Remain skeleton** until dedicated ADR — not commercial-chain blocker |
| Project `01_project_management_tables.md` | Tables only; weak service-fulfillment contract | **Remain skeleton**; service fulfillment profile routes here later via ADR |
| Channel Table Definitions v1.0 | Lighter than Sales v1.1 | Enough for P1; deepen when coding agreement product scope |
| Module Entitlement (platform) | DEBT-MD-004 still open | New ADR after ProductCatalog W0 in code |
| Contracts & Subscriptions | Flags only on product | Future ADR — do not invent tables in ProductCatalog |
| `Backend_Phase_Closure_Report_L1_to_L6` (2026-09-10) | Declares L6 closed on **legacy item model** | **Not invalid for history**; does **not** mean new ProductCatalog model is implemented in code |
| Dependency Map v2.2 (2026-12-02) | Missing ProductCatalog / Pricing nodes | Corrected in v2.3 (this correction wave) |
| INDEX.md | Dated 2026-12-02; missing Product/Pricing readiness | Updated in this wave |

### C. Contradictions resolved (normative rule)

| Topic | Old statement | Current SSOT | Resolution |
|-------|---------------|--------------|------------|
| Who owns product/item? | Inventory / MasterData drafts | **ProductCatalog only** | ADR-MD-001 Accepted; Ownership Matrix v1.2 |
| Line key on SO/PO/BOM | `item_id` → inv_items | **`product_variant_id`** | Table Defs v1.1 Sales/Inv/MFG |
| Lead SoR | Sales tables in old DDL | **Marketing** | Boundary v2.3; Sales ADD-06 |
| company_id on trade docs | Often missing | **Required on headers** | Sales/Inv/MFG v1.1; DEBT-MD-005 remains until **code** lands |
| Prices on product | Risk of storing on catalog | **Pricing module** | ADR-MD-002 |
| Channel vs L3 Partner | Confusion risk | L6 operational vs L3 platform | Channel ADD v1.2 |
| Closure “L6 near 100%” | Read as “done forever” | Means **legacy scope closed Sep 2026** | See §3 migration path |

---

## 2. Correction path (ordered)

### Path for documentation (done in this wave)

1. Mark superseded DDL files with banner (Sales Aug file, MFG Aug file).  
2. Bump Dependency Map to include ProductCatalog + Pricing + correct order.  
3. Update Debt Register: architecture design debts for MD-001/002/003 **design-closed**; **code migration** stays open.  
4. Refresh INDEX.md pointers to v1.1 commercial SSOT.  
5. This file becomes the conflict-resolution SSOT.

### Path for codebase (not done by docs alone)

| Step | Action |
|------|--------|
| C1 | Implement ProductCatalog W0 from Table Def v1.0 |
| C2 | Stop writing to inv_items as master; migrate or dual-read then drop |
| C3 | Sales/PO/BOM lines → product_variant_id + company_id |
| C4 | Remove any Lead tables from Sales module if present |
| C5 | Align Inventory balances to variant_id |
| C6 | Close DEBT-MD-001…005 in register only when code+tests prove it |

**Rule:** Documentation SSOT already points to the target model. Any code still on `item_id` is **legacy debt**, not an alternate valid architecture.

---

## 3. How to read Backend Closure Report after 2026-12-03

`Backend_Phase_Closure_Report_L1_to_L6_v1.0.md` remains valid as a **historical operational closure** of the pre-ProductCatalog backend scope.

It must **not** be cited to justify:
- keeping product master inside Inventory,
- skipping ProductCatalog,
- treating commercial Table Defs v1.1 as optional.

New commercial work follows **Commercial_Modules_Documentation_Readiness_Index_v1.0** + this Correction Path.

---

## 4. Incomplete modules — explicit stance

| Module | Stance |
|--------|--------|
| HR | Skeleton tables OK; no claim of payroll compliance completeness |
| Project | Skeleton; not yet formal ServiceExecution owner beyond logical fulfillment profile |
| Contracts/Subscriptions | Out of scope until ADR |
| Communication Inbox | Future module |
| Module Entitlement platform-wide | DEBT-MD-004 OPEN |

Do not expand these into fake completeness in indexes.

---

## 5. Final statement

- Contradictions on **product ownership, line keys, Lead SoR, pricing owner** are **resolved in favor of Dec 2026 SSOT**.  
- Older DDL files are **historical / superseded**, not dual standards.  
- Remaining OPEN debts are primarily **implementation and platform entitlement**, not “two architectures at once.”

**Correction path registered: 2026-12-03.**
