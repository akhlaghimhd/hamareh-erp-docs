# ADD: Channel Partner (Operational Agency) Architecture v1.0

- **Version:** 1.2
- **Last Updated:** 2026-12-03
- **Category:** Vertical ERP Modules (Layer 6)
- **Status:** Approved (product decisions locked for Phase 1)
- **Code module (planned):** `App\Modules\ChannelPartner`
- **Project:** HamarehERP SaaS Platform
- **Amendments:**
  - Lead SoR → Marketing (`09_Marketing`) — 2026-12-02
  - Product scope → ProductCatalog (ADR-MD-001) — 2026-12-03

---

## 1. Purpose

Define the **tenant-scoped operational channel** (agency / dealer / commission agent) used by ERP customers for marketing and sales of **their** products and services.

This is **not** Layer 3 SaaS PartnerLayer (platform resellers of Hamareh itself).

---

## 2. Non-Goals / Explicit Boundaries

| Concept | Owner | Must not mix |
|---------|-------|--------------|
| SaaS platform affiliate/reseller | `PartnerLayer` (Layer 3) | Tables, APIs, commissions |
| Internal org unit (company, branch) | `Organization` (Layer 5) | Agency is not a Branch |
| Generic customer/supplier master | `MasterData` Business Partner | Channel is role + contract + capabilities |
| **Product / Variant / catalog definition** | **`ProductCatalog`** | Channel never owns product master; Agreement may restrict sellable categories/variants |
| End-customer sales order ownership | `ProcurementSales` | Channel may create/refer; Sales owns SO |
| **Lead / Opportunity SoR** | **`Marketing` (Layer 6)** | Channel may create/own via Marketing API + capabilities |
| Stock movements | `Inventory` | Channel may hold depot only if capability on |
| Platform invoice commission | PartnerLayer | Operational commission on SO/invoice/production events |

**Rule:** Branch = owned internal structure. Channel Partner = external contractual party with configurable capabilities.

---

## 3. Core Model

### 3.1 Three layers

1. **Channel Partner identity** — who they are (person/org), stable over time  
2. **Agreement** — time-bound commercial relationship with a **Principal Company**  
3. **Capabilities on agreement** — what they may do in this period (dynamic)

Changing business model (percent-only → depot + margin) = **new agreement version or capability change**, not a new partner entity.

### 3.2 Principal

Every active agreement references `principal_company_id` (logical UUID → Organization Company).

- Small tenant: usually the single primary company  
- Holding: any operating company in the group that the channel serves  

Channel Partner is **not** inserted into org hierarchy as child company.

### 3.3 Product scope on Agreement

Agreement may optionally restrict which ProductCatalog categories or variants the partner may sell.  
References are logical (`product_category_id` / `product_variant_id`). Channel does not duplicate catalog tables.

### 3.4 Revenue engines (combinable)

| Engine | When |
|--------|------|
| **Commission** (% or fixed, min/max, effective dates) | Marketing-only / agent selling in principal’s name |
| **Margin** (buy from principal → sell to end customer) | Dealer/reseller with independent sell |

Both may be active on the same agreement for different product lines or phases.

### 3.5 Commission earning event (configurable per agreement)

Examples: order accepted | invoice issued | payment received.  
Chargeback rules for returns/unpaid invoices are agreement-level (Phase 1: define fields; full automation can follow).

Pattern reused from PartnerLayer: Agreement → CommissionRule → Commission (snapshot) → Payout — **separate tables**, no shared schema with Layer 3.

---

## 4. Capability Model (see Capability Matrix doc)

Capabilities are boolean (or enum) flags on the **agreement**, not hard-coded partner types.

Minimum set:

- `can_own_leads`
- `can_refer_to_principal`
- `can_create_sales_order_for_principal`
- `can_request_production_on_principal`
- `can_invoice_end_customer`
- `can_hold_stock` / depot
- `can_sell_retail` / `can_sell_wholesale`
- `commission_enabled`
- `margin_trade_enabled`
- financial self-service in partner scope (own invoices, commission statements, balance with principal)

Phase 1 product focus: **Referral + Agent (commission)** with path to enable depot and margin later without redesign.

---

## 5. Bounded Context Ownership

| Entity / concern | Owner module |
|------------------|--------------|
| Channel partner, users map, agreements, rules, commissions, payouts, partner bank/docs/contacts | **ChannelPartner** |
| User, role, permission | IdentityCore |
| Principal company | Organization |
| **Product catalog / variants** | **ProductCatalog** |
| **Lead / opportunity / campaign / activities** | **Marketing** |
| Sales order, customer commercial profile | ProcurementSales |
| Production order | Manufacturing |
| Stock / warehouse for depot | Inventory (warehouse linked to partner by logical ref) |
| GL postings | FinancialAccounting (consumes settlement events) |

Communication: logical UUID references + domain/integration events only. No physical FK across modules.

---

## 6. Access Control

- Channel users = Identity users linked via `channel_partner_users`  
- Permissions under `channel.*` (not `partner.*` of Layer 3)  
- Data visibility limited to own partner + allowed principal context  
- Holding Scope rules still apply for principal-side staff; channel user is not a substitute for Delegated Admin of a subsidiary  
- Lead visibility for channel users enforced in **Marketing** by `owner_channel_partner_id` + agreement flags  

---

## 7. Relation to Marketing / Sales / Manufacturing / ProductCatalog

```
Lead (owner module: Marketing; may be owned by channel user/partner)
  → qualify / register deal
  → route by product (ProductCatalog variant) & capabilities:
       refer to principal | SO for principal | production request on principal | own SO (if reseller)
  → principal accepts & executes
  → commissionable event
  → commission + payout
```

See: `06_Vertical_ERP_Modules/09_Marketing/` for Lead tables.  
See: ProductCatalog docs under Layer 5 for variant identity and fulfillment profiles.

Financial transparency report (deal level): revenue, execution cost (production/contractor), channel share — assembled from events, not one mixed table.

---

## 8. Phasing

| Phase | Scope |
|-------|--------|
| **P1** | Partner + agreement + capabilities + commission engine + payout; referral/agent paths; principal company link; permissions; **uses Marketing Lead API**; product scope optional |
| **P2** | Depot/stock, retail/wholesale margin trade, partner self-billing to end customer, split commission, hard territory |
| **P3** | Advanced deal registration conflict, multi-tier channel tree if required |

---

## 9. Documentation & Code Paths

| Item | Path |
|------|------|
| This ADD | `06_Vertical_ERP_Modules/08_Channel_Partner_Agency/` |
| Capability matrix | `Channel_Capability_Matrix_v1.0.md` |
| Table definitions | `Channel_Table_Definitions_v1.0.md` |
| Interaction rules | `Channel_Principal_Interaction_Rules_v1.0.md` |
| Marketing (Lead SoR) | `06_Vertical_ERP_Modules/09_Marketing/` |
| ProductCatalog | `05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/` |
| Code (planned) | `app/Modules/ChannelPartner` |
| Migrations | tenant DB / Layer 6 naming convention |

---

## 10. Locked Decisions

1. Operational agency is **Layer 6**, not Organization Branch and not Layer 3 PartnerLayer.  
2. Design is **capability-based and agreement-versioned** (dynamic over time).  
3. Commission/payout **pattern** is inspired by PartnerLayer; **data and module are separate**.  
4. Phase 1 prioritizes commission/agent + referral; depot and independent resale are enabled by flags later.  
5. Channel partner may manage **own operational financial documents** within capability scope; not principal’s full ledger.  
6. **Lead SoR is Marketing** (v1.1); Channel does not store parallel lead master.  
7. **Product definition SoR is ProductCatalog** (2026-12-03); Channel only scopes which products an agreement may sell.

**Status: Approved for documentation baseline — implementation follows this ADD.**
