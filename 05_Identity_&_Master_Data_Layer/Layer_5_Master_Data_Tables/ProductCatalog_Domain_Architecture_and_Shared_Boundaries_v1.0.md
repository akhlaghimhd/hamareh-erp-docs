# ProductCatalog Domain Architecture and Shared Boundaries v1.0

- **Version:** 1.0
- **Status:** Approved (aligned with ADR-MD-001)
- **Date:** 2026-12-03
- **Category:** ERP Foundation – Layer 5
- **Parent ADR:** ADR-MD-001 ProductCatalog Ownership and Multidimensional Product Model
- **Related:** Boundary Definition v2.2+, Ownership Matrix, Inventory ADD-05, Sales/Procurement, Manufacturing, ChannelPartner, Marketing, Finance

---

## 1. Purpose

This document formalizes the **ProductCatalog** bounded context as the single source of truth for all sellable and stockable definitions in HamarehERP. It defines:

- Core entities and their responsibilities
- Support for physical, digital/software, service, subscription and hybrid (multi-nature) products
- Shared boundary contracts with Sales, Order Management, Inventory, Manufacturing, Pricing, ChannelPartner, Marketing and Finance
- Progressive complexity rules (Feature Packs)
- Practical implementation principles that avoid both oversimplification and over-engineering

## 2. Core Principles

1. **Single Ownership (Law 5.1 / 5.2)**  
   Product definition lives only in ProductCatalog. No parallel `items` / `products` tables in Inventory, Sales or any other module.

2. **Separation of Definition vs Execution**  
   - ProductCatalog = *what* can be sold / manufactured / stocked  
   - Inventory = *how much* and *where* (stock, reservation, movement)  
   - Order / Sales = *commercial commitment* and orchestration  
   - Manufacturing = *how it is made* (BOM, routing, production order)  
   - Fulfillment modules = *how each component is delivered*

3. **Capability Flags, not rigid Type enum**  
   A product can be simultaneously stockable + sellable + manufacturable + digital + service component. Flags drive behavior; they are not mutually exclusive.

4. **Fulfillment Profile per component**  
   When a hybrid offering is ordered, the system expands it into independent fulfillment lines. Each line is routed to the responsible module.

5. **Progressive disclosure**  
   Simple businesses see only name, SKU, price, stock. Variants, attributes, bundles and subscriptions appear only when the corresponding Feature Pack is active.

6. **Logical references only**  
   No physical foreign keys across module boundaries. All cross-module links use UUID + typed logical reference.

## 3. Core Entities (ProductCatalog)

### 3.1 ProductTemplate
Conceptual product (the idea customers recognize).  
Holds shared attributes, default packaging, kind flags, lifecycle status, category links, multi-language names/descriptions.

### 3.2 ProductVariant (SKU)
Concrete sellable / stockable unit.  
Has unique SKU / barcode(s), attribute value set, optional overrides (weight, valuation method, supplier codes).  
This is the primary key referenced by Sales Order lines, Stock balances, BOM components, Price list entries.

### 3.3 AttributeDefinition + AttributeValue
Typed attributes (text, number + UOM, enum, boolean, date, file).  
Scoped to Product Family / Category or specific Template.  
Support inheritance, validation rules, multi-language labels, searchability flags.  
Storage: validated JSONB (GIN) for flexibility + selective EAV for high-cardinality searchable fields.

### 3.4 Packaging / UOM Conversion
Per-product packaging hierarchy (piece → inner carton → outer carton → pallet).  
Conversion factors belong to the product, not only to the global UOM table.

### 3.5 ProductKind / Capability Flags
Boolean or bitmask flags on Template (or Variant override):

- `is_stockable`
- `is_sellable`
- `is_purchasable`
- `is_manufacturable`
- `is_service`
- `is_digital` / `is_license`
- `is_subscription`
- `is_bundle` / `is_offering`

### 3.6 Bundle / Offering Composition
Table of components (other Variants or nested Offerings) with quantity, optional price override, and **Fulfillment Profile** override.  
When ordered, OrderManagement expands the bundle into discrete fulfillment lines.

### 3.7 Fulfillment Profile
Defines how a line is executed:

| Profile              | Responsible Module          | Typical Actions                     |
|----------------------|-----------------------------|-------------------------------------|
| PhysicalShip         | Inventory + Logistics       | Reserve, pick, pack, ship           |
| DigitalDelivery      | License / Digital service   | Generate license key / download link|
| ServiceExecution     | Project / Service / HR      | Create task / work order            |
| SubscriptionBilling  | Contracts & Subscriptions   | Create recurring contract / invoice |
| LicenseIssue         | License engine              | Activate entitlement                |

### 3.8 Supporting
- ProductCategory / Family (with attribute set inheritance)
- ProductLifecycleStatus (Draft, Active, Phase-out, Obsolete)
- SupplierProductCode / CustomerProductCode
- Substitute / Related products
- Media / Documents (logical link to DocumentManagement)

## 4. Shared Boundaries (Contracts)

### 4.1 ProductCatalog ↔ Inventory

**ProductCatalog provides:**  
- Variant identity, stockable flag, base UOM, valuation method hint, batch/serial requirement flags

**Inventory owns:**  
- Stock balances, reservations, locations, movements, batches/serials, landed cost, cycle count

**Contract:**  
Inventory never creates product definitions. It only maintains stock against `product_variant_id`.  
Event: `ProductVariantStockabilityChanged.v1`

### 4.2 ProductCatalog ↔ Sales / OrderManagement

**Sales / Order owns:**  
- Commercial documents (Quotation, Sales Order, Invoice, Credit Note)  
- Order lines that reference `product_variant_id`  
- Expansion of Bundle into fulfillment lines  
- Customer-specific pricing application (consumes Pricing)

**ProductCatalog provides:**  
- Catalog visibility, sellable flag, default packaging, tax category hint

**Hard rule:**  
A pure service-only tenant can run Sales without Inventory if no stockable variants are used.

### 4.3 ProductCatalog ↔ Pricing & Promotions

Pricing owns price lists, customer/channel/agreement prices, discounts, promotions.  
All prices are keyed by `product_variant_id` (or Template + attribute conditions).  
ProductCatalog never stores selling prices.

### 4.4 ProductCatalog ↔ Manufacturing

Manufacturing owns:  
- BOM (versioned) – components are ProductVariants  
- Routing / Work Centers  
- Production Order / Work Order  
- Co-products, by-products, scrap, WIP

ProductCatalog provides manufacturable flag and attribute data needed for configuration.

### 4.5 ProductCatalog ↔ ChannelPartner

Channel Agreement can restrict which product categories / variants the partner may sell.  
Price lists and credit limits are per Agreement.  
Channel never owns product master data.

### 4.6 ProductCatalog ↔ Marketing

Marketing may reference products for campaign targeting and lead qualification, but never owns the catalog.  
Lead conversion creates a Sales Order request that carries `product_variant_id`s.

### 4.7 ProductCatalog ↔ Finance / Accounting

Finance consumes valuation method, tax category, revenue recognition hints (especially for subscriptions and bundles).  
No product master data is duplicated in Finance.

### 4.8 ProductCatalog ↔ Contracts & Subscriptions (future)

Subscription products and entitlements reference ProductVariants with `is_subscription` or `is_license` flags.  
Recurring billing and entitlement lifecycle live in the Contracts module.

## 5. Practical Rules (Anti-Simplification & Anti-Overengineering)

**Do not simplify away:**
- Variant layer (color × size is real business need)
- Typed attributes with validation
- Packaging conversion at product level
- Bundle expansion with independent fulfillment
- company_id on all operational documents (Holding requirement)

**Do not over-engineer now:**
- Full CPQ configurator engine
- Complete PLM / Engineering Change Management
- Industry-specific recipes (process manufacturing formulas) as core – support via extensibility later
- Omni-channel content management (belongs to PIM / Marketing later)

**Implementation sequence (recommended):**
1. ProductTemplate + ProductVariant + basic Attribute + Kind flags  
2. Packaging & UOM conversion  
3. Bundle composition + Fulfillment Profile  
4. Integration with Order expansion  
5. Manufacturing BOM linkage  
6. Subscription / License profiles  
7. Advanced configuration / CPQ if market demands

## 6. Impact on Existing Documents

| Document | Required change |
|----------|-----------------|
| Ownership Matrix | Move `items` ownership from Inventory to ProductCatalog |
| Boundary Definition | Add ProductCatalog as Layer 5 owner; update Sales / Inventory / Manufacturing / Channel / Marketing sections |
| Inventory ADD-05 | Clarify that inv_items becomes projection or is replaced by stock records referencing ProductVariant |
| Procurement/Sales tables | Lines reference product_variant_id; add company_id |
| Manufacturing tables | BOM components reference product_variant_id |
| Channel / Marketing ADDs | Explicit dependency on ProductCatalog contracts |
| Debt Register | DEBT-MD-001 … 005 already registered; close them as work is completed |

## 7. Module Entitlement Implication

A future Module Entitlement model (Layer 1) must declare:

- Hard dependency: Inventory → ProductCatalog  
- Hard dependency: Manufacturing → ProductCatalog  
- Soft dependency: Sales → Inventory (only when stockable products are used)  
- Soft dependency: ChannelPartner → ProductCatalog (via Agreement product scope)

This enables customers to buy modules independently while protecting data integrity.

## 8. Status and Next Actions

- This document + ADR-MD-001 form the locked product foundation.  
- Next concrete deliverables:  
  1. Detailed table definitions (DDL style) for ProductCatalog entities  
  2. Update of Ownership Matrix and Boundary Definition v2.3  
  3. Alignment notes in Inventory, Sales, Manufacturing, Channel and Marketing ADDs  
  4. Capability Catalog skeleton for ProductCatalog (similar to Finance)

---

**Change log**

| Date       | Change |
|------------|--------|
| 2026-12-03 | Initial version – multi-nature product model, shared boundaries, progressive complexity rules. |
