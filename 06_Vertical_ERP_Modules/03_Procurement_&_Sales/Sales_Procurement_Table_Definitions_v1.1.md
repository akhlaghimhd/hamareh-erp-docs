# Sales & Procurement Table Definitions v1.1

- **Version:** 1.1
- **Date:** 2026-12-03
- **Status:** Approved (documentation)
- **Replaces conceptual ownership in:** Procurement_Sales_Table_Definitions.md (v1.0 — item_id era)
- **Aligned with:** ADR-MD-001, ADD-06 v1.1, Capability Catalog SP v1.0, Boundary v2.3

---

## Design rules

- `tenant_id` + `company_id` on all commercial headers (Holding isolation).
- Lines reference **`product_variant_id`** (logical UUID → ProductCatalog). Never Inventory item master.
- No Lead/Opportunity tables here.
- Optional logical: `lead_id`, `channel_partner_id`, `agreement_id` on sales headers.
- Soft delete + row_version + audit on headers; lines cascade with parent policy via app services.
- No physical FK across modules.

---

## Sales

### sal_quotations

```sql
CREATE TABLE sales.sal_quotations (
    quotation_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    business_partner_id   UUID NOT NULL,
    quotation_number      VARCHAR(100) NOT NULL,
    issue_date            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expiry_date           DATE,
    currency_code         VARCHAR(10) NOT NULL,
    exchange_rate         NUMERIC(20,6) NOT NULL DEFAULT 1,
    status                SMALLINT NOT NULL DEFAULT 1, -- 1 Draft 2 Sent 3 Accepted 4 Expired 5 Cancelled
    lead_id               UUID,
    channel_partner_id    UUID,
    description           VARCHAR(500),
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_sal_quotations_num ON sales.sal_quotations(tenant_id, company_id, quotation_number) WHERE deleted_at IS NULL;
```

### sal_quotation_lines

```sql
CREATE TABLE sales.sal_quotation_lines (
    quotation_line_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    quotation_id          UUID NOT NULL REFERENCES sales.sal_quotations(quotation_id) ON DELETE RESTRICT,
    product_variant_id    UUID NOT NULL,
    uom_code              VARCHAR(20) NOT NULL,
    quantity              NUMERIC(20,4) NOT NULL,
    unit_price            NUMERIC(20,4) NOT NULL DEFAULT 0,
    discount_percent      NUMERIC(20,4) NOT NULL DEFAULT 0,
    discount_amount       NUMERIC(20,4) NOT NULL DEFAULT 0,
    tax_percent           NUMERIC(20,4) NOT NULL DEFAULT 0,
    tax_amount            NUMERIC(20,4) NOT NULL DEFAULT 0,
    net_amount            NUMERIC(20,4) NOT NULL DEFAULT 0,
    sort_order            INT NOT NULL DEFAULT 0,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ
);
CREATE INDEX idx_sal_quotation_lines_parent ON sales.sal_quotation_lines(quotation_id) WHERE deleted_at IS NULL;
```

### sal_orders

```sql
CREATE TABLE sales.sal_orders (
    sales_order_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    business_partner_id   UUID NOT NULL,
    quotation_id          UUID,
    so_number             VARCHAR(100) NOT NULL,
    order_date            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    requested_delivery_date DATE,
    currency_code         VARCHAR(10) NOT NULL,
    exchange_rate         NUMERIC(20,6) NOT NULL DEFAULT 1,
    payment_term_id       UUID,
    shipment_method_id    UUID,
    status                SMALLINT NOT NULL DEFAULT 1, -- 1 Draft 2 Confirmed 3 Processing 4 Closed 5 Cancelled
    lead_id               UUID,
    channel_partner_id    UUID,
    agreement_id          UUID,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_sal_orders_num ON sales.sal_orders(tenant_id, company_id, so_number) WHERE deleted_at IS NULL;
```

### sal_order_lines

```sql
CREATE TABLE sales.sal_order_lines (
    sales_order_line_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    sales_order_id        UUID NOT NULL REFERENCES sales.sal_orders(sales_order_id) ON DELETE RESTRICT,
    product_variant_id    UUID NOT NULL,
    uom_code              VARCHAR(20) NOT NULL,
    quantity              NUMERIC(20,4) NOT NULL,
    unit_price            NUMERIC(20,4) NOT NULL DEFAULT 0,
    discount_percent      NUMERIC(20,4) NOT NULL DEFAULT 0,
    discount_amount       NUMERIC(20,4) NOT NULL DEFAULT 0,
    tax_percent           NUMERIC(20,4) NOT NULL DEFAULT 0,
    tax_amount            NUMERIC(20,4) NOT NULL DEFAULT 0,
    net_amount            NUMERIC(20,4) NOT NULL DEFAULT 0,
    fulfillment_profile   SMALLINT, -- NULL = from ProductCatalog default; set after bundle expand
    parent_bundle_line_id UUID,     -- when expanded from bundle
    sort_order            INT NOT NULL DEFAULT 0,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ
);
CREATE INDEX idx_sal_order_lines_parent ON sales.sal_order_lines(sales_order_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_sal_order_lines_variant ON sales.sal_order_lines(product_variant_id) WHERE deleted_at IS NULL;
```

### sal_invoices (header essentials)

```sql
CREATE TABLE sales.sal_invoices (
    sales_invoice_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    business_partner_id   UUID NOT NULL,
    sales_order_id        UUID,
    invoice_number        VARCHAR(100) NOT NULL,
    tax_invoice_number    VARCHAR(100),
    posting_date          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    due_date              DATE,
    currency_code         VARCHAR(10) NOT NULL,
    exchange_rate         NUMERIC(20,6) NOT NULL DEFAULT 1,
    total_lines_amount    NUMERIC(20,4) NOT NULL DEFAULT 0,
    total_discount_amount NUMERIC(20,4) NOT NULL DEFAULT 0,
    total_tax_amount      NUMERIC(20,4) NOT NULL DEFAULT 0,
    receivable_amount     NUMERIC(20,4) NOT NULL DEFAULT 0,
    status                SMALLINT NOT NULL DEFAULT 1, -- 1 Draft 2 Open 3 Partial 4 Paid 5 Void
    channel_partner_id    UUID,
    agreement_id          UUID,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_sal_invoices_num ON sales.sal_invoices(tenant_id, company_id, invoice_number) WHERE deleted_at IS NULL;
```

Lines mirror order lines with `product_variant_id` (table `sal_invoice_lines`).

---

## Purchase

### pur_orders / pur_order_lines / pur_invoices

Same pattern: `tenant_id`, `company_id`, lines with `product_variant_id`, logical `business_partner_id` (supplier).

```sql
-- pur_order_lines.product_variant_id UUID NOT NULL
-- pur_orders.company_id UUID NOT NULL
```

### purchase_receipts / sales_delivery_orders

Orchestration documents: logical links to PO/SO and warehouse_id; line items use `product_variant_id`. Stock movement owned by Inventory.

---

## Deprecated from v1.0

| Old | Action |
|-----|--------|
| `trade_document_items.item_id` | Replace with product_variant_id; prefer typed line tables per doc type |
| Lead tables under sales | Removed — Marketing owns |
| Missing company_id | Required on headers |

Legacy file `Procurement_Sales_Table_Definitions.md` retained for history; **implement against v1.1**.
