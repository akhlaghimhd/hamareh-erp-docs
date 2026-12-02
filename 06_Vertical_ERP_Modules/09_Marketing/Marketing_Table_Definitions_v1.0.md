# Marketing Table Definitions v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Status:** Draft for implementation (Phase 1 physical design)
- **Owner module:** Marketing (`App\Modules\Marketing`)
- **DB:** tenant operational DB (`hamareh_erp_tenants` logical)

---

## 1. Naming & standards

- Snake_case, English names, plural tables
- PK: `{entity}_id` UUID
- Required on operational tables: `tenant_id`, `created_at`, `updated_at`, `deleted_at`, `created_by`, `updated_by`, `deleted_by`, `row_version`
- No physical FK to other modules; logical UUID only
- Soft delete only

Prefix suggestion: `mkt_`

---

## 2. Phase 1 tables

### 2.1 `mkt_lead_sources`

| Column | Type | Notes |
|--------|------|-------|
| lead_source_id | UUID PK | |
| tenant_id | UUID | |
| code | varchar | unique per tenant |
| name | varchar | |
| is_active | boolean | |
| audit + row_version | | |

### 2.2 `mkt_pipeline_stages`

| Column | Type | Notes |
|--------|------|-------|
| pipeline_stage_id | UUID PK | |
| tenant_id | UUID | |
| code | varchar | |
| name | varchar | |
| sort_order | int | |
| is_won | boolean | default false |
| is_lost | boolean | default false |
| is_active | boolean | |
| audit + row_version | | |

### 2.3 `mkt_campaigns`

| Column | Type | Notes |
|--------|------|-------|
| campaign_id | UUID PK | |
| tenant_id | UUID | |
| company_id | UUID | logical → Organization |
| name | varchar | |
| code | varchar nullable | |
| starts_on | date nullable | |
| ends_on | date nullable | |
| budget_amount | numeric(20,4) nullable | P2 use |
| currency_id | UUID nullable | logical |
| status | varchar | draft/active/closed |
| notes | text nullable | |
| audit + row_version | | |

### 2.4 `mkt_leads`

| Column | Type | Notes |
|--------|------|-------|
| lead_id | UUID PK | |
| tenant_id | UUID | |
| company_id | UUID | principal/internal context |
| owner_user_id | UUID nullable | Identity |
| owner_channel_partner_id | UUID nullable | ChannelPartner logical |
| pipeline_stage_id | UUID | |
| lead_source_id | UUID nullable | |
| campaign_id | UUID nullable | |
| title | varchar nullable | |
| contact_name | varchar | |
| organization_name | varchar nullable | |
| email | varchar nullable | |
| phone | varchar nullable | |
| mobile | varchar nullable | |
| status | varchar | open/qualified/referred/converted/lost/... |
| priority | varchar nullable | |
| expected_value | numeric(20,4) nullable | |
| currency_id | UUID nullable | |
| product_interest_notes | text nullable | |
| utm_source | varchar nullable | P2 |
| utm_medium | varchar nullable | P2 |
| utm_campaign | varchar nullable | P2 |
| score | int nullable | P2 |
| referred_at | timestamptz nullable | |
| converted_at | timestamptz nullable | |
| lost_reason | text nullable | |
| external_refs | jsonb nullable | future integrations |
| audit + row_version | | |

Indexes: tenant+company, tenant+owner_user, tenant+owner_channel, tenant+stage, tenant+status, tenant+campaign.

### 2.5 `mkt_lead_activities`

| Column | Type | Notes |
|--------|------|-------|
| lead_activity_id | UUID PK | |
| tenant_id | UUID | |
| lead_id | UUID | same BC — physical FK allowed |
| activity_type | varchar | call/meeting/note/message/sms/... |
| subject | varchar nullable | |
| body | text nullable | |
| direction | varchar nullable | inbound/outbound |
| channel | varchar nullable | manual/sms/whatsapp/telegram/email |
| occurred_at | timestamptz | |
| performed_by_user_id | UUID nullable | |
| meta | jsonb nullable | provider message ids later |
| audit + row_version | | |

### 2.6 `mkt_lead_handoffs` (optional but recommended)

Tracks handoff attempts without owning target documents.

| Column | Type | Notes |
|--------|------|-------|
| lead_handoff_id | UUID PK | |
| tenant_id | UUID | |
| lead_id | UUID | |
| handoff_type | varchar | sales_order / production_request / refer_principal |
| target_module | varchar | |
| target_document_id | UUID nullable | filled when consumer confirms |
| status | varchar | requested/accepted/rejected/cancelled |
| requested_at | timestamptz | |
| resolved_at | timestamptz nullable | |
| payload | jsonb nullable | snapshot of request |
| audit + row_version | | |

---

## 3. Phase 2 additions (design only)

- `mkt_lead_score_rules`
- SMS provider config: prefer tenant settings store / secrets vault — **not** hardcoded in module
- Expand `mkt_lead_activities.meta` for gateway ids

## 4. Phase 3 / Communication

- Channel connection accounts, conversation threads: prefer **Communication** module tables if Inbox is built
- Marketing keeps Lead linkage via logical `lead_id`

---

## 5. RLS / scopes

- ENABLE + FORCE RLS on all `mkt_*` with `tenant_id`
- Application global scopes mandatory
- Channel portal queries must filter `owner_channel_partner_id`

**Status: Ready for migration design on develop — 2026-12-02**
