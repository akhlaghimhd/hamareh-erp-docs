# Inventory Table Definitions v1.1

- **Version:** 1.1
- **Date:** 2026-12-03
- **Status:** Approved (documentation)
- **Aligned with:** ADD-05 v1.1, ADR-MD-001, Ownership Matrix v1.2

---

## Deprecated

`inv_items` / any product master inside Inventory — **do not implement**. Use ProductCatalog.product_variants.

---

## inv_warehouses

```sql
CREATE TABLE inventory.inv_warehouses (
    warehouse_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    code                  VARCHAR(50) NOT NULL,
    name                  VARCHAR(200) NOT NULL,
    channel_partner_id    UUID, -- logical; depot for channel when set
    is_active             BOOLEAN NOT NULL DEFAULT TRUE,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_inv_warehouses_code ON inventory.inv_warehouses(tenant_id, company_id, code) WHERE deleted_at IS NULL;
```

## inv_locations

```sql
CREATE TABLE inventory.inv_locations (
    location_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    warehouse_id          UUID NOT NULL REFERENCES inventory.inv_warehouses(warehouse_id) ON DELETE RESTRICT,
    code                  VARCHAR(50) NOT NULL,
    name                  VARCHAR(200) NOT NULL,
    location_type         SMALLINT NOT NULL DEFAULT 1, -- 1 Storage 2 Receiving 3 Shipping 4 QC
    is_active             BOOLEAN NOT NULL DEFAULT TRUE,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_inv_locations_code ON inventory.inv_locations(warehouse_id, code) WHERE deleted_at IS NULL;
```

## inv_stock_balances

```sql
CREATE TABLE inventory.inv_stock_balances (
    stock_balance_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    warehouse_id          UUID NOT NULL,
    location_id           UUID,
    product_variant_id    UUID NOT NULL, -- ProductCatalog logical
    batch_id              UUID,
    qty_on_hand           NUMERIC(20,4) NOT NULL DEFAULT 0,
    qty_reserved          NUMERIC(20,4) NOT NULL DEFAULT 0,
    qty_available         NUMERIC(20,4) GENERATED ALWAYS AS (qty_on_hand - qty_reserved) STORED,
    updated_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_inv_stock_balance ON inventory.inv_stock_balances(
    tenant_id, warehouse_id, COALESCE(location_id, '00000000-0000-0000-0000-000000000000'::uuid),
    product_variant_id, COALESCE(batch_id, '00000000-0000-0000-0000-000000000000'::uuid)
);
```

## inv_movements / inv_movement_lines

Header: tenant_id, company_id, movement_type (receipt/issue/transfer/adjust), source_document_type/id, status.  
Lines: product_variant_id, qty, from/to warehouse/location, batch_id.

## inv_reservations

```sql
CREATE TABLE inventory.inv_reservations (
    reservation_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    product_variant_id    UUID NOT NULL,
    warehouse_id          UUID NOT NULL,
    qty                   NUMERIC(20,4) NOT NULL,
    source_document_type  VARCHAR(50) NOT NULL,
    source_document_id    UUID NOT NULL,
    source_line_id        UUID,
    status                SMALLINT NOT NULL DEFAULT 1, -- 1 Active 2 Released 3 Consumed
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ
);
```

## inv_batches (optional W1)

batch_id, tenant_id, product_variant_id, batch_code, expiry_date, …

---

**Implement against v1.1 only.**
