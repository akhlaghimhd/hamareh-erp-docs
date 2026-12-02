# ERP SaaS Module Boundary Definition v2.0

- **Version:** 2.2
- **Last Updated:** 2026-12-02
- **Category:** System Blueprint & Roadmaps
- **Status:** Approved
- **Source:** HamarehERP Architecture Documentation
- **Amendment:** ChannelPartner (2026-12-02); Marketing Lead SoR (2026-12-02)

---

__ERP SaaS Module Boundary Definition__

__Version 2.2__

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

__3. SaaS Platform Modules__

__3.1 Tenant Management__ — Tenant entities; no change.

__3.2 Subscription & Billing__ — Plan, Subscription, platform Invoice; no change.

__3.3 Payment Gateway__ — no change.

__3.4 Partner Layer (Layer 3 — SaaS platform only)__

شرکای فروش **پلتفرم هماره**. Must not own tenant operational agency or product leads.

See Layer 6 ChannelPartner and Marketing.

__4. Identity & Security Core__

User, Role, Permission, Scope.  
Channel uses `channel.*`; Marketing uses `marketing.*`.

__5. ERP Foundation Modules__

Organization, Master Data, Workflow, Document Management — unchanged rules.  
Channel Partner is not Branch. Marketing does not own Company.

__6. ERP Business Modules__

__6.1 Accounting__ — GL; consumes settlement/commission events.

__6.2 Inventory__ — stock truth; Phase 2 channel depot link only.

__6.3 Sales (ProcurementSales commercial side)__

Owned: commercial customer profile as designed, Sales Order, commercial docs.  
**Does NOT own Lead/Opportunity as SoR** (Marketing owns). May consume `LeadQualifiedForSales` / convert requests.  
SO may store logical `channel_partner_id`, `lead_id`, `agreement_id`.

__6.4 Purchase__ — unchanged.

__6.5 Manufacturing__ — owns Production Order; consumes production-request events (Channel or Marketing handoff).

__6.6 Human Resource__ — unchanged.

__6.7 Project Management__ — unchanged.

__6.8 Channel Partner (Operational Agency) — Layer 6__

Owned: Channel Partner, users map, agreements, capabilities, commission, payout.  
Does **not** own Lead table (Marketing). May create/own leads via Marketing API when `can_own_leads`.

Docs: `06_Vertical_ERP_Modules/08_Channel_Partner_Agency/`

__6.9 Marketing (CRM Lead domain) — Layer 6__

__Code module (planned):__ `Marketing` / `App\Modules\Marketing`

__Responsibility__

Tenant-scoped **lead and light campaign domain**: lead lifecycle, pipeline stages, activities, campaign attribution, handoff orchestration events to Sales / Manufacturing / principal referral.

__Owned Entities__

- Lead Source, Pipeline Stage, Campaign
- Lead
- Lead Activity
- Lead Handoff (request/status log)
- Opportunity (when introduced)

__Does NOT own__

- Sales Order, Production Order, stock, GL
- Channel agreement / commission
- Unified omnichannel agent Inbox (future Communication module)

__Provides__

- Marketing / Lead API
- Events: LeadCreated, LeadAssigned, LeadStageChanged, LeadReferredToPrincipal, LeadQualifiedForSales, LeadConvertedToSalesOrderRequest, LeadProductionRequested, CampaignCreated

__Depends On (logical)__

- IdentityCore (`marketing.*`)
- Organization (company_id)
- ChannelPartner (optional owner_channel_partner_id + capability checks via contract)
- DocumentManagement (optional)

__Docs__

`06_Vertical_ERP_Modules/09_Marketing/`

__7. Ownership Matrix (selected)__

| Entity | Owner |
|--------|--------|
| Lead / Opportunity | **Marketing** |
| Campaign (marketing) | **Marketing** |
| Channel Partner / Agreement / Commission | ChannelPartner |
| Sales Order | Sales |
| Production Order | Manufacturing |
| Platform Partner (SaaS) | Partner Layer L3 |
| Company / Branch | Organization |

__8. Final Rule__

هیچ Module جدیدی قبل از مشخص شدن مسئولیت، مالک Entity، API، Event، Dependency و Tenant Impact ایجاد نمی‌شود.

**ChannelPartner + Marketing baselines locked 2026-12-02.**
