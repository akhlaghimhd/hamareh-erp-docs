# ERP SaaS Module Boundary Definition v2.3

- **Version:** 2.3
- **Last Updated:** 2026-12-03
- **Category:** System Blueprint & Roadmaps
- **Status:** Approved
- **Source:** HamarehERP Architecture Documentation
- **Amendments:**
  - ChannelPartner (2026-12-02)
  - Marketing Lead SoR (2026-12-02)
  - ProductCatalog as sole product owner + multi-nature model (2026-12-03, ADR-MD-001)

---

__ERP SaaS Module Boundary Definition__

__Version 2.3__

__Status:__ Architectural Decision Document  
__State:__ Consolidated Module Ownership Definition  
__Project:__ HamarehERP SaaS Platform

__1. Purpose__

این سند مرزهای رسمی تمام Bounded Contextهای سیستم HamarehERP را مشخص می‌کند.

اهداف:

- تعیین مالکیت Entityها  
- جلوگیری از ایجاد داده‌های تکراری  
- مشخص کردن مسئولیت هر Module  
- تعیین API Ownership  
- تعیین Event Ownership  
- جلوگیری از Coupling مستقیم  

اصل اصلی:

هر قابلیت، هر Entity و هر داده فقط یک مالک دارد.

__2. Global Module Rules__

__Rule 1 - Single Ownership__  
هر Entity فقط در یک Module تعریف می‌شود.

__Rule 2 - No Direct Database Access__  
هیچ Module اجازه ندارد جدول Module دیگر را Query/Update کند یا Foreign Key مستقیم ایجاد کند.

__Rule 3 - Allowed Communication__  
API Contract یا Service Contract یا Domain Event یا Integration Event.

__Rule 4 - Product Definition Ownership (new 2026-12-03)__  
تعریف محصول (ProductTemplate, ProductVariant, Attribute, Packaging, Bundle, Kind flags, Fulfillment Profile) فقط متعلق به **ProductCatalog** است. هیچ ماژول دیگری حق ایجاد جدول موازی item/product ندارد.

__3. SaaS Platform Modules__

__3.1 Tenant Management__ — unchanged.  
__3.2 Subscription & Billing__ — platform plans only; tenant product catalog is separate.  
__3.3 Payment Gateway__ — unchanged.  
__3.4 Partner Layer (Layer 3 — SaaS platform only)__  
شرکای فروش **پلتفرم هماره**. Must not own tenant operational agency or product master data.

__4. Identity & Security Core__

User, Role, Permission, Scope.  
Channel uses `channel.*`; Marketing uses `marketing.*`; ProductCatalog uses `product.*` / `catalog.*`.

__5. ERP Foundation Modules__

__5.1 Organization__ — Companies, Branches, Departments. Unchanged.  
Channel Partner is not Branch.

__5.2 Master Data (Platform & shared lookups)__  
Currencies, Countries, Languages, global UOMs, Tax definitions, Calendars.  
**Does NOT own product/item definitions** (moved to ProductCatalog).

__5.3 ProductCatalog (NEW – Layer 5)__  

__Code module (planned):__ `ProductCatalog` / `App\Modules\ProductCatalog`

__Responsibility__  
Sole owner of all product definitions used by Sales, Inventory, Manufacturing, Channel, Marketing and Finance.

__Owned Entities__  
- ProductTemplate  
- ProductVariant (SKU)  
- AttributeDefinition / AttributeValue  
- ProductCategory / Family  
- Packaging & UOM conversion (product-level)  
- Bundle / Offering composition  
- ProductKind / Capability flags  
- Fulfillment Profile definitions  
- Lifecycle status, supplier/customer codes, substitutes

__Does NOT own__  
- Stock balances, reservations, movements (Inventory)  
- Sales Orders, commercial documents (Sales)  
- BOM, Production Orders (Manufacturing)  
- Price lists (Pricing)  
- Channel Agreements / Commissions  
- Leads (Marketing)

__Provides__  
- Product / Variant / Attribute / Bundle APIs  
- Events: ProductVariantCreated/Updated, ProductBundleExpanded, ProductStockabilityChanged, ProductLifecycleChanged

__Depends On__  
- Organization (company scope where required)  
- DocumentManagement (optional media)  
- IdentityCore (`product.*` permissions)

__Docs__  
`05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/ProductCatalog_Domain_Architecture_and_Shared_Boundaries_v1.0.md`  
`ADR-MD-001_ProductCatalog_Ownership_and_Multidimensional_Model_v1.0.md`

__5.4 Workflow / Document Management__ — unchanged rules.

__6. ERP Business Modules__

__6.1 Accounting / FinancialAccounting__  
GL, journals, AR/AP, tax. Consumes valuation method, tax category and revenue-recognition hints from ProductCatalog / Subscriptions. Never owns product master.

__6.2 Inventory__  
Stock truth (balances, locations, movements, batches/serials, valuation execution).  
References `product_variant_id` only. Does **not** own product definition.  
Phase 2 channel depot link only.

__6.3 Sales (ProcurementSales commercial side) + OrderManagement__  
Owned: commercial customer profile (as designed), Sales Order, commercial documents, order expansion of Bundles into fulfillment lines.  
**Does NOT own Lead/Opportunity as SoR** (Marketing owns).  
**Does NOT own product definition.**  
SO lines store logical `product_variant_id`, optional `channel_partner_id`, `lead_id`, `agreement_id`.  
Must carry `company_id` (Holding isolation – DEBT-MD-005 / DEBT-HOLD-W7).

__6.4 Purchase__  
Purchase documents reference `product_variant_id`. Same company_id rule.

__6.5 Manufacturing__  
Owns Production Order, BOM (versioned), Routing, Work Orders, co-/by-products, WIP.  
BOM components and finished goods reference `product_variant_id`.  
Consumes manufacturable flag and attributes from ProductCatalog.

__6.6 Human Resource / Project Management__ — unchanged.  
Service fulfillment lines may create tasks/projects.

__6.7 Channel Partner (Operational Agency) — Layer 6__  
Owned: Channel Partner, users map, agreements, capabilities, commission, payout.  
May restrict sellable product categories/variants via Agreement.  
Does **not** own product master or Lead table.  
Docs: `06_Vertical_ERP_Modules/08_Channel_Partner_Agency/`

__6.8 Marketing (CRM Lead domain) — Layer 6__  
Owned: Lead, Pipeline, Campaign, Activities, Handoff log.  
May reference products for targeting; never owns catalog.  
Handoff events carry product_variant references when converting to Sales.  
Docs: `06_Vertical_ERP_Modules/09_Marketing/`

__6.9 Pricing & Promotions (planned)__  
Owns price lists, promotions, customer/channel/agreement prices.  
Keyed by product_variant_id (or Template + conditions).  
ProductCatalog never stores selling prices.

__6.10 Contracts & Subscriptions (planned)__  
Owns recurring contracts, entitlements, license issuance for products flagged as subscription/digital.  
References ProductVariants.

__7. Ownership Matrix (selected – updated)__

| Entity                        | Owner            |
|-------------------------------|------------------|
| ProductTemplate / Variant / Attribute / Bundle / Kind flags | **ProductCatalog** |
| Stock balance / Movement / Batch | Inventory        |
| Lead / Opportunity / Campaign | **Marketing**    |
| Channel Partner / Agreement / Commission | ChannelPartner |
| Sales Order / Commercial docs | Sales / OrderManagement |
| Production Order / BOM        | Manufacturing    |
| Price List / Promotion        | Pricing          |
| Platform Partner (SaaS)       | Partner Layer L3 |
| Company / Branch              | Organization     |
| Chart of Accounts / Journal   | Accounting       |

__8. Final Rule__

هیچ Module جدیدی قبل از مشخص شدن مسئولیت، مالک Entity، API، Event، Dependency و Tenant Impact ایجاد نمی‌شود.

**ProductCatalog foundation locked 2026-12-03 (ADR-MD-001 + Domain Architecture v1.0).**  
**ChannelPartner + Marketing baselines locked 2026-12-02.**
