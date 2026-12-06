# ProductCatalog Debt Register v1.0

- **Version:** 1.0
- **Status:** Open — baseline after Commercial W0/W1 implementation review
- **Date locked:** 2026-12-06
- **Module / Layer:** `ProductCatalog` — Layer 5 (ERP Foundation)
- **Code baseline reviewed:** Backend `hamarehSaasErp` develop @ `8b8a399` (ProductCatalog W0/W1 tables + services)
- **Parent docs:**
  - ADR-MD-001 ProductCatalog Ownership and Multidimensional Model
  - ProductCatalog_Domain_Architecture_and_Shared_Boundaries_v1.0
  - ProductCatalog_Table_Definitions_v1.0
  - ProductCatalog_Capability_Catalog_and_Wave_Plan_v1.0
- **Comparison baseline:** Advanced product masters (Odoo product.template/product.product, Dynamics 365 Product, SAP Material Master, NetSuite Item) for **gap analysis only** — not a requirement to copy feature-for-feature.

---

## 1. Purpose

This register is the **single source of truth for remaining ProductCatalog debt** after W0/W1 delivery.

Rules:

1. Every remaining work item has a **unique code** (`PC-DEBT-…`).
2. Settlement progress is recorded by changing **Status** and filling **Settled in** (commit / PR / date).
3. Do **not** invent columns or behaviors outside Table Definitions / ADR without an amendment first (Capability Catalog rule).
4. Flags already stored in DB but without domain behavior remain **debt** until enforcement or a downstream module owns the behavior by contract.

### Status values

| Status | Meaning |
|--------|---------|
| `Open` | Not started |
| `In Progress` | Active work |
| `Blocked` | Waiting on another module/ADR |
| `Deferred` | Explicitly postponed with reason |
| `Settled` | Done; evidence in Settled in |
| `Won't Do` | Rejected with ADR note |

### Priority

| P | Meaning |
|---|---------|
| P0 | Blocks correct use of current UI/API or data integrity |
| P1 | Needed for credible commercial catalog (next wave) |
| P2 | Needed for advanced / industry parity |
| P3 | Nice-to-have / commerce polish |

### Wave mapping (suggested)

| Wave | Focus |
|------|--------|
| PC-Debt-W0 | Integrity & enforcement on **existing** flags/fields |
| PC-Debt-W1 | UOM, packaging, attribute rules, matrix quality |
| PC-Debt-W2 | Bundle / multi-nature offering |
| PC-Debt-W3 | Digital / license / subscription contracts (Catalog side only) |
| PC-Debt-W4 | Holding/company catalog visibility |
| PC-Debt-W5 | Commerce content, import/export, audit depth |

---

## 2. Current implemented surface (not debt)

Recorded so settlement does not re-build completed work.

| Area | Implemented (as of 2026-12-06) |
|------|-------------------------------|
| Categories | CRUD, parent hierarchy, soft-delete, unique (tenant, code) |
| Templates | CRUD, lifecycle 1–4, capability flags, base_uom_code, tax_category_code, default_fulfillment_profile 1–5, default variant option |
| Variants | CRUD, SKU/barcode unique, stockable override, batch/serial flags, logistics dimensions/weight, min_order_qty / order_multiple, images table |
| Attributes W1 | Attribute + values, template matrix, generateVariants (cap 500), variant attribute links |
| Cross-module keys | Consumers use `product_variant_id`; Pricing items; Inventory stock; MFG BOM/PO columns aligned |
| Governance | tenant_id, RLS ENABLE+FORCE, soft-delete, row_version optimistic lock on template/variant update |

---

## 3. Debt index (all codes)

| Code | Section | Title | Priority | Wave | Status |
|------|---------|-------|----------|------|--------|
| PC-DEBT-A01 | A Type model | Behavioral product type / policy engine | P1 | W0 | Open |
| PC-DEBT-A02 | A Type model | Cross-flag validation rules | P0 | W0 | Open |
| PC-DEBT-A03 | A Type model | Bundle composition model | P1 | W2 | Open |
| PC-DEBT-A04 | A Type model | Subscription period model (catalog side) | P2 | W3 | Open |
| PC-DEBT-A05 | A Type model | License entitlement model (catalog side) | P2 | W3 | Open |
| PC-DEBT-A06 | A Type model | Digital asset / delivery channel | P2 | W3 | Open |
| PC-DEBT-A07 | A Type model | Named fulfillment profile catalog | P1 | W0 | Open |
| PC-DEBT-A08 | A Type model | UOM master + conversion | P1 | W1 | Open |
| PC-DEBT-A09 | A Type model | Multi-UOM (sales/purchase/stock) | P1 | W1 | Open |
| PC-DEBT-A10 | A Type model | Brand / manufacturer / MPN | P2 | W5 | Open |
| PC-DEBT-A11 | A Type model | Product revision / engineering change | P3 | W5 | Open |
| PC-DEBT-B01 | B Attributes | Non-variant (informational) attributes | P2 | W1 | Open |
| PC-DEBT-B02 | B Attributes | Template-level specs vs axes separation | P2 | W1 | Open |
| PC-DEBT-B03 | B Attributes | Matrix generation beyond hard 500 / partial generate | P2 | W1 | Open |
| PC-DEBT-B04 | B Attributes | Combination exclusion / inclusion rules | P1 | W1 | Open |
| PC-DEBT-B05 | B Attributes | Defaults from matrix (weight, barcode pattern, price hint) | P2 | W1 | Open |
| PC-DEBT-B06 | B Attributes | Combo uniqueness on attribute set (not only SKU) | P0 | W0 | Open |
| PC-DEBT-B07 | B Attributes | Configure-to-Order (CTO) at order time | P3 | later | Open |
| PC-DEBT-B08 | B Attributes | Rich variant inheritance / controlled overrides | P2 | W1 | Open |
| PC-DEBT-C01 | C Inventory flags | Lot/serial enforcement contract with Inventory | P1 | W1 | Open |
| PC-DEBT-C02 | C Inventory flags | Valuation method enum + ownership with Inventory/Finance | P1 | W1 | Open |
| PC-DEBT-C03 | C Inventory flags | Shelf-life / expiry / quality master fields | P2 | W1 | Open |
| PC-DEBT-C04 | C Inventory flags | Packing hierarchy (inner/outer/pallet) | P2 | W1 | Open |
| PC-DEBT-C05 | C Inventory flags | Global stockability policy by type | P1 | W0 | Open |
| PC-DEBT-D01 | D Manufacturing | Product UX integration with BOM versions | P2 | W2 | Open |
| PC-DEBT-D02 | D Manufacturing | Routing/operations link from product master | P2 | W2 | Open |
| PC-DEBT-D03 | D Manufacturing | Phantom / by-product / co-product support | P3 | later | Open |
| PC-DEBT-D04 | D Manufacturing | EBOM vs MBOM separation | P3 | later | Open |
| PC-DEBT-D05 | D Manufacturing | Gate: manufacturable requires active BOM | P1 | W0 | Open |
| PC-DEBT-D06 | D Manufacturing | Planning parameters surface (lead time, safety) | P2 | W2 | Open |
| PC-DEBT-D07 | D Manufacturing | Explicit MTS/MTO planning strategy | P2 | W2 | Open |
| PC-DEBT-E01 | E Pricing/tax | Unified product+price UX (still SoR Pricing) | P2 | W1 | Open |
| PC-DEBT-E02 | E Pricing/tax | Optional list-price hint on template (non-SoR) | P3 | W5 | Deferred |
| PC-DEBT-E03 | E Pricing/tax | Quantity-break tiers UX completeness | P1 | Pricing | Open |
| PC-DEBT-E04 | E Pricing/tax | Tax category master (not free string) | P1 | W1 | Open |
| PC-DEBT-E05 | E Pricing/tax | Catalog company visibility vs price company scope | P2 | W4 | Open |
| PC-DEBT-F01 | F Org/holding | Company-scoped catalog visibility / extension | P1 | W4 | Open |
| PC-DEBT-F02 | F Org/holding | Company-local SKU/barcode overlay | P2 | W4 | Open |
| PC-DEBT-F03 | F Org/holding | Shared catalog + local extension pattern | P2 | W4 | Open |
| PC-DEBT-G01 | G Content | Media gallery / CDN policy completion | P2 | W5 | Open |
| PC-DEBT-G02 | G Content | Multi-language / rich description | P2 | W5 | Open |
| PC-DEBT-G03 | G Content | Many-to-many categories + primary | P1 | W1 | Open |
| PC-DEBT-G04 | G Content | Tags / collections / merchandising | P3 | W5 | Open |
| PC-DEBT-H01 | H Governance | Cross-module delete impact analysis | P1 | W0 | Open |
| PC-DEBT-H02 | H Governance | Domain change history / product audit log | P2 | W5 | Open |
| PC-DEBT-H03 | H Governance | Product approval workflow | P2 | W5 | Open |
| PC-DEBT-H04 | H Governance | Master data import/export | P1 | W1 | Open |
| PC-DEBT-H05 | H Governance | External system reference keys | P2 | W5 | Open |
| PC-DEBT-H06 | H Governance | Server-side list pagination/filter/sort hardening | P0 | W0 | Open |
| PC-DEBT-I01 | I Demo/test | Official demo/test catalog seeder | P0 | W0 | Open |
| PC-DEBT-I02 | I Demo/test | Feature tests for flag policy matrix | P1 | W0 | Open |
| PC-DEBT-I03 | I Demo/test | Domain events publish completeness | P1 | W0 | Open |

---

## 4. Section A — Product type model & capabilities

### Context

Templates store independent booleans: `is_stockable`, `is_sellable`, `is_purchasable`, `is_manufacturable`, `is_service`, `is_digital`, `is_license`, `is_subscription`, `is_bundle`, plus `default_fulfillment_profile` (1–5). Advanced systems treat **type + policy** as behavior, not only storage.

---

### PC-DEBT-A01 — Behavioral product type / policy engine

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A01` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Multiple independent flags; no central policy object. |
| **Target** | Explicit Product Policy (or typed Kind profile) that drives allowed flags, required fields, and default fulfillment. |
| **Acceptance** | Creating/updating a template applies policy defaults; UI shows policy-driven required fields; API rejects illegal combinations per policy table. |
| **Depends on** | ADR amendment if table shape changes beyond flags. |
| **Settled in** | — |

---

### PC-DEBT-A02 — Cross-flag validation rules

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A02` |
| **Priority** | P0 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Service can still be stockable; bundle has no structural requirement. |
| **Target** | Rule set examples: service ⇒ default not stockable; digital ⇒ not batch/serial; manufacturable may require stockable; document exceptions. |
| **Acceptance** | Unit/Feature tests for illegal matrices; API 422 with Persian message; optional admin override only if ADR allows. |
| **Depends on** | PC-DEBT-A01 (or interim hard-coded rules). |
| **Settled in** | — |

---

### PC-DEBT-A03 — Bundle composition model

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A03` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W2 |
| **Status** | Open |
| **As-is** | `is_bundle` flag only; no `product_bundle_components`. |
| **Target** | Per Capability Catalog PC-E / W2: components with qty, component variant, fulfillment profile per line; cycle detection; expansion contract for OrderManagement. |
| **Acceptance** | Bundle template expands to component lines; event or service contract documented; Feature tests for cycle/self-ref. |
| **Depends on** | Table Definitions amendment if not already fully specified; OrderManagement consumer later. |
| **Settled in** | — |

---

### PC-DEBT-A04 — Subscription period model (catalog side)

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A04` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W3 |
| **Status** | Open |
| **As-is** | `is_subscription` boolean only. |
| **Target** | Catalog metadata only: interval unit/count, trial days, seat model hint — **billing remains Contracts module**. |
| **Acceptance** | Flags + metadata validated; non-goals of full billing engine documented and respected. |
| **Depends on** | Future Contracts module boundary. |
| **Settled in** | — |

---

### PC-DEBT-A05 — License entitlement model (catalog side)

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A05` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W3 |
| **Status** | Open |
| **As-is** | `is_license` boolean only. |
| **Target** | Catalog-side license class (perpetual/term/seat); key issuance out of scope unless separate ADR. |
| **Acceptance** | Classification usable by fulfillment routers; no key vault inside ProductCatalog. |
| **Depends on** | PC-DEBT-A06 optional. |
| **Settled in** | — |

---

### PC-DEBT-A06 — Digital asset / delivery channel

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A06` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W3 |
| **Status** | Open |
| **As-is** | `is_digital` flag; media is image-oriented. |
| **Target** | Delivery channel enum + optional asset reference pattern (not full DAM). |
| **Acceptance** | Digital products resolve a delivery profile without pretending to be stock moves. |
| **Depends on** | ADR-PC-002 media policy. |
| **Settled in** | — |

---

### PC-DEBT-A07 — Named fulfillment profile catalog

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A07` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Integer 1–5 without shared meaning in master data. |
| **Target** | Named profiles (e.g. Ship, Pickup, Digital, Service, DropShip) as code table or documented enum SSOT. |
| **Acceptance** | API returns code+label; UI shows names; invalid ids rejected. |
| **Depends on** | Docs enum lock (can start as const without new table). |
| **Settled in** | — |

---

### PC-DEBT-A08 — UOM master + conversion

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A08` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Free-string `base_uom_code` (default EA). |
| **Target** | UOM master (tenant or platform) + conversion factors; packaging uses same codes (Capability PC-D). |
| **Acceptance** | Invalid UOM codes rejected; conversion query available to Inventory/Sales. |
| **Depends on** | MasterData vs ProductCatalog ownership decision for UOM table. |
| **Settled in** | — |

---

### PC-DEBT-A09 — Multi-UOM (sales / purchase / stock)

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A09` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Single base UOM on template. |
| **Target** | Distinct sales/purchase/stock UOMs with conversion to base. |
| **Acceptance** | Documents can order in sales UOM while stock posts in stock UOM. |
| **Depends on** | PC-DEBT-A08. |
| **Settled in** | — |

---

### PC-DEBT-A10 — Brand / manufacturer / MPN

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A10` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | Not modeled. |
| **Target** | Optional brand, manufacturer partner ref, manufacturer part number. |
| **Acceptance** | Search/filter by MPN; no mandatory for all tenants. |
| **Depends on** | Partner/MasterData references. |
| **Settled in** | — |

---

### PC-DEBT-A11 — Product revision / engineering change

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-A11` |
| **Priority** | P3 |
| **Wave** | later |
| **Status** | Open |
| **As-is** | Lifecycle only (draft/active/phase-out/obsolete). |
| **Target** | Revision identity + ECO workflow (PLM-light); may remain Won't Do until manufacturing industry pack. |
| **Acceptance** | ADR decision: implement or Won't Do. |
| **Depends on** | Manufacturing industry requirements. |
| **Settled in** | — |

---

## 5. Section B — Attributes & variant matrix

### Context

W1 implements dynamic attributes (`select|color|radio`), template matrix, and cartesian `generateVariants` with `MAX_GENERATED_COMBOS = 500`.

---

### PC-DEBT-B01 — Non-variant (informational) attributes

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B01` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Attributes are matrix-oriented. |
| **Target** | Attribute usage: `axis` vs `spec` (filterable/searchable without creating SKUs). |
| **Acceptance** | Spec attributes do not multiply variants. |
| **Depends on** | Schema flag on attribute or template link. |
| **Settled in** | — |

---

### PC-DEBT-B02 — Template-level specs vs axes separation

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B02` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Matrix assignment is the main path. |
| **Target** | Clear UX/API: axes drive variants; specs attach to template. |
| **Acceptance** | Documented API; FE separates tabs. |
| **Depends on** | PC-DEBT-B01. |
| **Settled in** | — |

---

### PC-DEBT-B03 — Matrix generation beyond hard 500 / partial generate

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B03` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Hard ceiling 500 combinations. |
| **Target** | Partial generation, async job, or progressive create; keep DoS guard. |
| **Acceptance** | Large matrices supported without request timeout; ceiling documented. |
| **Depends on** | Queue infrastructure if async. |
| **Settled in** | — |

---

### PC-DEBT-B04 — Combination exclusion / inclusion rules

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B04` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Full cartesian product of selected values. |
| **Target** | Rules to forbid or allow specific combinations (e.g. Red+XL). |
| **Acceptance** | Generator and manual create respect rules; tests cover exclude. |
| **Depends on** | New rule table or structured JSON with ADR. |
| **Settled in** | — |

---

### PC-DEBT-B05 — Defaults from matrix generation

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B05` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Generator sets sku, name_override, is_stockable from template; batch/serial false. |
| **Target** | Optional patterns for barcode, weight, min qty from template defaults. |
| **Acceptance** | Generated variants inherit configured defaults. |
| **Depends on** | — |
| **Settled in** | — |

---

### PC-DEBT-B06 — Combo uniqueness on attribute set

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B06` |
| **Priority** | P0 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Duplicate prevention leans on generated SKU string; true attribute-set uniqueness not guaranteed. |
| **Target** | Uniqueness of (template + ordered attribute value set) among active variants. |
| **Acceptance** | Cannot create two active variants with same combination; clear Persian error. |
| **Depends on** | — |
| **Settled in** | — |

---

### PC-DEBT-B07 — Configure-to-Order (CTO)

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B07` |
| **Priority** | P3 |
| **Wave** | later |
| **Status** | Open |
| **As-is** | Pre-generated variants only. |
| **Target** | Order-time configuration without pre-creating all SKUs (CPQ-light). |
| **Acceptance** | Explicit non-goal until ADR; or pilot for one industry. |
| **Depends on** | Sales/CPQ boundary. |
| **Settled in** | — |

---

### PC-DEBT-B08 — Rich variant inheritance

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-B08` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Partial overrides (stockable, logistics, etc.). |
| **Target** | Clear inherit vs override map for all commercial/logistics fields. |
| **Acceptance** | Documented resolution function used by API consumers. |
| **Depends on** | — |
| **Settled in** | — |

---

## 6. Section C — Inventory-related master flags

### PC-DEBT-C01 — Lot/serial enforcement contract with Inventory

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-C01` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | `requires_batch` / `requires_serial` stored on variant. |
| **Target** | Inventory movements enforce flags; Catalog remains SoR of the requirement. |
| **Acceptance** | Stock post without lot/serial fails when required; contract test cross-module. |
| **Depends on** | Inventory module. |
| **Settled in** | — |

---

### PC-DEBT-C02 — Valuation method enum ownership

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-C02` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Nullable integer on variant; meaning not enforced in Catalog. |
| **Target** | Documented enum (FIFO/AVCO/Standard/…) and owner module (Inventory/Finance) per ADR. |
| **Acceptance** | Invalid values rejected; Inventory valuation uses same enum. |
| **Depends on** | Finance/Inventory ADR alignment. |
| **Settled in** | — |

---

### PC-DEBT-C03 — Shelf-life / expiry / quality master fields

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-C03` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Not on product master. |
| **Target** | Optional shelf-life days, FEFO hint, inspection required flag. |
| **Acceptance** | Inventory can read requirements; no quality subsystem inside Catalog. |
| **Depends on** | Table Definitions amendment. |
| **Settled in** | — |

---

### PC-DEBT-C04 — Packing hierarchy

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-C04` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Weight/dimensions on variant; no inner/outer/pallet. |
| **Target** | `product_packaging` per Capability Catalog. |
| **Acceptance** | Pack levels with qty-to-base; used by logistics docs. |
| **Depends on** | PC-DEBT-A08. |
| **Settled in** | — |

---

### PC-DEBT-C05 — Global stockability policy by type

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-C05` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Template + variant override; no type policy. |
| **Target** | Policy: services/digital default non-stockable; physical default stockable. |
| **Acceptance** | Tied to PC-DEBT-A02 tests. |
| **Depends on** | PC-DEBT-A02. |
| **Settled in** | — |

---

## 7. Section D — Manufacturing alignment

### PC-DEBT-D01 — Product UX integration with BOM versions

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D01` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W2 |
| **Status** | Open |
| **As-is** | MFG tables reference `finished_variant_id` / `component_variant_id`; Catalog UI does not own BOM. |
| **Target** | Read-only BOM summary on product detail via service contract (no physical FK). |
| **Acceptance** | User sees linked BOM versions from product screen when permitted. |
| **Depends on** | Manufacturing APIs. |
| **Settled in** | — |

---

### PC-DEBT-D02 — Routing / operations link

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D02` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W2 |
| **Status** | Open |
| **As-is** | Work centers in MFG; not linked from Catalog. |
| **Target** | Optional routing reference per manufacturable variant. |
| **Acceptance** | Logical reference only; MFG remains SoR of routing. |
| **Depends on** | Manufacturing. |
| **Settled in** | — |

---

### PC-DEBT-D03 — Phantom / by-product / co-product

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D03` |
| **Priority** | P3 |
| **Wave** | later |
| **Status** | Open |
| **As-is** | Not modeled in Catalog. |
| **Target** | Industry manufacturing extension. |
| **Acceptance** | ADR or Won't Do. |
| **Depends on** | Manufacturing depth. |
| **Settled in** | — |

---

### PC-DEBT-D04 — EBOM vs MBOM

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D04` |
| **Priority** | P3 |
| **Wave** | later |
| **Status** | Open |
| **As-is** | Single BOM path in MFG. |
| **Target** | Engineering vs manufacturing BOM if industry requires. |
| **Acceptance** | ADR. |
| **Depends on** | PLM decision. |
| **Settled in** | — |

---

### PC-DEBT-D05 — Gate: manufacturable requires active BOM

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D05` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | `is_manufacturable` can be true with zero BOM. |
| **Target** | Warning or hard gate (product decision) when activating manufacturable without BOM. |
| **Acceptance** | Documented soft vs hard gate; FE/API consistent. |
| **Depends on** | Manufacturing query contract. |
| **Settled in** | — |

---

### PC-DEBT-D06 — Planning parameters surface

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D06` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W2 |
| **Status** | Open |
| **As-is** | Not on Catalog. |
| **Target** | Lead time, safety stock hints — likely Inventory-owned with Catalog display. |
| **Acceptance** | Ownership documented; no duplicate SoR. |
| **Depends on** | Inventory planning. |
| **Settled in** | — |

---

### PC-DEBT-D07 — Explicit MTS / MTO strategy

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-D07` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W2 |
| **Status** | Open |
| **As-is** | Numeric fulfillment profile only. |
| **Target** | Planning strategy field or profile mapping (make-to-stock / make-to-order). |
| **Acceptance** | MFG/Inventory can branch planning logic. |
| **Depends on** | PC-DEBT-A07. |
| **Settled in** | — |

---

## 8. Section E — Pricing & tax

### PC-DEBT-E01 — Unified product + price UX

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-E01` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Pricing is separate SoR (correct); product screen price tab consumes Pricing. |
| **Target** | Seamless UX without Catalog storing authoritative prices. |
| **Acceptance** | No regression of SoR; price tab complete for list+items. |
| **Depends on** | Pricing module FE/BE. |
| **Settled in** | — |

---

### PC-DEBT-E02 — Optional list-price hint on template

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-E02` |
| **Priority** | P3 |
| **Wave** | PC-Debt-W5 |
| **Status** | Deferred |
| **As-is** | No price on template. |
| **Target** | Optional non-authoritative display hint — **only if product explicitly wants it**; default remain Pricing-only. |
| **Acceptance** | ADR decision before any column. |
| **Depends on** | Product decision. |
| **Settled in** | — |

---

### PC-DEBT-E03 — Quantity-break tiers UX completeness

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-E03` |
| **Priority** | P1 |
| **Wave** | Pricing (tracked here for catalog UX dependency) |
| **Status** | Open |
| **As-is** | `price_list_items.min_qty` exists; tier UI was listed as next work in checkpoints. |
| **Target** | Full quantity-break editing in product pricing UX (Dynamics/Odoo pattern). |
| **Acceptance** | Multiple min_qty rows per variant; validation non-overlap. |
| **Depends on** | Pricing FE. |
| **Settled in** | — |

---

### PC-DEBT-E04 — Tax category master

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-E04` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Free string `tax_category_code`. |
| **Target** | Master list (Finance or MasterData owned) referenced by code. |
| **Acceptance** | Invalid codes rejected; rates not stored in Catalog. |
| **Depends on** | Finance tax master. |
| **Settled in** | — |

---

### PC-DEBT-E05 — Catalog visibility vs price company scope

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-E05` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W4 |
| **Status** | Open |
| **As-is** | Catalog is tenant-level; price lists are company-scoped. |
| **Target** | Documented model: shared products + company prices (current) vs company catalog extensions. |
| **Acceptance** | Holding scenarios tested without data bleed. |
| **Depends on** | PC-DEBT-F01. |
| **Settled in** | — |

---

## 9. Section F — Organization / holding

### PC-DEBT-F01 — Company-scoped catalog visibility / extension

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-F01` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W4 |
| **Status** | Open |
| **As-is** | All templates/variants are tenant-wide. |
| **Target** | Policy for multi-company: shared catalog and/or per-company visibility flags. |
| **Acceptance** | Child company sees allowed products only; aligns with ADR-ID-ORG holding model. |
| **Depends on** | Identity/Org scope patterns. |
| **Settled in** | — |

---

### PC-DEBT-F02 — Company-local SKU/barcode overlay

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-F02` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W4 |
| **Status** | Open |
| **As-is** | SKU unique per tenant. |
| **Target** | Optional company overlay codes without breaking tenant uniqueness of core SKU. |
| **Acceptance** | ADR required before schema. |
| **Depends on** | PC-DEBT-F01. |
| **Settled in** | — |

---

### PC-DEBT-F03 — Shared catalog + local extension pattern

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-F03` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W4 |
| **Status** | Open |
| **As-is** | Single catalog. |
| **Target** | Group defines core; company extends attributes/prices/visibility. |
| **Acceptance** | Architecture note + pilot. |
| **Depends on** | PC-DEBT-F01. |
| **Settled in** | — |

---

## 10. Section G — Content & commerce

### PC-DEBT-G01 — Media gallery / CDN policy completion

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-G01` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | `image_url` + `product_variant_images`; ADR-PC-002 local-to-bucket path. |
| **Target** | Complete upload pipeline, ordering, primary image rules. |
| **Acceptance** | Matches ADR-PC-002; no secrets in client. |
| **Depends on** | Storage infra. |
| **Settled in** | — |

---

### PC-DEBT-G02 — Multi-language / rich description

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-G02` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | Single description field. |
| **Target** | i18n rows or JSON locales; optional rich text policy. |
| **Acceptance** | UI language can resolve localized name/description. |
| **Depends on** | Platform i18n standards. |
| **Settled in** | — |

---

### PC-DEBT-G03 — Many-to-many categories + primary

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-G03` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | Single `product_category_id` on template. |
| **Target** | M2M categories with one primary. |
| **Acceptance** | Template appears under multiple categories; primary used for default navigation. |
| **Depends on** | Table Definitions amendment. |
| **Settled in** | — |

---

### PC-DEBT-G04 — Tags / collections / merchandising

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-G04` |
| **Priority** | P3 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | Not modeled. |
| **Target** | Optional tags for marketing/commerce. |
| **Acceptance** | Soft dependency on Marketing; Catalog stores only structural tags if approved. |
| **Depends on** | Marketing boundary. |
| **Settled in** | — |

---

## 11. Section H — Governance, integration, scale

### PC-DEBT-H01 — Cross-module delete impact analysis

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-H01` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Soft-delete blocks some open sales docs; not full PO/WO/stock matrix. |
| **Target** | Central impact check: Sales, Purchase, Inventory balances, MFG orders, price items. |
| **Acceptance** | Delete/disable returns structured blockers; tests per consumer. |
| **Depends on** | Service contracts with consumers. |
| **Settled in** | — |

---

### PC-DEBT-H02 — Domain change history / product audit log

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-H02` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | created/updated/deleted_by + row_version. |
| **Target** | Field-level or event-sourced product history for regulated tenants. |
| **Acceptance** | Queryable history for template/variant critical fields. |
| **Depends on** | Platform audit strategy. |
| **Settled in** | — |

---

### PC-DEBT-H03 — Product approval workflow

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-H03` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | Manual lifecycle_status. |
| **Target** | Optional Workflow Engine integration for draft→active. |
| **Acceptance** | Feature-pack gated; without pack, manual lifecycle remains. |
| **Depends on** | Workflow module. |
| **Settled in** | — |

---

### PC-DEBT-H04 — Master data import/export

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-H04` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W1 |
| **Status** | Open |
| **As-is** | API CRUD only. |
| **Target** | CSV/Excel import for categories, templates, variants, attributes with validation report. |
| **Acceptance** | Dry-run + commit; error rows reported in Persian. |
| **Depends on** | — |
| **Settled in** | — |

---

### PC-DEBT-H05 — External system reference keys

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-H05` |
| **Priority** | P2 |
| **Wave** | PC-Debt-W5 |
| **Status** | Open |
| **As-is** | Not modeled (`product_external_codes` in capability W2). |
| **Target** | External system + external id unique map. |
| **Acceptance** | Idempotent upsert by external key. |
| **Depends on** | Capability PC-F. |
| **Settled in** | — |

---

### PC-DEBT-H06 — Server-side list pagination / filter / sort hardening

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-H06` |
| **Priority** | P0 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Service list methods largely return full collections. |
| **Target** | Cursor/page + filter (lifecycle, flags, category, q) + explicit default sort. |
| **Acceptance** | Large catalogs remain responsive; FE uses server paging. |
| **Depends on** | FE list upgrade coordination. |
| **Settled in** | — |

---

## 12. Section I — Demo, tests, events

### PC-DEBT-I01 — Official demo/test catalog seeder

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-I01` |
| **Priority** | P0 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Permission seeder exists; rich product demo seeder not standardized. |
| **Target** | Seeder covering types A–L matrix (physical, matrix apparel, service, digital, license, subscription, manufacturable, batch/serial samples) for demo tenant. |
| **Acceptance** | `docker compose exec app php artisan db:seed --class=…` produces visible catalog data; idempotent or documented reset. |
| **Depends on** | Demo tenant ids from existing org seeders. |
| **Settled in** | — |

---

### PC-DEBT-I02 — Feature tests for flag policy matrix

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-I02` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | CRUD/feature tests exist for W0 paths; policy matrix incomplete. |
| **Target** | PHPUnit `#[Test]` coverage for PC-DEBT-A02 rules and B06 uniqueness. |
| **Acceptance** | Tests green under `docker compose exec app …`. |
| **Depends on** | PC-DEBT-A02, PC-DEBT-B06. |
| **Settled in** | — |

---

### PC-DEBT-I03 — Domain events publish completeness

| Field | Value |
|-------|--------|
| **Code** | `PC-DEBT-I03` |
| **Priority** | P1 |
| **Wave** | PC-Debt-W0 |
| **Status** | Open |
| **As-is** | Events named in Capability Catalog; implementation completeness must be verified vs outbox. |
| **Target** | Emit listed v1 events with tenant_id and entity ids. |
| **Acceptance** | Outbox or test spy confirms events on create/update/lifecycle. |
| **Depends on** | Event infrastructure. |
| **Settled in** | — |

---

## 13. Recommended settlement order (development)

```text
1) PC-DEBT-I01          Demo/test seeder (unblock real UI testing)
2) PC-DEBT-H06          List pagination/filter/sort
3) PC-DEBT-A02 + C05    Flag validation + stockability policy
4) PC-DEBT-B06          Attribute combination uniqueness
5) PC-DEBT-A07          Named fulfillment profiles
6) PC-DEBT-H01          Cross-module delete blockers
7) PC-DEBT-A08/A09/C04  UOM + packaging wave
8) PC-DEBT-B04/B01      Matrix rules + informational attributes
9) PC-DEBT-A03          Bundle composition (W2)
10) PC-DEBT-F01…        Holding catalog visibility
```

---

## 14. Settlement log

| Date | Code | Change | Evidence |
|------|------|--------|----------|
| 2026-12-06 | — | Register v1.0 created from implementation review vs advanced product masters | this document |

When settling an item: set Status=`Settled`, add row here with commit SHA(s) on `hamarehSaasErp` / Front / docs as applicable.

---

## 15. Document control

| Version | Date | Notes |
|---------|------|-------|
| 1.0 | 2026-12-06 | Initial debt register with unique PC-DEBT codes; baseline after W0/W1 code review |

**Normative note:** Capability Catalog wave checkboxes that still show `[ ]` for already-shipped W0/W1 schema work should be reconciled in a separate docs hygiene pass; **this register tracks remaining functional debt**, not outdated checklist formatting.
