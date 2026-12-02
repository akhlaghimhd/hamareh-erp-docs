# Channel Partner ↔ Principal Interaction Rules v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Parent:** ADD_Channel_Partner_Architecture_v1.0
- **Related:** Channel_Capability_Matrix_v1.0
- **Status:** Approved (Phase 1 baseline)
- **Code module (planned):** `App\Modules\ChannelPartner`

---

## 1. Purpose

Define **what a Channel Partner may see and do** relative to the **Principal Company**, and what remains owned by Sales, Inventory, Manufacturing, and Accounting.

Capabilities on the agreement gate every action. If a flag is off, the API must deny (not only hide UI).

---

## 2. Roles

| Role | Meaning |
|------|--------|
| **Principal** | Organization Company that owns product, execution, and (in agent model) the end-customer commercial relationship |
| **Channel Partner** | External contractual party; not a Branch; not Layer 3 SaaS partner |
| **Channel user** | Identity user linked via `channel_partner_users`; permissions `channel.*` |
| **Principal staff** | Tenant users with normal Org + Scope access |

---

## 3. Visibility (what channel may see)

All reads are **scoped to the active agreement’s principal** and enabled capabilities.

| Resource | Phase 1 | Phase 2 | Rule |
|----------|---------|---------|------|
| Product catalog (principal) | **Yes** (list of sellable/referable items allowed for this agreement) | Yes | Via catalog/price-list service of owner module; not raw unrestricted product table |
| Allowed price list / price band | **Yes** (read) | Yes | Only lists assigned to agreement or principal policy |
| Principal stock quantity | **No** (default) | Optional if policy allows limited ATP view | Never full warehouse ops UI |
| Own leads / opportunities | If `can_own_leads` | Same | Owner = channel partner id |
| Principal’s other leads | **No** | No | |
| Sales orders created for principal by this channel | **Yes** (own-attributed) | Yes | Filter by channel_partner_id logical ref |
| All principal SOs | **No** | No | |
| Production requests submitted by this channel | **Yes** | Yes | |
| Commission + payout + balance with principal | If statement flags | Same | ChannelPartner owns these entities |
| Principal full GL / payroll / HR | **No** | No | |
| End-customer master (agent model) | Limited: customers touched by this channel’s deals | Same | Customer master remains Sales/MasterData owner; channel sees projection |
| Own sales invoices (reseller) | — | If `can_invoice_end_customer` | |

### 3.1 Catalog access contract (Phase 1)

- Channel calls a **Principal Catalog read API** (owned by product/sales master owner, not ChannelPartner tables).
- Filter: products/services marked channel-sellable **and** allowed on this agreement (all, category list, or SKU list).
- Prices: only published channel price list or min/max band; no cost/COGS unless a future capability explicitly allows.

---

## 4. Actions (what channel may do)

| Action | Capability | Owner of resulting document | Phase |
|--------|------------|----------------------------|-------|
| Create/update own lead | `can_own_leads` | Marketing (future) / interim boundary | P1 |
| Refer lead to principal | `can_refer_to_principal` | Lead stays channel-owned until accept; after accept principal may own opportunity | P1 |
| Create SO **for principal** (agent) | `can_create_sales_order_for_principal` | **ProcurementSales** owns SO; stores `channel_partner_id` + `agreement_id` logical refs | P1 |
| Request production on principal | `can_request_production_on_principal` | **Manufacturing** owns production order; logical refs to channel | P1 |
| Accept/reject on principal side | Principal staff permissions | Sales / Manufacturing | P1 |
| Issue invoice to end customer in own name | `can_invoice_end_customer` | Sales/AR boundary under partner-as-seller model | P2 |
| Hold stock / receive from principal / distribute | depot flags | **Inventory** owns stock; warehouse linked by logical ref to channel partner | P2 |
| Margin buy from principal | `margin_trade_enabled` | Purchase/Sales docs as designed in P2 | P2 |

### 4.1 Handoff rules (Phase 1)

1. **Refer:** Channel submits referral → principal queue (user or rule) → accept/reject → on accept, principal continues SO/production; commissionable event per agreement.
2. **Agent SO:** Channel creates draft SO in principal’s name → principal confirmation policy (auto or manual) → standard Sales flow.
3. **Production request:** Channel creates request payload (product, qty, dates) → Manufacturing validates → production order or reject reason.
4. Channel **cannot** post principal GL, change org structure, or grant Identity roles outside channel portal roles.

---

## 5. Ownership after handoff

| Model | End customer | Invoice to customer | Inventory | Commission |
|-------|--------------|---------------------|-----------|------------|
| Referral / Agent (P1) | Principal (BP under principal) | Principal | Principal | Yes if rules match |
| Reseller / Dealer (P2) | Partner as seller | Partner | Partner depot if enabled | Optional override |

**House accounts:** principal may mark customers/SKU as non-commissionable; channel commission engine must respect exclusions.

---

## 6. Holding / multi-company

- Agreement always has exactly one `principal_company_id`.
- Channel does not become a child in Organization tree.
- Principal staff access still follows Identity Scope (ADR-ID-ORG-003+).
- One channel partner may have **multiple agreements** with different companies in the same tenant (separate capability sets).

---

## 7. API / event sketch (non-normative names)

**Reads (channel portal):**

- `GET channel/catalog` (proxied/filtered principal catalog)
- `GET channel/price-lists`
- `GET channel/leads`, `POST channel/leads`
- `POST channel/referrals`
- `POST channel/sales-orders-for-principal`
- `POST channel/production-requests`
- `GET channel/commissions`, `GET channel/payouts`, `GET channel/balance`

**Events (examples):**

- `ChannelLeadReferred.v1`
- `ChannelSalesOrderSubmitted.v1`
- `ChannelProductionRequested.v1`
- `ChannelCommissionEarned.v1`
- `ChannelPayoutIssued.v1`

Consumers: Sales, Manufacturing, ChannelPartner commission service, Accounting (settlement only).

---

## 8. Explicit non-goals

- Channel user ≠ Delegated Admin of subsidiary
- No shared tables with Layer 3 `partners` / `partner_commissions`
- No physical FK to Sales/Inventory/Org tables
- No silent visibility of full principal operational data

---

## 9. Locked decisions (2026-12-02)

1. Catalog and price visibility for channel is **filtered read** via owner-module contracts, gated by agreement.
2. Phase 1 default: **no** full stock visibility.
3. Agent SO and production request create documents **owned by Sales/Manufacturing**, with logical channel attribution.
4. Financial self-service = channel’s own commission/payout/balance (and P2 own sales docs), never principal ledger.

**Status: Approved for documentation baseline.**
