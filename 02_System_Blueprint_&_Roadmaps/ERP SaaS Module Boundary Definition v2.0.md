# ERP SaaS Module Boundary Definition v2.0

- **Version:** 2.1
- **Last Updated:** 2026-12-02
- **Category:** System Blueprint & Roadmaps
- **Status:** Approved
- **Source:** HamarehERP Architecture Documentation
- **Amendment:** ChannelPartner (Layer 6 operational agency) ownership — 2026-12-02

---

__ERP SaaS Module Boundary Definition__

__Version 2.1__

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

مثال:

صحیح:

Invoice

Owner:

Accounting

غلط:

Invoice

Accounting

\+

Sales

__Rule 2 - No Direct Database Access__

هیچ Module اجازه ندارد:

- جدول Module دیگر را Query کند. 
- داده Module دیگر را Update کند. 
- Foreign Key مستقیم ایجاد کند. 

__Rule 3 - Allowed Communication__

ارتباط فقط:

API Contract

یا

Service Contract

یا

Domain Event

یا

Integration Event

__3. SaaS Platform Modules__

__3.1 Tenant Management__

__Responsibility__

مدیریت مشتری SaaS

__Owned Entities__

Tenant

Tenant Profile

Tenant Domain

Tenant Status

Tenant Configuration

__Provides__

API:

Tenant API

Events:

TenantCreated.v1

TenantActivated.v1

TenantSuspended.v1

__Depends On__

None

__3.2 Subscription & Billing__

__Responsibility__

مدیریت مدل درآمد SaaS

__Owned Entities__

Plan

Plan Feature

Subscription

Invoice

Billing Transaction

__Provides__

Subscription API

Billing API

Events:

SubscriptionActivated.v1

SubscriptionExpired.v1

InvoiceCreated.v1

Depends:

Tenant Management

__3.3 Payment Gateway__

__Responsibility__

ارتباط با سیستم‌های پرداخت

Owned:

Payment Transaction

Payment Provider

Provides:

Payment API

Events:

PaymentSucceeded.v1

PaymentFailed.v1

Depends:

Billing

__3.4 Partner Layer (Layer 3 — SaaS platform only)__

__Responsibility__

شرکای فروش **پلتفرم هماره** (affiliate / reseller لایسنس SaaS)

Owned:

Partner (platform)

Partner User map

Partner Agreement

Partner Commission Rule / Commission / Payout

**Must not own:** tenant operational agency, sales leads of customer products, production orders.

See Layer 6 ChannelPartner for customer product channel.

__4. Identity & Security Core__

__4.1 Identity Management__

Owned:

User

Credential

Profile

Session

Provides:

Authentication API

Events:

UserCreated.v1

UserActivated.v1

PasswordChanged.v1

__4.2 Authorization__

Owned:

Role

Permission

Scope

Access Rule

Provides:

Permission Check API

Rules:

تمام Moduleها مصرف‌کننده این بخش هستند.

Channel portal users use Identity roles/permissions (`channel.*`); mapping table owned by ChannelPartner.

__5. ERP Foundation Modules__

__5.1 Organization Management__

Owned:

Company

Branch

Department

Organization Tree

Events:

CompanyCreated.v1

BranchCreated.v1

**Explicit:** Channel Partner / agency is **not** a Branch and is **not** inserted as child Company for channel purposes. Principal is referenced by logical UUID from Channel agreement.

__5.2 Master Data Management__

__Responsibility__

مدیریت داده‌های عمومی مشترک

Owned:

Currency

Unit

Country

Language

Tax Definition

Business Partner (generic party roles — customer/supplier/contractor as master)

Important:

Master Data مالک تمام داده‌ها نیست.

داده تخصصی Moduleها متعلق به خودشان است.

Channel commercial contract and capabilities are **not** Master Data BP alone; ChannelPartner owns channel entities. BP may still represent the legal party record when needed.

__5.3 Workflow Engine__

Owned:

Workflow Definition

Workflow Instance

Approval Step

Approval History

Provides:

Workflow API

Events:

WorkflowCompleted.v1

__5.4 Document Management__

Owned:

Document

Attachment

File Metadata

Provides:

Document API

__6. ERP Business Modules__

__6.1 Accounting__

Owned:

Chart Of Account

Journal

Accounting Entry

Ledger

Financial Document

Payment Allocation

Consumes:

InvoiceCreated

PurchaseCompleted

SalesCompleted

Channel settlement / commission payout events (posting only)

Produces:

JournalCreated.v1

__6.2 Inventory__

Owned:

Warehouse

Stock

Inventory Movement

Stock Adjustment

Inventory Transaction

Consumes:

SalesConfirmed

PurchaseCompleted

Produces:

InventoryChanged.v1

Phase 2: warehouse may be **linked** to channel partner by logical ref when `can_hold_stock`; Inventory remains owner of stock truth.

__6.3 Sales (ProcurementSales commercial side)__

Owned:

Customer (commercial profile as designed)

Lead / Opportunity (until Marketing module owns CRM — interim may be Sales or future Marketing)

Sales Order

Sales Invoice Reference (commercial)

Produces:

SalesConfirmed.v1

Consumes:

InventoryChanged

Channel order-submit / referral events

**Channel attribution:** SO may store logical `channel_partner_id` + `agreement_id`; ChannelPartner does not own SO rows.

__6.4 Purchase__

Owned:

Supplier

Purchase Request

Purchase Order

Purchase Receipt

Produces:

PurchaseCompleted.v1

__6.5 Manufacturing__

Owned:

Bill Of Material

Production Order

Work Order

Production Transaction

Consumes:

InventoryChanged

Channel production-request events

Produces:

ProductionCompleted.v1

Logical channel attribution on production request/order allowed; Manufacturing owns the order.

__6.6 Human Resource__

Owned:

Employee

Attendance

Payroll

HR Document

Depends:

Identity

Organization

__6.7 Project Management__

Owned:

Project

Task

Resource Allocation

Project Cost

Depends:

Identity

Organization

__6.8 Channel Partner (Operational Agency) — Layer 6__

__Code module (planned):__ `ChannelPartner` / `App\Modules\ChannelPartner`

__Responsibility__

Tenant-scoped **operational channel** for marketing/sales of the **customer’s** products: partner identity, agreements, capability flags, commission/payout for operational deals, channel user mapping, portal-scoped financial self-service.

__Owned Entities__

- Channel Partner
- Channel Partner User (map to Identity user_id)
- Channel Agreement (+ capability set / versioning)
- Channel Commission Rule
- Channel Commission (snapshot)
- Channel Payout
- Channel contacts / documents / bank accounts / activity logs (channel domain)

__Does NOT own__

- Organization Company / Branch
- Layer 3 SaaS `partners` tables
- Sales Order, Production Order, Stock truth, Principal GL
- End-customer master as SoR (Sales/MasterData)

__Provides__

- Channel Partner API
- Agreement & capability API
- Commission calculate / list / payout API
- Events e.g. ChannelLeadReferred.v1, ChannelSalesOrderSubmitted.v1, ChannelProductionRequested.v1, ChannelCommissionEarned.v1, ChannelPayoutIssued.v1

__Depends On (logical / contracts only)__

- IdentityCore (users, `channel.*` permissions)
- Organization (principal_company_id)
- ProcurementSales / Manufacturing (create/refer documents owned there)
- FinancialAccounting (consumes settlement events)
- Inventory (Phase 2 depot link)

__Docs__

`06_Vertical_ERP_Modules/08_Channel_Partner_Agency/`

__7. Ownership Matrix__

__Entity Type__

__Owner__

Tenant

Tenant Management

User

Identity

Role

Authorization

Company / Branch

Organization

Currency

Master Data

Workflow

Workflow Engine

Document

Document Management

Platform Partner (SaaS)

Partner Layer (L3)

Channel Partner (operational)

**ChannelPartner (L6)**

Channel Agreement / Commission / Payout

**ChannelPartner (L6)**

Invoice (GL)

Accounting

Stock

Inventory

Sales Order

Sales

Purchase Order

Purchase

BOM / Production Order

Manufacturing

Employee

HR

Project

Project Management

__8. Final Rule__

هیچ Module جدیدی قبل از مشخص شدن موارد زیر ایجاد نمی‌شود:

1. مسئولیت 
2. مالک Entity 
3. API Contract 
4. Event Contract 
5. Dependency 
6. Tenant Impact 

**ChannelPartner baseline locked 2026-12-02** per ADD + Interaction Rules.
