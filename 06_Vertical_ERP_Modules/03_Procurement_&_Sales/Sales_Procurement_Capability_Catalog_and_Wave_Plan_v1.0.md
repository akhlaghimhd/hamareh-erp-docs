# Sales & Procurement Capability Catalog and Wave Plan v1.0

- **Status:** Accepted (documentation lock 2026-12-03)
- **Parent:** ADD-06 v1.1, ADR-MD-001, Boundary v2.3, Ownership Matrix v1.2
- **Code modules (planned):** `App\Modules\Sales` (commercial), `App\Modules\Purchase` (or unified ProcurementSales with clear internal BCs)
- **Purpose:** Implementation checklist without guessing — aligned with ProductCatalog (`product_variant_id`), Marketing (Lead SoR), company_id Holding rules

---

## Capability index

| ID | Name | Wave |
|----|------|------|
| SP-A | Sales Order + lines (variant-based) | W0 |
| SP-B | Quotation | W0 |
| SP-C | Sales Invoice + credit basics | W1 |
| SP-D | Purchase Requisition / PO / Receipt link | W0–W1 |
| SP-E | Purchase Invoice | W1 |
| SP-F | Delivery / Receipt orchestration signals | W1 |
| SP-G | Returns | W2 |
| SP-H | Bundle expansion (OrderManagement) | W2 |
| SP-I | Channel / Lead handoff fields | W1 |
| SP-J | Credit limit check | W1 |
| SP-K | company_id + numbering | W0 |

---

## SP-W0 — Commercial core

### Docs
- [x] ADD-06 aligned with ProductCatalog
- [x] This Capability Catalog
- [ ] Table Definitions v1.1 (replace item_id → product_variant_id; add company_id)

### Database (must)
- [ ] `sal_quotations`, `sal_orders`, `sal_order_lines` with `product_variant_id`, `company_id`, `tenant_id`
- [ ] `pur_requisitions`, `pur_orders`, `pur_order_lines` same rules
- [ ] No Lead/Opportunity tables in Sales
- [ ] Logical refs only: business_partner_id, product_variant_id, channel_partner_id, lead_id, agreement_id
- [ ] RLS + soft delete + row_version

### Backend
- [ ] SalesOrderService draft/confirm/cancel
- [ ] PurchaseOrderService draft/confirm
- [ ] Permission: `sales.order.*`, `purchase.order.*`
- [ ] PHPUnit `#[Test]`

### Exit W0
Create SO/PO with variant lines for one company; list/filter by company_id; tests green.

---

## SP-W1 — Invoice, delivery signals, handoff fields

- [ ] Sales/Purchase invoices + tax fields (tax_invoice_number)
- [ ] Delivery order / purchase receipt headers (or events to Inventory)
- [ ] Optional `lead_id`, `channel_partner_id`, `agreement_id` on SO
- [ ] Credit limit check before confirm/invoice (consume partner credit from MasterData/Sales policy)
- [ ] Events: `SalesOrderConfirmed.v1`, `SalesInvoicePosted.v1`, `PurchaseOrderConfirmed.v1`

### Exit W1
SO → invoice path; PO → receipt signal; channel/lead ids stored when present.

---

## SP-W2 — Returns + Bundle expansion

- [ ] Return orders (sales/purchase)
- [ ] OrderManagement expansion: if variant `is_bundle`, expand via ProductCatalog contract into fulfillment lines
- [ ] Each fulfillment line carries fulfillment_profile for Inventory / Service / License / Subscription

### Exit W2
Hybrid bundle on SO expands; return document posts.

---

## Explicit non-goals

- Owning product master or stock balances
- Owning Lead pipeline (Marketing)
- Full Pricing engine (separate Pricing module)
- Full treasury clearing (Finance)

---

## Permission codes (canonical)

```
sales.quotation.view|create|update|delete
sales.order.view|create|update|confirm|cancel
sales.invoice.view|create|post|void
purchase.requisition.view|create|update|approve
purchase.order.view|create|update|confirm|cancel
purchase.invoice.view|create|post|void
sales.return.manage
purchase.return.manage
```

---

## Events

| Event | Consumers |
|-------|-----------|
| SalesOrderConfirmed.v1 | Inventory reservation, Channel commission hooks, Finance draft |
| SalesInvoicePosted.v1 | Finance AR, Channel commission |
| PurchaseOrderConfirmed.v1 | Inventory expected receipt |
| PurchaseInvoicePosted.v1 | Finance AP |
| SalesOrderBundleExpanded.v1 | Fulfillment routers |

---

## Dependency matrix

| Depends on | Type |
|------------|------|
| ProductCatalog | Hard for goods |
| Organization (company_id) | Hard |
| Business Partner | Hard |
| Marketing | Soft (lead_id) |
| ChannelPartner | Soft |
| Inventory | Soft (stockable only) |
| Pricing | Soft until pack |
| Finance | Soft (post events) |
