# ADR-MD-001 ProductCatalog Ownership and Multidimensional Product Model

- **Version:** 1.0
- **Status:** Proposed (to be Accepted after review)
- **Date:** 2026-12-03
- **Category:** Master Data / ERP Foundation (Layer 5)
- **Related:** Law 5.1 / 5.2 (Single Source of Truth), Boundary v2.x, Inventory ADD-05, Ownership Matrix v1.0, DEBT-HOLD-W7
- **Author context:** Product + Architecture review for comprehensive modular ERP goal

---

## 1. Context and Problem Statement

Current state (as of 2026-12):

- Ownership Matrix v1.0 assigns `items` to **Inventory** module.
- Inventory tables (`inv_items`) hold a simple `item_type` enum + unstructured `extra_attributes` JSONB.
- Master Data Layer 5 also references items/products/categories in older drafts.
- Sales / Procurement / Manufacturing documents reference `item_id` from Inventory.
- No formal Variant/SKU, typed Attribute system, Packaging hierarchy, Bundle of mixed natures (physical + license + service + subscription), or Fulfillment Profile exists.
- Module modularity is incomplete: a customer cannot cleanly buy Sales without Inventory because of direct item coupling.

This conflicts with:

- Law 5.1 / 5.2 (one Owner, no parallel copies).
- The product vision of a comprehensive modular ERP where customers order modules independently and the system supports real-world multi-faceted products (physical goods, software/licenses, services, subscriptions, and combinations).

**Goal of this ADR:** Establish a single, future-proof ProductCatalog as the sole owner of product definition, enabling Variant, dynamic Attributes, multi-nature Bundles, and clean module boundaries, while keeping Inventory focused on stock and logistics.

## 2. Decision Drivers

- Product model is the hardest to change later (touches Sales, Inventory, Pricing, Manufacturing, Accounting, Channel).
- Support both:
  - Variant dimension (color × size, purity grades, packaging variants).
  - Multi-nature Offering (device + license + installation service + support contract).
- Preserve modularity: Sales / OrderManagement can exist without full Inventory (soft dependency).
- Align with existing Feature Pack / gating pattern already used in Organization.
- Keep core small; complexity progressive via Feature Packs and Industry Presets.
- No physical FK across Bounded Contexts (Law 2.2).

## 3. Decision

### 3.1 Ownership

**ProductCatalog** (new Bounded Context under Layer 5 – ERP Foundation, code module name TBD: `ProductCatalog` or evolve existing MasterData) is the **sole owner** of:

- Product Template
- Variant / SKU
- Attribute Definition + Attribute Values
- Category / Classification
- Packaging & UOM conversion per product
- Bundle / Offering composition
- Product Kind / Capability flags
- Lifecycle status, supplier/customer codes, substitutes

**Inventory** owns only:

- StockItem projection / reference to Product Variant
- Warehouses, Locations
- Stock balances, reservations, movements, batches/serials, valuation (FIFO/MA)
- Logistics documents

**Sales / OrderManagement** owns commercial documents and fulfillment orchestration.
**Pricing** (new or sub of Sales) owns price lists, promotions, customer/channel pricing.
**Manufacturing** owns BOM (referencing Product Variants), Routing, Production Orders.

No other module may create parallel product/item tables.

### 3.2 High-level Model (logical)

```
ProductTemplate
  ├─ variants[] → ProductVariant (SKU, sellable unit)
  ├─ attributes[] (typed, scoped to template or variant)
  ├─ packaging[] (conversion factors, e.g. carton-of-12)
  ├─ kind_flags (stockable | sellable | purchasable | manufacturable | service | digital | subscription | bundle)
  ├─ fulfillment_profile (physical_ship | digital_delivery | service_execution | license_issue | subscription_billing)
  └─ components[] (for Bundle) → other ProductVariants or Offerings + quantity + fulfillment override

ProductVariant
  ├─ sku, barcode(s)
  ├─ attribute_values
  └─ (optional) stock_settings, valuation_method override
```

- **Attribute System:** Typed (text, number+uom, enum, boolean, date), grouped by category/family, multi-language, validation rules. Storage: validated JSONB (GIN) + optional EAV for high-cardinality searchable attributes.
- **Bundle / Offering:** One commercial product that expands at order time into multiple fulfillment lines, each routed to the responsible module (Inventory, License service, Service/Project task, Subscription engine).
- **Fulfillment Profile** drives which downstream module receives the order line.

### 3.3 Module Boundaries & Dependencies

| Consumer Module       | Dependency on ProductCatalog | Type     | Notes |
|-----------------------|------------------------------|----------|-------|
| Inventory             | Hard (needs Variant for stock) | Hard    | StockItem = reference to Variant |
| Sales / Order Mgmt    | Hard for sellable products   | Hard/Soft | Soft if only pure services without stock |
| Pricing               | Hard                         | Hard    | Price lists keyed by Variant or Template |
| Manufacturing         | Hard for manufacturable      | Hard    | BOM lines → Variant |
| ChannelPartner        | Soft / via Agreement         | Soft    | Price lists & credit per agreement |
| Marketing             | Soft (catalog visibility)    | Soft    | |

Introduce **Module Entitlement** (Layer 1) later to declare these hard/soft dependencies formally.

### 3.4 Progressive Complexity (Feature Packs)

- Base: simple Product + one Variant, name, price, stockable flag.
- Pack: Variants + Attributes.
- Pack: Bundles / multi-nature Offerings.
- Pack: Subscription / License capabilities.
- Industry Presets pre-configure attribute sets, kinds, and default workflows.

### 3.5 Impact on Existing Artifacts

- Ownership Matrix: move `items` ownership from Inventory to ProductCatalog; Inventory keeps stock-related tables.
- Inventory `inv_items` becomes a thin projection or is replaced by `product_variants` reference + stock-specific fields.
- Sales/Procurement document lines reference `product_variant_id` (logical UUID).
- company_id must be added to all Layer 6 operational documents (addresses DEBT-HOLD-W7 partially).
- New ADRs needed for: Pricing ownership, OrderManagement vs Sales split, Module Entitlement model.

## 4. Consequences

### Positive

- Single Source of Truth for product definition.
- Real support for multi-faceted products without future rewrite.
- Cleaner modularity and independent module purchasing.
- Aligns with Finance-style maturity (ADR + Capability Catalog pattern).

### Negative / Trade-offs

- Requires migration path for any existing `inv_items` data (currently limited).
- Temporary dual-write or projection period during transition.
- More tables and contracts in Layer 5.
- Channel / Marketing Phase 2 must wait until this model stabilizes (already recommended).

### Neutral

- Structure Domain/Application/Infrastructure/API becomes mandatory for the new ProductCatalog module (and recommended for all new modules).

## 5. Implementation Outline (Documentation first)

1. Accept this ADR.
2. Update Ownership Matrix + Boundary Definition + Dependency Map.
3. Write detailed table definitions (ProductTemplate, ProductVariant, AttributeDef, AttributeValue, Packaging, BundleComponent, ProductKindFlags).
4. Define events: `ProductVariantCreated.v1`, `ProductBundleExpanded.v1`, etc.
5. Register related debts in Debt Register (Product ownership dualism, missing Variant, missing Bundle, Module Entitlement, company_id on trade documents).
6. Only after docs lock: implement code skeleton under Modules/ProductCatalog with clean architecture.

## 6. Alternatives Considered

| Alternative | Why rejected |
|-------------|--------------|
| Keep items inside Inventory + JSONB attributes | Violates Law 5.1 for commercial product data; blocks clean Sales-without-Inventory; insufficient for typed attributes & bundles |
| Put full product model inside Sales | Inventory and Manufacturing also need authoritative definition; creates duplicates |
| Simple enum + extra_attributes forever | Does not meet multi-nature / Variant / packaging requirements stated by product owner |
| Full PIM-style system now | Over-engineering; progressive packs preferred |

## 7. Status and Next Actions

- **Status:** Proposed
- **Required for acceptance:** Product owner confirmation of multi-nature Bundle requirement + review of this model.
- Immediate follow-ups after acceptance:
  1. Update Database Ownership Matrix.
  2. Register new debts (DEBT-MD-001 Product dual ownership, DEBT-MD-002 Missing Variant/Attribute model, DEBT-MD-003 Module Entitlement, DEBT-HOLD-W7 expansion).
  3. Draft table definitions document.
  4. Align Channel Phase 2 and Marketing with the new ProductCatalog contracts.

---

**Decision log**

| Date       | Change |
|------------|--------|
| 2026-12-03 | Initial Proposed version based on full architecture review and product vision for comprehensive modular ERP. |
