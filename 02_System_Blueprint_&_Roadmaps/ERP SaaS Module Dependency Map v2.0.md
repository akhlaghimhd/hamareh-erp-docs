# ERP SaaS Module Dependency Map v2.0

- **Version:** 2.1
- **Last Updated:** 2026-12-02
- **Category:** System Blueprint & Roadmaps
- **Status:** Approved
- **Source:** HamarehERP Architecture Documentation
- **Amendment:** ChannelPartner Layer 6 dependencies — 2026-12-02

---

__ERP SaaS Module Dependency Map__

__Version 2.1__

__Status:__ Architectural Decision Document  
__State:__ Consolidated Dependency Definition  
__Project:__ HamarehERP SaaS Platform

__1. Purpose__

این سند روابط وابستگی بین Moduleهای HamarehERP را مشخص می‌کند.

اهداف:

- جلوگیری از Dependency اشتباه 
- جلوگیری از Circular Dependency 
- تعیین ترتیب توسعه 
- مشخص کردن جهت ارتباطات 
- حفظ قابلیت مهاجرت آینده به Microservices 

اصل پایه:

Dependency فقط از بالا به پایین است.

__2. Dependency Direction Model__

ساختار نهایی:

SaaS Platform Layer

        ↓

Identity & Security Core

        ↓

ERP Foundation Layer

        ↓

ERP Business Modules

        ↓

Extensions & Integrations

__3. Dependency Rules__

__Rule 1__

Layer پایین‌تر اجازه Dependency به Layer بالاتر ندارد.

مثال غیرمجاز:

Identity

   ↓

Accounting

Identity نباید چیزی درباره Accounting بداند.

__Rule 2__

Core مستقل است.

Identity نباید وابسته باشد به:

- Inventory 
- Sales 
- Accounting 
- Manufacturing 
- ChannelPartner 

__Rule 3__

Business Moduleها فقط از Core و Foundation استفاده می‌کنند.

Cross-business communication: **events / service contracts only** (no DB coupling).

__Rule 4 — ChannelPartner vs PartnerLayer__

- Layer 3 PartnerLayer must **not** depend on ChannelPartner.
- ChannelPartner must **not** import Layer 3 partner tables or share commission schema.
- Pattern reuse (agreement/rule/commission/payout) is conceptual only.

__4. Global Dependency Graph__

                 SaaS Platform

        Tenant Management

                |

      Subscription & Billing

                |

        Payment Gateway

        Partner Layer (L3 SaaS only)

                     ↓

             Identity Core

       Identity Management

       Authorization

       Scope Management

                     ↓

           ERP Foundation

       Organization

       Master Data

       Workflow

       Document Management

                     ↓

          ERP Business Modules

       Accounting

       Inventory

       Sales

       Purchase

       Manufacturing

       HR

       Project Management

       **ChannelPartner (operational agency)**

__5. SaaS Platform Dependencies__

__Tenant Management__

Dependency:

None

Used By:

Identity

Subscription

Billing

Notification

ERP Foundation

__Subscription & Billing__

Depends On:

Tenant Management

Used By:

All Licensed Modules (feature packs)

__Payment Gateway__

Depends On:

Subscription & Billing

__Partner Layer (L3)__

Depends On:

Tenant / Identity (logical user map)

Used By:

SaaS admin / platform billing commission flows only

Does **not** feed ERP ChannelPartner.

__6. Identity Core Dependencies__

__Identity Management__

Depends On:

Tenant Management

Provides:

User Context

Authentication

JWT

Session

Used By:

All Modules including ChannelPartner

__Authorization__

Depends On:

Identity Management

Provides:

Role

Permission (`channel.*` for portal)

Scope Validation (principal staff)

Used By:

All Modules

__7. ERP Foundation Dependencies__

__Organization Management__

Depends On:

Tenant Management

Identity Core

Used By:

All ERP Modules including ChannelPartner (`principal_company_id`)

Provides:

Company

Branch

Department Context

__Master Data__

Depends On:

Organization

Used By:

Accounting

Inventory

Sales

Purchase

Manufacturing

ChannelPartner (currency, optional BP link)

__Workflow Engine__

Depends On:

Identity

Organization

Used By:

Modules requiring Approval (optional for channel referral accept)

__Document Management__

Depends On:

Tenant

Identity

Used By:

All Modules

__8. Business Module Dependencies__

__Accounting__

Depends On:

Identity

Organization

Master Data

Document Management

Consumed By:

Sales

Purchase

Inventory

Manufacturing

ChannelPartner (settlement postings via events)

Produces:

JournalCreated.v1

__Inventory__

Depends On:

Identity

Organization

Master Data

Document Management

Consumed By:

Sales

Purchase

Manufacturing

ChannelPartner Phase 2 (depot link only)

Produces:

InventoryChanged.v1

__Sales__

Depends On:

Identity

Organization

Master Data

Inventory

Accounting

Produces:

SalesConfirmed.v1

Consumes (events):

ChannelSalesOrderSubmitted / referral accept flows

Does **not** own Channel commission tables.

__Purchase__

Depends On:

Identity

Organization

Master Data

Inventory

Accounting

Produces:

PurchaseCompleted.v1

__Manufacturing__

Depends On:

Identity

Organization

Inventory

Accounting

Produces:

ProductionCompleted.v1

Consumes:

ChannelProductionRequested.v1

__HR__

Depends On:

Identity

Organization

__Project Management__

Depends On:

Identity

Organization

__ChannelPartner (Layer 6)__

Depends On:

- IdentityCore (users, permissions)
- Organization (principal company logical ref)
- Master Data (currency; optional BP)
- Document Management (optional attachments)

Collaborates with (events / service contracts — **no DB dependency**):

- Sales / ProcurementSales — agent SO, referral handoff, catalog/price read contracts
- Manufacturing — production request
- Accounting — commission/payout settlement consumption
- Inventory — Phase 2 depot only

Must **not** depend on:

- PartnerLayer (L3) tables or APIs for operational commissions

Produces:

ChannelLeadReferred.v1

ChannelSalesOrderSubmitted.v1

ChannelProductionRequested.v1

ChannelCommissionEarned.v1

ChannelPayoutIssued.v1

Used By:

Sales, Manufacturing, Accounting (as consumers of events)

Portal UI (channel self-service)

__9. Forbidden Dependencies__

موارد زیر ممنوع هستند:

__Business To Business Direct Database Dependency__

غیرمجاز:

ChannelPartner → Sales.orders FK

Sales → channel_commissions table query

__Database Coupling__

غیرمجاز:

Physical FK across Bounded Contexts

__Circular Dependency__

غیرمجاز:

Sales ↔ ChannelPartner module compile-time cycle; use events/contracts

__Layer mix__

غیرمجاز:

Merging L3 partners with L6 channel_partners schemas

__10. Communication Strategy__

__Query Operations__

API Contract / Service Interface

مثال:

Channel portal:

"کاتالوگ مجاز اصل؟"

→ Principal catalog read service (owner module)

__State Changes__

Domain / Integration Event

مثال:

ChannelSalesOrderSubmitted.v1

        ↓

Sales accepts & owns SO

        ↓

SalesConfirmed.v1

        ↓

Channel commission engine (if rules match)

__11. Development Order__

__Phase 0__ Infrastructure

__Phase 1__ SaaS Core (L1–L4)

__Phase 2__ ERP Foundation (L5)

__Phase 3__ Business Modules

Historical order kept; **ChannelPartner** slots after Identity + Organization are stable and can proceed in parallel with Sales/Manufacturing API contracts:

1. Accounting (financial backbone)
2. Inventory
3. Sales / Purchase
4. Manufacturing
5. **ChannelPartner Phase 1** (agreement, capabilities, commission, referral/agent handoff)
6. HR / Project as needed
7. ChannelPartner Phase 2 (depot, margin, self-invoice)

__12. Future Evolution Path__

Modular Monolith → SOA → Microservices without redesign of ownership boundaries.

__13. Final Dependency Statement__

Platform

    ↓

Core

    ↓

Foundation

    ↓

Business Modules (including ChannelPartner)

    ↓

Extensions

هیچ توسعه‌ای خارج از این مسیر مجاز نیست.
