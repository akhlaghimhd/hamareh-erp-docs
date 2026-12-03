# Database Ownership Matrix v1.2

- **Version:** 1.2
- **Last Updated:** 2026-12-03
- **Category:** Identity & Master Data Layer
- **Status:** Approved
- **Source:** HamarehERP Architecture Documentation
- **Aligned with:** ADR-MD-001 (Accepted), Boundary Definition v2.3, ProductCatalog Domain Architecture v1.0

---

__Database Ownership Matrix__

__Version 1.2__

__Status:__ Architectural Decision Document  
__State:__ Database Ownership Reference  
__Project:__ HamarehERP SaaS Platform

__1. Purpose__

این سند مالکیت رسمی داده‌ها در پلتفرم HamarehERP را مشخص می‌کند.

قوانین:

- هر Table فقط یک Owner دارد.  
- هر Entity فقط در یک Context تعریف می‌شود.  
- هیچ Module اجازه ایجاد نسخه موازی از Entity دیگر ندارد.  
- طراحی ERD باید بر اساس این سند انجام شود.  

__2. Ownership Model__

ساختار مالکیت:

SaaS Platform → Identity Core → ERP Foundation → Business Modules

__3. SaaS Platform Database Ownership__

Database: `hamareh_saas_core`

### 3.1 Tenant Management
Schema: `saas`  
Tables: tenants, tenant_domains, tenant_settings, tenant_status_history → **Tenant Management**

### 3.2 Subscription & Billing (Platform)
Schema: `billing`  
Tables: plans, plan_features, subscriptions, invoices, billing_transactions → **Subscription**

### 3.3 Platform Administration
Schema: `platform`  
Tables: platform_settings, platform_audit_logs, failed_events → **Platform Admin / Event System**

__4. Identity Core Ownership__

Database: `hamareh_saas_core`  
Schema: `identity`

### 4.1 Identity Management
users, credentials, profiles, user_sessions → **Identity**

### 4.2 Authorization
roles, permissions, scopes, role_permissions, user_roles, user_scopes → **Authorization**

__5. ERP Foundation Ownership__

Database: `hamareh_erp_tenants`

### 5.1 Organization Module
Schema: `organization`  
companies, branches, departments, organization_units → **Organization**

### 5.2 Master Data Module (shared lookups only)
Schema: `master_data`  
currencies, exchange_rates, units (global UOM), countries, languages, tax_definitions, calendars → **Master Data**

**Note:** Product / Item definitions are **not** owned by Master Data (see 5.3).

### 5.3 ProductCatalog Module (NEW – Layer 5)
Schema: `product_catalog` (or `catalog`)

| Table / Entity group              | Owner           | Description |
|-----------------------------------|-----------------|-------------|
| product_templates                 | ProductCatalog  | Conceptual product |
| product_variants                  | ProductCatalog  | SKU / sellable unit |
| attribute_definitions             | ProductCatalog  | Typed attributes |
| attribute_values                  | ProductCatalog  | Values bound to template/variant |
| product_categories / families     | ProductCatalog  | Classification + attribute inheritance |
| product_packaging                 | ProductCatalog  | Packaging hierarchy & conversion |
| product_kind_flags                | ProductCatalog  | Capability flags (stockable, digital, service, …) |
| product_bundles / offering_components | ProductCatalog | Bundle composition |
| fulfillment_profiles              | ProductCatalog  | How a component is executed |
| product_lifecycle_status          | ProductCatalog  | Draft / Active / Phase-out / Obsolete |
| supplier_product_codes / customer_product_codes | ProductCatalog | External codes |
| product_substitutes / related     | ProductCatalog  | Relations |

**ProductCatalog is the sole owner of product definition.** No other module may create parallel `items` / `products` tables.

### 5.4 Workflow Module
Schema: `workflow`  
workflow_definitions, workflow_steps, workflow_instances, workflow_approvals, workflow_history → **Workflow**

### 5.5 Document Management
Schema: `documents`  
documents, attachments, document_versions, file_metadata → **Document Management**

__6. ERP Business Module Ownership__

Database: `hamareh_erp_tenants`

### 6.1 Accounting / FinancialAccounting
Schema: `accounting`  
chart_of_accounts, accounts, fiscal_periods, journals, journal_entries, journal_lines, financial_documents → **Accounting**

### 6.2 Inventory Module
Schema: `inventory`

| Table                    | Owner     | Notes |
|--------------------------|-----------|-------|
| warehouses               | Inventory | |
| warehouse_locations      | Inventory | |
| stock_balances           | Inventory | Keyed by product_variant_id (logical) |
| inventory_movements      | Inventory | |
| stock_adjustments        | Inventory | |
| batches / serials        | Inventory | |
| (legacy) items           | **Deprecated** | Ownership moved to ProductCatalog. Existing inv_items becomes projection or is migrated. |

Inventory owns **stock truth** only. It does not own product definition.

### 6.3 Sales / OrderManagement
Schema: `sales`

| Table                    | Owner              | Notes |
|--------------------------|--------------------|-------|
| customers (commercial)   | Sales              | As designed |
| sales_orders             | Sales / OrderMgmt  | Must carry company_id |
| sales_order_lines        | Sales / OrderMgmt  | References product_variant_id |
| sales_history            | Sales              | |
| leads                    | **Marketing**      | Moved (Boundary v2.2+) |
| opportunities            | **Marketing**      | Moved |

### 6.4 Purchase Module
Schema: `purchase`  
suppliers, purchase_requests, purchase_orders, purchase_order_lines, purchase_receipts → **Purchase**  
Lines reference product_variant_id. company_id required.

### 6.5 Manufacturing Module
Schema: `manufacturing`  
bill_of_materials, bom_components, production_orders, work_orders, production_transactions → **Manufacturing**  
BOM components and finished goods reference product_variant_id.

### 6.6 HR Module
Schema: `hr`  
employees, employee_profiles, attendance_records, payroll_records, hr_documents → **HR**

### 6.7 Project Management
Schema: `projects`  
projects, project_tasks, project_members, resource_allocations → **Project Management**

### 6.8 Channel Partner (Layer 6)
Schema: `channel`  
channel_partners, channel_agreements, channel_capabilities, commissions, payouts → **ChannelPartner**  
Does not own product master or Lead table.

### 6.9 Marketing (Layer 6)
Schema: `marketing`  
leads, lead_activities, pipeline_stages, campaigns, lead_handoffs → **Marketing**

### 6.10 Pricing (planned)
Schema: `pricing`  
price_lists, price_list_items, promotions → **Pricing**  
Keyed by product_variant_id.

### 6.11 Contracts & Subscriptions (planned)
Schema: `contracts`  
subscription_contracts, entitlements, license_records → **Contracts**  
References product_variants with subscription/digital flags.

__7. Cross Cutting Tables__

| Table           | Owner          |
|-----------------|----------------|
| audit_logs      | Audit          |
| notifications   | Notification   |
| event_outbox    | Event System   |
| system_logs     | Platform Admin |

__8. Forbidden Duplicate Entities__

ایجاد موارد زیر در Moduleهای دیگر ممنوع است:

| Entity / Concept          | Sole Owner       |
|---------------------------|------------------|
| User / Role / Permission / Scope | Identity / Authorization |
| Tenant                    | Tenant Management |
| Company / Branch          | Organization     |
| Currency / Country / Language / global UOM | Master Data |
| **ProductTemplate / ProductVariant / Attribute / Bundle** | **ProductCatalog** |
| Stock balance / Movement  | Inventory        |
| Lead / Opportunity        | Marketing        |
| Channel Partner / Agreement | ChannelPartner |
| Document                  | Document Management |

مثال ممنوع:
- Inventory یا Sales ایجاد جدول `items` / `products` موازی
- Sales مالکیت Lead
- هر ماژول ایجاد جدول users یا roles

__9. ERD Preparation Rules__

قبل از رسم ERD برای هر Table باید مشخص باشد:

1. Database  
2. Schema  
3. Module Owner  
4. Tenant Requirement  
5. Foreign Key Policy (physical only inside same Bounded Context)  
6. Event Impact  
7. Logical reference to ProductVariant where applicable

__10. Final Ownership Statement__

One Entity → One Module → One Database Owner → One Source Of Truth

این سند مرجع رسمی طراحی ERD، Schema و Migration است.

**Change log**

| Date       | Change |
|------------|--------|
| 2026-08-18 | Initial v1.0 |
| 2026-12-03 | v1.2 – ProductCatalog ownership of all product definition tables; Inventory limited to stock; Lead/Opportunity moved to Marketing; Pricing & Contracts placeholders; company_id note on trade documents. Aligned with ADR-MD-001 and Boundary v2.3. |
