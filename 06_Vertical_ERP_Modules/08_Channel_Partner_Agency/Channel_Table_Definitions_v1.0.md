# Channel Partner Table Definitions v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Parent:** ADD_Channel_Partner_Architecture_v1.0
- **Status:** Draft for implementation (logical model; DDL in migrations)
- **Owner module:** `ChannelPartner` (Layer 6)
- **DB:** tenant ERP DB (`hamareh_erp_tenants` logical ownership)

Naming: English, snake_case, soft delete + audit + `row_version` per project laws.  
All operational tables: `tenant_id` required. No physical FK to other modules.

---

## 1. channel_partners

Identity of the external channel party.

| Column | Notes |
|--------|--------|
| channel_partner_id | PK UUID |
| tenant_id | required |
| code | unique per tenant (soft-delete aware) |
| name | |
| ownership_type | 1 individual / 2 organization |
| status | active/inactive |
| phone, email, address | optional contact defaults |
| business_partner_id | optional logical ref to MasterData BP |
| created_at/by, updated_at/by, deleted_at/by, row_version | |

---

## 2. channel_partner_users

| Column | Notes |
|--------|--------|
| channel_partner_user_id | PK |
| channel_partner_id | |
| user_id | logical → Identity |
| is_primary | |
| status | |
| audit + soft delete + row_version | |

Unique (channel_partner_id, user_id) where not deleted.

---

## 3. channel_agreements

| Column | Notes |
|--------|--------|
| agreement_id | PK |
| channel_partner_id | |
| principal_company_id | logical → Organization Company |
| agreement_number | unique per tenant |
| start_date, end_date | |
| payment_cycle | enum/smallint |
| commission_earning_event | e.g. order_accepted / invoice / payment |
| status | |
| description | |
| **capability flags** | see Capability Matrix (columns or validated JSONB) |
| version / supersedes_agreement_id | optional versioning |
| audit + soft delete + row_version | |

---

## 4. channel_commission_rules

| Column | Notes |
|--------|--------|
| commission_rule_id | PK |
| agreement_id | |
| revenue_type | product class / all / etc. |
| commission_type | 1 percent / 2 fixed |
| commission_value | numeric(20,4) |
| calculation_basis | |
| minimum_amount, maximum_amount | optional |
| effective_from, effective_to | |
| status | |
| audit + soft delete + row_version | |

---

## 5. channel_commissions

| Column | Notes |
|--------|--------|
| commission_id | PK |
| channel_partner_id | |
| agreement_id | |
| commission_rule_id | optional |
| tenant_id | |
| source_type | sales_order / invoice / production / manual |
| source_id | logical UUID |
| principal_company_id | logical |
| base_amount | |
| commission_type_snapshot, commission_value_snapshot | |
| commission_amount | |
| currency_id | logical |
| exchange_rate | |
| status | calculated / approved / paid / charged_back |
| calculated_at, paid_at | |
| audit + soft delete + row_version | |

---

## 6. channel_payouts

| Column | Notes |
|--------|--------|
| payout_id | PK |
| channel_partner_id | |
| payout_number | |
| total_amount | |
| currency_id | |
| bank_account_id | logical → channel partner bank |
| payout_date | |
| payment_reference | |
| status | |
| description | |
| audit + soft delete + row_version | |

---

## 7. Supporting

- `channel_partner_bank_accounts`  
- `channel_partner_contacts`  
- `channel_partner_documents`  
- `channel_partner_activity_logs` (append-only recommended)

Mirror PartnerLayer support pattern; keep names under `channel_*`.

---

## 8. Out of scope for this module’s tables

- `erp_companies` / branches (Organization)  
- `partners` Layer 3  
- sales_orders, stock_moves (owned elsewhere; logical links only)

---

## 9. Events (planned)

- `ChannelPartnerCreated.v1`  
- `ChannelAgreementActivated.v1`  
- `ChannelCommissionCalculated.v1`  
- `ChannelPayoutCompleted.v1`  

Consumers: Accounting (optional), notification, reporting.

**Status: Logical model approved — physical DDL in implementation migrations.**
