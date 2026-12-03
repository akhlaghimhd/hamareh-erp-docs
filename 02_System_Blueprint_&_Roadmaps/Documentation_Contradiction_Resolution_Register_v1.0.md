# Documentation Contradiction Resolution Register v1.0

- **Date:** 2026-12-03
- **Status:** Locked
- **Purpose:** Close every known contradiction from the governance audit so implementers have one ruling per topic.
- **Related:** Documentation_Contradiction_and_Correction_Path_v1.0.md (commercial SSOT); this register covers **platform + rules + layer** conflicts.

---

## A. Security & tenancy (closed)

| ID | Conflict | Ruling |
|----|----------|--------|
| A1 | Law 4.4 JWT roles/scopes vs F4 | **F4 wins.** Sanctum + `X-Tenant-ID` (claim + membership) + roles/scopes from DB per request. rules.txt + Tenant Isolation v1.1+ |
| A2 | RLS ENABLE only vs FORCE | **ENABLE + FORCE** on all tenant tables; app role NOSUPERUSER / no BYPASSRLS; migrate role separate. Law 1.3 + Tenant Isolation v1.2 |
| A3 | Tenant from body vs header | Never from body; header or optional subdomain + membership check |
| A4 | Physical purge absolute ban vs retention | Soft-delete default. **Physical purge only** via documented retention policy + scheduled job + referential guards — not ad-hoc DELETE. Law 1.4 remains soft-delete; retention is the only purge path (to be detailed in ops ADR if missing) |

---

## B. Module communication & structure (closed)

| ID | Conflict | Ruling |
|----|----------|--------|
| B1 | Law 2.5 in-memory vs “only API” | **Both, different boundaries.** *External* clients and other systems → versioned HTTP API. *Sync inter-module inside Modular Monolith* → in-memory Service Contract / interface (no internal HTTP). Async state change → Events + Outbox. API Standard “API only” applies to **module external surface**, not forbidding in-process contracts. |
| B2 | Law 6.2 Domain/Application/Infrastructure/API vs Controllers/Services/Models | **Current code structure wins for this phase:** `Controllers, Services, Models, DTOs, Requests, Routes, Events`. Full Clean folder split remains **deferred** (already accepted in Backend Closure). Law 6.2 interpreted as target architecture; Law 6.2 implementation note: do not rewrite all modules solely for folder rename. |
| B3 | Trait name MultiTenantScope vs TenantScoped | **Code name `TenantScoped` is canonical.** Docs may mention historical alias. |

---

## C. Layer placement (closed)

| ID | Conflict | Ruling |
|----|----------|--------|
| C1 | ProductCatalog layer | **Layer 5 Foundation** (with Organization, MasterData, DocumentManagement). Code: `App\Modules\ProductCatalog`. |
| C2 | Pricing layer | **Layer 6 business** (commercial). Docs folder under verticals OK; owns price lists only. |
| C3 | Workflow layer | **Layer 6** (not Foundation). Ownership Matrix workflow section = L6. |
| C4 | ChannelPartner / Marketing | **Layer 6** (not L3, not Branch). |
| C5 | F4/F7 “Layer 2 Identity” label | **Mislabel.** Identity = **Layer 4**. F4/F7 are Identity security ADDs under L4 concerns. |
| C6 | Logical two DB vs one physical | Logical: `hamareh_saas_core` (L1–4) + `hamareh_erp_tenants` (L5–6). Physical may be one PostgreSQL instance. |

---

## D. Data ownership (closed)

| ID | Conflict | Ruling |
|----|----------|--------|
| D1 | Product / item | **ProductCatalog only** (ADR-MD-001). Inventory = stock. |
| D2 | Lead / Opportunity | **Marketing** |
| D3 | Customer / Supplier party | **Business Partner (Master Data / BP standard)** is SoR for party identity. Sales/Purchase may hold **document-level commercial fields** and logical `business_partner_id`; must not fork a second party master. Matrix “customers → Sales” means commercial usage, not parallel party catalog. |
| D4 | RBAC table names | **Canonical:** `tenant_roles`, `tenant_permissions`, `tenant_user_roles`, `tenant_user_scopes`, … (Layer 4 DB). Matrix short names are conceptual. |
| D5 | Identity PK exceptions (`scope_id`, `assignment_id`) | **Accepted deviation** (README_LAYER_ALIGNMENT). Do not mass-rename without migration plan. |

---

## E. Frontend / tooling (closed for docs)

| ID | Conflict | Ruling |
|----|----------|--------|
| E1 | Detail: fixed route + focus vs side panel only | **Product law:** browser path must not expose DB ids; **detail = fixed path + sessionStorage focus** for rich entities. Compact row-select panel allowed for light preview only, not as sole pattern for Company/Member/Role detail. |
| E2 | Dirty form Escape | **Dirty-guard wins:** cannot dismiss with Escape/outside click without confirm when dirty. Operational UI Rules to be amended to match product law 7.14. |
| E3 | toFaDigits | Display numbers with project `toFaDigits` for general UI text; **amounts/codes** may use LTR + thousand separators per Operational Rules — both allowed if policy marks field type. |
| E4 | Figma vs /dashboard/ui-guide | **Living ui-guide is runtime SSOT for components;** Figma optional design ref. |
| E5 | pnpm vs npm | **pnpm preferred** for frontend; npm acceptable only if lockfile already npm and migration not scheduled. |

---

## F. Development order & debts (closed as policy)

| ID | Conflict | Ruling |
|----|----------|--------|
| F1 | Kickoff order without ProductCatalog | **Superseded by Dependency Map v2.3:** ProductCatalog → Inventory → Sales → … |
| F2 | Backend Closure “L6 done” | Historical **legacy item model**; does not override ProductCatalog SSOT. |
| F3 | Sales line tables missing full audit columns | **Target:** headers full audit + row_version; lines at minimum `created_at`/`deleted_at`; prefer `row_version` on lines that update independently. Amend Table Def on next sales doc touch. |
| F4 | Debt Register missing older rows | Index rows may be summarized; full text for OPEN debts required. Not a second architecture. |
| F5 | Filename vs content version (Boundary v2.0 file / v2.3 content) | **Content version wins;** rename files when convenient; INDEX must state content version. |

---

## G. Explicitly NOT reopened

- Holding model ADR-003…006  
- Channel ≠ L3  
- Soft-delete default  
- No physical FK across modules  

---

## Implementer checklist

1. Read this register + Correction Path before arguing from an old paragraph.  
2. If two docs still disagree after this date, **this register + newer ADR date wins**.  
3. Code gaps (FORCE RLS in all migrations, ProductCatalog module) are **implementation debt**, not open architecture votes.

**Status: All listed contradictions have a single ruling as of 2026-12-03.**
