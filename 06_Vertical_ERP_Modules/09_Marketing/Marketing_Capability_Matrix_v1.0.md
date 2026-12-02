# Marketing Capability Matrix v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Status:** Approved baseline
- **Related:** ADD_Marketing_Architecture_v1.0.md

---

## 1. Phase legend

| Phase | Intent |
|-------|--------|
| **P1** | Must ship for Channel handoff + internal lead ops |
| **P2** | Operational marketing without full automation cloud |
| **P3** | Automation / messengers / advanced analytics |
| **Out** | Explicitly not in Marketing module (other owner or never) |

---

## 2. Feature matrix

| Capability | P1 | P2 | P3 | Notes |
|------------|----|----|----|-------|
| Lead CRUD + soft delete | ✓ | | | tenant_id, audit |
| Pipeline stages (tenant configurable) | ✓ | | | default set shipped |
| Lead status / stage transitions | ✓ | | | |
| Owner user assignment | ✓ | | | |
| Owner company (org scope) | ✓ | | | Holding-aware |
| Owner channel partner (logical) | ✓ | | | requires Channel capability |
| Lead source catalog | ✓ | | | |
| Simple campaign entity + link to lead | ✓ | | | attribution |
| Activities (call, meeting, note) | ✓ | | | |
| Manual message activity type | ✓ | | | no gateway yet |
| Handoff to Sales (event + status) | ✓ | | | SO owned by Sales |
| Handoff production request (event) | ✓ | | | MO owned by Manufacturing |
| Refer to principal (with Channel) | ✓ | | | |
| Permissions `marketing.*` | ✓ | | | |
| List filters, search, paging | ✓ | | | |
| Opportunity / deal object | ○ | ✓ | | optional early if needed |
| UTM fields on lead | | ✓ | | |
| Campaign budget / basic ROI fields | | ✓ | | revenue via Sales events |
| Simple lead score (rules) | | ✓ | | |
| SMS outbound via gateway | | ✓ | | tenant credentials |
| Message log linked to lead | | ✓ | | |
| Email template single/transactional | | ○ | ✓ | |
| Bulk email campaigns | | | ✓ | or external |
| WhatsApp Business templates | | | ✓ | official API only |
| Telegram bot channel | | | ✓ | |
| Multi-step journeys | | | ✓ | |
| Web forms / landing capture | | ○ | ✓ | |
| Predictive AI scoring | | | ○ | later |
| Unified omnichannel Inbox | Out | Out | Prefer **Communication** module | |
| Sales Order / Invoice ownership | Out | | | ProcurementSales |
| Commission calculation | Out | | | ChannelPartner |

Legend: ✓ in phase · ○ optional in phase · blank = later/not this phase

---

## 3. Benchmark snapshot (why this cut)

| Vendor class | Typical strength | Taken into Hamareh |
|--------------|------------------|--------------------|
| HubSpot / Marketing Cloud | Journeys, content, bulk email | P3 only / external |
| Odoo CRM | Lead, pipeline, activity, light campaign | **P1–P2 core** |
| Dynamics Sales | Lead–opportunity–order alignment | **Handoff model** |
| Sepidar | Sales docs, weak CRM | Avoid gap: we add real Lead |
| Rahkaran/Sarv | Lead, campaign, SMS | Align P1–P2; SMS in P2 |

---

## 4. Channel interaction capabilities (consumed flags)

Marketing enforces/reads (does not own) Channel agreement flags:

- `can_own_leads`
- `can_refer_to_principal`

Internal company users do not need those flags.

---

## 5. Acceptance for Phase 1

Phase 1 is complete when:

1. Lead can be created by company user and by channel user (when allowed).
2. Stage and activity work with soft-delete and tenant isolation.
3. Lead can be marked referred / queued for Sales / production request via events.
4. Campaign and source support basic reporting dimensions.
5. Automated tests cover isolation, permission, and handoff event emission.

**Status: Locked with ADD v1.0 — 2026-12-02**
