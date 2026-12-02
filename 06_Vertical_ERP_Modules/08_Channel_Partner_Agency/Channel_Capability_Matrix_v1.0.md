# Channel Partner Capability Matrix v1.0

- **Version:** 1.0
- **Last Updated:** 2026-12-02
- **Parent:** ADD_Channel_Partner_Architecture_v1.0
- **Status:** Approved (Phase 1 baseline)

---

## 1. Purpose

List all capabilities that may be toggled on a **Channel Agreement**.  
Partner type labels (agent, dealer, …) are **derived views**, not primary storage.

---

## 2. Capability Catalog

| Code | Description | Phase | Depends on |
|------|-------------|-------|------------|
| `can_own_leads` | Create/own leads in CRM scope | P1 | — |
| `can_refer_to_principal` | Hand off lead/opportunity to principal company | P1 | `can_own_leads` optional |
| `can_create_sales_order_for_principal` | Create SO attributed to principal (agent model) | P1 | principal_company |
| `can_request_production_on_principal` | Request production order on principal manufacturing | P1 | principal_company |
| `commission_enabled` | Earn commission via rules | P1 | agreement rules |
| `can_view_commission_statements` | See own commissions and payouts | P1 | commission_enabled |
| `can_view_balance_with_principal` | See open balance vs principal | P1 | — |
| `can_hold_stock` | Operate depot / partner warehouse | P2 | Inventory integration |
| `can_receive_from_principal` | Goods receipt from principal | P2 | `can_hold_stock` |
| `can_distribute_stock` | Dispatch from own depot | P2 | `can_hold_stock` |
| `margin_trade_enabled` | Buy from principal and resell | P2 | — |
| `can_sell_retail` | Sell retail to end customers in own name | P2 | `can_invoice_end_customer` |
| `can_sell_wholesale` | Sell wholesale in own name | P2 | `can_invoice_end_customer` |
| `can_invoice_end_customer` | Issue sales invoice as seller | P2 | Sales/AR boundary |
| `can_manage_own_sales_docs` | CRUD own operational sales docs in portal | P2 | invoice capability |
| `can_manage_own_purchase_from_principal` | See/manage purchase docs from principal | P2 | margin_trade |
| `territory_enforced` | Restrict by geo/product territory | P2 | territory data |
| `deal_registration_required` | Must register deal before protection | P2 | Marketing |

---

## 3. Typical Profiles (examples only)

| Profile | Enabled capabilities (illustrative) |
|---------|-------------------------------------|
| Marketing percent-only | `can_own_leads`, `can_refer_to_principal`, `commission_enabled`, statement views |
| Commission agent | above + `can_create_sales_order_for_principal` and/or `can_request_production_on_principal` |
| Depot distributor (later) | agent/marketing set + `can_hold_stock`, receive/distribute, optionally margin |
| Independent dealer (later) | `margin_trade_enabled`, retail/wholesale, `can_invoice_end_customer`, own docs |

A single partner can move from row 1 → 2 → 3 over time by agreement change.

---

## 4. Revenue Interaction Rules

| Situation | Commission engine | Margin engine |
|-----------|-------------------|---------------|
| Lead referred; principal closes | Yes (if rule matches) | No |
| SO in principal’s name via agent | Yes | No |
| Partner buys and resells | Optional (e.g. override) | Yes |
| Same SKU, different channels | Rules keyed by product/channel/agreement | Rules keyed by price list / cost |

---

## 5. Financial Self-Service Scope

**Allowed (when flags on):** own invoices, own receipts from principal, commission register, payout status, partner–principal balance.  

**Not allowed:** principal full GL, payroll, other companies’ data, unrestricted holding admin.

---

## 6. Implementation Note

Store capabilities as structured columns or JSONB on `channel_agreements` **with explicit allow-list in application layer**.  
Unknown capability codes must be rejected.  
Capability changes after activation require agreement versioning or audited amendment record.

**Status: Approved — 2026-12-02**
