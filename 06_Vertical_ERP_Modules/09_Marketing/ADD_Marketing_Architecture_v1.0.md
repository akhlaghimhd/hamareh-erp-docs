# ADD: Marketing Architecture v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Category:** Vertical ERP Modules (Layer 6)
- **Status:** Approved (product baseline for phased implementation)
- **Code module (planned):** `App\Modules\Marketing`
- **Project:** HamarehERP SaaS Platform

---

## 1. Purpose

Define the tenant-scoped **Marketing / CRM lead domain** that owns leads, simple pipeline stages, activities, campaign attribution, and handoff to Sales / Manufacturing / Channel flows.

This module is **ERP-centric CRM**, not a full standalone Marketing Cloud.

---

## 2. Positioning vs Market Patterns

| Pattern | Examples | Fit for Hamareh |
|---------|----------|-----------------|
| Marketing Automation pure | HubSpot Marketing Hub, Salesforce Marketing Cloud | Strong digital journeys; weak native ERP SO/MO — **not Phase 1 target** |
| CRM + light marketing inside ERP | Odoo CRM/Marketing, Dynamics Sales, NetSuite CRM | **Primary reference** |
| Domestic Iran ERP | Sepidar (sales ops), Rahkaran/Aiand + SarvCRM | Lead→deal often split; we keep lead ownership in Marketing |

**Decision:** Build Odoo/Dynamics-style lead-to-handoff first; defer heavy email journeys and omnichannel inbox.

---

## 3. Non-Goals / Boundaries

| Concern | Owner | Marketing must not |
|---------|-------|--------------------|
| Sales Order, commercial invoice | ProcurementSales | Own SO tables |
| Production order | Manufacturing | Own MO tables |
| Channel agreement / commission | ChannelPartner | Own commission engine |
| Organization Branch | Organization | Treat agency as branch |
| Full omnichannel helpdesk inbox | Future Communication module (optional) | Absorb as Phase 1 core |
| Platform SaaS affiliate | PartnerLayer L3 | Share schema |

**Lead ownership rule:** Marketing is System of Record for Lead and Opportunity (when used). Channel may *create/own* leads under capability; rows still live in Marketing tables with `owner_channel_partner_id` logical ref.

---

## 4. Core Domain Model

### 4.1 Aggregates (Phase 1)

1. **Lead** — person/org interest; status; source; owner (user + company and/or channel partner)
2. **Pipeline Stage** — configurable per tenant (or default set)
3. **Activity** — call, meeting, note, manual message log
4. **Campaign** — light container for attribution (name, dates, budget optional)
5. **Lead Source** — catalog (web, exhibition, channel, referral, ad, other)

### 4.2 Opportunity (Phase 1 optional / Phase 2 recommended)

Qualified deal with value/probability; conversion target remains Sales quotation/order.

### 4.3 Handoff

```
Lead (Marketing)
  → qualify / stage progress
  → handoff by product & channel capability:
       Sales Order path (ProcurementSales)
       Production request (Manufacturing)
       Refer to principal (Channel rules + Marketing status)
  → events notify consumers; Marketing keeps history
```

---

## 5. Capability Phases (see Capability Matrix)

| Phase | Name | Scope |
|-------|------|--------|
| **P1** | ERP CRM core | Lead, stages, activities, ownership (company/channel), source, simple campaign, handoff events, permissions |
| **P2** | Operational marketing | Campaign ROI fields, UTM, simple scoring, SMS outbound + message log on lead, templates |
| **P3** | Automation & channels | Email bulk, WhatsApp Business templates, Telegram bot, journeys; **or** external tool + webhooks. Full multi-channel Inbox → separate Communication module preferred |

---

## 6. Messaging / Messenger Channels

Documented in `Marketing_Messaging_Channels_v1.0.md`.

**Locked product stance:**

- Feasible and industry-standard (WhatsApp Business API, Telegram Bot, SMS gateways).
- **P1:** no live messenger integration; manual activity types only.
- **P2:** SMS + activity log of messages on Lead.
- **P3 / separate module:** WhatsApp/Telegram + optional unified Inbox (not required inside Marketing core).

Compliance: consent, opt-out, tenant-owned credentials, no hardcoded secrets.

---

## 7. Access Control

- Permissions under `marketing.*` (view, create, update, assign, convert, campaign.manage).
- Scope: company / org scope for internal users (Holding rules unchanged).
- Channel users: only leads where `owner_channel_partner_id` matches their partner (and agreement `can_own_leads`).
- Principal staff may see referred leads per policy.

---

## 8. Bounded Context Ownership

| Entity | Owner |
|--------|--------|
| Lead, Stage, Activity, Campaign, LeadSource, (Opportunity) | **Marketing** |
| Channel partner, agreement, commission | ChannelPartner |
| Sales Order | ProcurementSales |
| Production Order | Manufacturing |
| User / Role / Permission | IdentityCore |
| Company | Organization |

Communication: logical UUID + domain/integration events only.

---

## 9. Events (illustrative)

- `LeadCreated.v1`
- `LeadAssigned.v1`
- `LeadStageChanged.v1`
- `LeadReferredToPrincipal.v1`
- `LeadQualifiedForSales.v1`
- `LeadConvertedToSalesOrderRequest.v1`
- `LeadProductionRequested.v1`
- `CampaignCreated.v1`

ChannelPartner may emit referral intents; Marketing remains SoR for lead state transitions that it owns.

---

## 10. Relation to Channel Partner

- Channel docs already assume Marketing owns leads long-term.
- Capabilities `can_own_leads` / `can_refer_to_principal` are enforced using Marketing APIs + Channel agreement flags.
- Commission still owned by ChannelPartner on commercial events after Sales/Manufacturing execution.

---

## 11. Documentation & Code Paths

| Item | Path |
|------|------|
| This ADD | `06_Vertical_ERP_Modules/09_Marketing/` |
| Capability matrix | `Marketing_Capability_Matrix_v1.0.md` |
| Table definitions | `Marketing_Table_Definitions_v1.0.md` |
| Messaging channels | `Marketing_Messaging_Channels_v1.0.md` |
| Code (planned) | `app/Modules/Marketing` |

---

## 12. Locked Decisions (2026-12-02)

1. Marketing is **Layer 6** bounded context; code module `Marketing`.  
2. Marketing is **SoR for Lead** (and Opportunity when introduced).  
3. Phase model **P1 core / P2 operational / P3 automation**.  
4. Messenger integration is **allowed** but staged; full Inbox is not Phase 1 Marketing.  
5. No physical FK to Sales/Channel/Manufacturing tables.  
6. Benchmark: ERP CRM (Odoo/Dynamics-like), not Salesforce Marketing Cloud clone.

**Status: Approved documentation baseline — implementation follows this ADD and matrices.**
