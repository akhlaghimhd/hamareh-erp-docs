# ProductCatalog Capability Catalog & Wave Plan v1.0

- **Status:** Accepted (product foundation lock 2026-12-03)
- **Parent ADR:** ADR-MD-001
- **Companion docs:** Domain Architecture & Shared Boundaries v1.0, Table Definitions v1.0, Boundary v2.3, Ownership Matrix v1.2
- **Purpose:** Single checklist for product, backend, frontend, seeders, and integration progress — no guessing during implementation

---

## Capability index

| ID | Name | Wave |
|----|------|------|
| PC-A | Product Template + Variant core | W0 |
| PC-B | Categories & lifecycle | W0 |
| PC-C | Typed attributes & variant axes | W1 |
| PC-D | Packaging & UOM conversion | W1 |
| PC-E | Bundle / multi-nature offering | W2 |
| PC-F | External codes & relations | W2 |
| PC-G | Digital / license / subscription flags | W3 |
| PC-H | API contracts + domain events | W0–W2 |
| PC-I | Feature Pack gating | W0+ |
| PC-J | Consumer integration (Sales / Inventory / MFG / Pricing) | W1–W3 |

---

## PC-W0 — Foundation (MUST start here)

### Docs (already done)
- [x] ADR-MD-001 Accepted
- [x] Domain Architecture & Shared Boundaries v1.0
- [x] Table Definitions v1.0
- [x] Ownership Matrix v1.2 + Boundary v2.3
- [x] Inventory ADD-05 + Sales ADD-06 aligned

### Database
- [ ] Schema `product_catalog`
- [ ] `product_categories`
- [ ] `product_templates` (with capability flags + lifecycle + default_fulfillment_profile)
- [ ] `product_variants` (sku, barcode, overrides)
- [ ] RLS (ENABLE + FORCE) on all tables; tenant_id isolation
- [ ] Soft delete + row_version + audit columns
- [ ] Unique indexes: (tenant_id, code/sku) WHERE deleted_at IS NULL

### Backend
- [ ] Module skeleton `ProductCatalog` (Domain / Application / Infrastructure / API)
- [ ] ProductTemplateService CRUD + soft-delete
- [ ] ProductVariantService CRUD (at least one variant per template in simple mode)
- [ ] ProductCategoryService tree CRUD
- [ ] Permission codes: `product.template.*`, `product.variant.*`, `product.category.*`
- [ ] Scope/company awareness where tenant rules require (follow Identity/Org patterns)
- [ ] Feature tests with PHPUnit `#[Test]` only

### Seeders
- [ ] Demo categories + sample templates/variants for demo tenant
- [ ] Product permissions for tenant-admin / product-manager roles

### Frontend (minimal)
- [ ] Product hub entry (feature-gated if packs used)
- [ ] Category list/tree
- [ ] Template list + create/edit (flags visible but progressive)
- [ ] Variant list under template + create/edit

### Events (W0 minimum)
- [ ] `ProductTemplateCreated.v1` / `Updated.v1` / `LifecycleChanged.v1`
- [ ] `ProductVariantCreated.v1` / `Updated.v1`

### Exit criteria W0
Tenant can create category → template → variant; list/search by sku; soft-delete; tests green; no dependency on Inventory or Sales code yet.

---

## PC-W1 — Attributes + Packaging + consumer readiness

### Database
- [ ] `attribute_definitions` + `attribute_enum_options`
- [ ] `product_attribute_values` (template or variant owner)
- [ ] `product_packaging`
- [ ] GIN index on searchable attribute JSON if used

### Backend
- [ ] AttributeDefinitionService + EnumOptionService
- [ ] Assign values to template/variant with type validation
- [ ] Variant generation helper from variant-axis attributes (optional in W1, required before complex catalogs)
- [ ] PackagingService
- [ ] Read API for consumers: getVariant, listVariantsByTemplate, resolveStockableFlag

### Integration contracts (publish)
- [ ] Document logical reference: consumers store `product_variant_id` only
- [ ] Inventory may start projecting stock rows against variant_id
- [ ] Sales order lines may reference variant_id (even if Inventory not installed for pure service tenants)

### Frontend
- [ ] Attribute definition admin
- [ ] Value editor on template/variant
- [ ] Packaging editor

### Exit criteria W1
Typed attributes and packaging work; external modules can resolve a variant by id without joining ProductCatalog tables directly (via API/service contract).

---

## PC-W2 — Bundles + external codes + relations

### Database
- [ ] `product_bundle_components`
- [ ] `product_external_codes`
- [ ] `product_relations`

### Backend
- [ ] BundleService (validate no cycles, no self-ref)
- [ ] Expansion service: given parent_variant_id → list of component lines with qty + fulfillment_profile
- [ ] ExternalCodeService + RelationService
- [ ] Event: `ProductBundleExpanded.v1` (payload for OrderManagement)

### OrderManagement dependency
- [ ] Sales/Order module consumes expansion contract when line is_bundle

### Exit criteria W2
Hybrid offering (physical + service component) expands into distinct fulfillment lines with correct profiles.

---

## PC-W3 — Digital / subscription readiness

### Backend / flags
- [ ] Enforce is_digital / is_license / is_subscription behavior flags on template
- [ ] Default fulfillment profiles for digital & subscription
- [ ] Contract with future Contracts & Subscriptions module (logical only)

### Non-goals in W3
- Full license key engine
- Full recurring billing engine (belongs to Contracts module)

### Exit criteria W3
Catalog correctly classifies digital/subscription products; downstream modules can route fulfillment without ProductCatalog owning billing.

---

## Permission codes (canonical list for seeder)

```
product.category.view
product.category.create
product.category.update
product.category.delete
product.template.view
product.template.create
product.template.update
product.template.delete
product.variant.view
product.variant.create
product.variant.update
product.variant.delete
product.attribute.manage
product.packaging.manage
product.bundle.manage
```

---

## Domain events (contract names)

| Event | When | Consumers (examples) |
|-------|------|----------------------|
| ProductTemplateCreated.v1 | template insert | Audit, search index |
| ProductTemplateUpdated.v1 | template change | |
| ProductTemplateLifecycleChanged.v1 | lifecycle_status change | Sales visibility |
| ProductVariantCreated.v1 | variant insert | Inventory (optional stock row), Pricing |
| ProductVariantUpdated.v1 | variant change | |
| ProductStockabilityChanged.v1 | is_stockable flag change | Inventory |
| ProductBundleExpanded.v1 | expansion request / result | OrderManagement |

All events carry: tenant_id, entity ids, occurred_at, version.

---

## Module dependency matrix (implementation)

| Module | Depends on ProductCatalog | Type | Notes |
|--------|---------------------------|------|-------|
| Inventory | Yes | Hard | stock keyed by product_variant_id |
| Sales / OrderManagement | Yes for sellable goods | Hard/Soft | Soft if only pure services |
| Manufacturing | Yes for manufacturable | Hard | BOM component = product_variant_id |
| Pricing | Yes | Hard | price list items keyed by variant |
| ChannelPartner | Soft | Soft | agreement product scope |
| Marketing | Soft | Soft | targeting |
| Finance | Soft | Soft | tax category / valuation hints only |
| Contracts & Subscriptions | Yes for digital/sub | Hard when pack on | |

---

## Explicit non-goals (until later ADR)

- Full CPQ / interactive configurator engine
- Full PLM / Engineering Change Order workflow
- Process manufacturing formula engine as core (support via extension later)
- PIM marketing content CMS
- Physical FK to Inventory/Sales/MFG tables

---

## Implementation readiness checklist (before first code PR)

- [x] Ownership locked (ProductCatalog)
- [x] Tables defined
- [x] Boundaries with Inventory / Sales / MFG / Channel / Marketing written
- [x] Events named
- [x] Permissions listed
- [x] Wave order defined
- [ ] Backend module path agreed: `App\Modules\ProductCatalog` (or project convention)
- [ ] First migration only W0 tables
- [ ] No inventing columns not in Table Definitions without ADR amendment

**Rule for implementer:** If a field or behavior is not in Table Definitions v1.0 or this Capability Catalog, do not add it in code — raise ADR amendment first.
