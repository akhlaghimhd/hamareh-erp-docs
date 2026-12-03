# Marketing Capability Catalog and Wave Plan v1.0

- **Status:** Accepted (documentation lock 2026-12-03)
- **Parent:** ADD Marketing v1.0, Boundary v2.3, ADR-MD-001
- **Code module:** `App\Modules\Marketing`

---

## Capability index

| ID | Name | Wave |
|----|------|------|
| MKT-A | Lead CRUD + stages + sources | W0 |
| MKT-B | Activities | W0 |
| MKT-C | Ownership (user / company / channel) | W0 |
| MKT-D | Campaign light + attribution | W1 |
| MKT-E | Handoff events to Sales / MFG / Principal | W1 |
| MKT-F | Product interest on Lead (variant/category) | W1 |
| MKT-G | Opportunity (optional) | W2 |
| MKT-H | SMS / scoring | W2–P2 |
| MKT-I | Automation messengers | P3 / Communication module |

---

## MKT-W0 — CRM core

### Database
- [ ] lead_sources, pipeline_stages, leads, lead_activities
- [ ] owner_user_id, company_id, owner_channel_partner_id (logical)
- [ ] RLS, soft delete, row_version

### Backend
- [ ] LeadService, StageService, ActivityService
- [ ] Permissions `marketing.lead.*`, `marketing.stage.manage`
- [ ] Channel user visibility filter by owner_channel_partner_id
- [ ] Tests `#[Test]`

### Exit W0
Create/assign/move stage/add activity; channel user sees only own leads.

---

## MKT-W1 — Handoff + product link

- [ ] Optional `product_variant_id` / `product_category_id` on Lead (logical ProductCatalog)
- [ ] Campaign entity + lead.campaign_id
- [ ] Events: LeadQualifiedForSales, LeadConvertedToSalesOrderRequest, LeadProductionRequested, LeadReferredToPrincipal
- [ ] API for Channel to create lead when can_own_leads

### Exit W1
Qualified lead emits event consumed by Sales stub; product interest stored.

---

## Permissions

```
marketing.lead.view|create|update|assign|convert
marketing.activity.manage
marketing.campaign.manage
marketing.stage.manage
```

## Dependencies

Organization Hard · Identity Hard · ChannelPartner Soft · ProductCatalog Soft · Sales Soft · Manufacturing Soft

## Non-goals W0–W1

Full Marketing Cloud, unified Inbox, owning SO/MO/commission.
