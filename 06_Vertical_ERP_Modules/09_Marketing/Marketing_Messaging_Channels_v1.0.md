# Marketing Messaging Channels v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Status:** Approved product stance
- **Related:** ADD_Marketing_Architecture_v1.0.md, Marketing_Capability_Matrix_v1.0.md

---

## 1. Question answered

Do marketing/CRM systems integrate messengers and focus on message management?  
**Yes.** Depth varies:

| Class | Behavior |
|-------|----------|
| Agency / inbox tools (GoHighLevel, ManyChat, Intercom) | Unified inbox, bots, WhatsApp/Telegram/IG |
| CRM suites (HubSpot, Salesforce, Dynamics) | Conversations on contact + WhatsApp/SMS connectors |
| ERP CRM (Odoo, NetSuite) | Activities + optional WhatsApp/SMS apps |
| Iran stack | Strong SMS; WhatsApp/Telegram less standardized |

---

## 2. Feasibility for Hamareh

**Technically yes**, subject to platform rules:

| Channel | Mechanism | Notes |
|---------|-----------|-------|
| SMS | Local gateway APIs | Lowest risk for Iran; Phase 2 |
| WhatsApp | WhatsApp Business API via Meta BSP | Template messages; no unofficial APIs |
| Telegram | Bot API | Practical for notifications & simple chat |
| Instagram / Messenger | Meta Graph API | Higher compliance overhead |
| Email | SMTP/API provider | Transactional vs marketing bulk |

**Must:**

- Per-tenant credentials (secrets store)
- Consent / opt-out records
- Soft-delete and audit on stored message content
- No cross-tenant data bleed

---

## 3. Product levels (locked)

| Level | Scope | Module home | Phase |
|-------|--------|-------------|-------|
| **A** Manual log | Activity type `message` on lead | Marketing | P1 |
| **B** Outbound SMS + log | Send + store on lead | Marketing | P2 |
| **C** Template WhatsApp / Telegram notify | Official APIs | Marketing or Communication | P3 |
| **D** Unified multi-channel Inbox | Queue, assign agents, SLA | **Communication** (preferred) | P3+ |

Level D is **not** required to call Marketing “complete.”

---

## 4. Architecture rules

1. Marketing owns **Lead timeline** (activities).  
2. Provider webhooks write into activities or into Communication threads that reference `lead_id`.  
3. Bulk marketing sends are optional later; transactional follow-ups first.  
4. Channel partner users only see messages for their leads.  
5. Forbidden: scraping personal WhatsApp, unofficial multi-device hacks, shared platform numbers across tenants without isolation.

---

## 5. Implementation notes (future)

- Abstract `MessagingGateway` interface (SMS first).  
- Store provider message id in `mkt_lead_activities.meta`.  
- Rate limits and template catalogs per tenant.  
- Feature-flag messaging packs.

**Status: Locked stance — 2026-12-02**
