# ADR-MD-001 ProductCatalog Ownership and Multidimensional Product Model

- **Version:** 1.1
- **Status:** Accepted
- **Date:** 2026-12-03
- **Category:** Master Data / ERP Foundation (Layer 5)
- **Related:** Law 5.1 / 5.2 (Single Source of Truth), Boundary v2.3, Inventory ADD-05, Ownership Matrix, DEBT-HOLD-W7, DEBT-MD-001..005
- **Implementation companion:** `ProductCatalog_Domain_Architecture_and_Shared_Boundaries_v1.0.md`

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

**ProductCatalog** (new Bounded Context under Layer 5 – ERP Foundation, code module name TBD: `ProductCatalog`) is the **sole owner** of:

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
**Pricing** owns price lists, promotions, customer/channel pricing.  
**Manufacturing** owns BOM (referencing Product Variants), Routing, Production Orders.

No other module may create parallel product/item tables.

### 3.2 High-level Model (logical)

See detailed description in `ProductCatalog_Domain_Architecture_and_Shared_Boundaries_v1.0.md`.

Key elements:
- ProductTemplate → ProductVariant (SKU)
- Typed Attribute system
- Packaging hierarchy at product level
- Kind / Capability flags (not exclusive enum)
- Bundle / Offering with per-component Fulfillment Profile
- Order-time expansion into independent fulfillment lines

### 3.3 Module Boundaries & Dependencies

| Consumer Module       | Dependency on ProductCatalog | Type     | Notes |
|-----------------------|------------------------------|----------|-------|
| Inventory             | Hard                         | Hard    | StockItem = reference to Variant |
| Sales / Order Mgmt    | Hard for sellable products   | Hard/Soft | Soft if only pure services without stock |
| Pricing               | Hard                         | Hard    | Price lists keyed by Variant or Template |
| Manufacturing         | Hard for manufacturable      | Hard    | BOM lines → Variant |
| ChannelPartner        | Soft / via Agreement         | Soft    | Product scope per agreement |
| Marketing             | Soft                         | Soft    | Catalog visibility / targeting |

### 3.4 Progressive Complexity (Feature Packs)

- Base: simple Product + one Variant, name, price, stockable flag.
- Pack: Variants + Attributes.
- Pack: Bundles / multi-nature Offerings.
- Pack: Subscription / License capabilities.
- Industry Presets pre-configure attribute sets, kinds, and default workflows.

### 3.5 Impact on Existing Artifacts

- Ownership Matrix: move `items` ownership from Inventory to ProductCatalog.
- Boundary Definition updated to v2.3.
- Inventory `inv_items` becomes projection or is replaced by stock records referencing ProductVariant.
- Sales/Procurement/Manufacturing lines reference `product_variant_id`.
- company_id required on all Layer 6 operational documents.

## 4. Consequences

**Positive**  
Single Source of Truth, real multi-nature support, cleaner modularity, progressive complexity.

**Trade-offs**  
Migration path for any existing inv_items data; temporary dual-write possible; more tables in Layer 5; Channel/Marketing Phase 2 depends on this foundation.

## 5. Status and Next Actions

- **Status:** Accepted (2026-12-03)
- Companion document published: ProductCatalog Domain Architecture and Shared Boundaries v1.0
- Boundary Definition updated to v2.3
- Debt Register already contains DEBT-MD-001 … 005

**Immediate follow-ups:**
1. Detailed table definitions (DDL) for ProductCatalog entities
2. Update Database Ownership Matrix
3. Alignment notes / small amendments in Inventory, Sales, Manufacturing, Channel and Marketing ADDs
4. Capability Catalog skeleton for ProductCatalog (Finance-style)

---

**Decision log**

| Date       | Change |
|------------|--------|
| 2026-12-03 | Initial Proposed version. |
| 2026-12-03 | Accepted. Linked Domain Architecture document. Boundary v2.3 published. |
