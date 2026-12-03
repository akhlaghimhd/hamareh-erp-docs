# Manufacturing Table Definitions v1.1

- **Version:** 1.1
- **Date:** 2026-12-03
- **Status:** Approved (documentation)
- **Aligned with:** ADD-08 v1.1, ADR-MD-001
- **Note:** Supersedes item_id usage in `mfg_production_table_definitions.md` for new work.

---

## mfg_boms

```sql
CREATE TABLE manufacturing.mfg_boms (
    bom_id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    finished_variant_id   UUID NOT NULL, -- ProductCatalog product_variant_id
    version_code          VARCHAR(50) NOT NULL,
    is_active             BOOLEAN NOT NULL DEFAULT TRUE,
    status                SMALLINT NOT NULL DEFAULT 1, -- 1 Draft 2 Approved 3 Obsolete
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_mfg_boms_version ON manufacturing.mfg_boms(tenant_id, finished_variant_id, version_code) WHERE deleted_at IS NULL;
```

## mfg_bom_components

```sql
CREATE TABLE manufacturing.mfg_bom_components (
    bom_component_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    bom_id                UUID NOT NULL REFERENCES manufacturing.mfg_boms(bom_id) ON DELETE RESTRICT,
    component_variant_id  UUID NOT NULL,
    quantity              NUMERIC(20,4) NOT NULL,
    uom_code              VARCHAR(20) NOT NULL,
    scrap_percent         NUMERIC(20,4) NOT NULL DEFAULT 0,
    sort_order            INT NOT NULL DEFAULT 0,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ
);
```

## mfg_production_orders

```sql
CREATE TABLE manufacturing.mfg_production_orders (
    production_order_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    company_id            UUID NOT NULL,
    order_number          VARCHAR(100) NOT NULL,
    finished_variant_id   UUID NOT NULL,
    bom_id                UUID,
    qty_planned           NUMERIC(20,4) NOT NULL,
    qty_completed         NUMERIC(20,4) NOT NULL DEFAULT 0,
    status                SMALLINT NOT NULL DEFAULT 1, -- 1 Draft 2 Released 3 InProgress 4 Completed 5 Cancelled
    source_document_type  VARCHAR(50),
    source_document_id    UUID,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_mfg_po_num ON manufacturing.mfg_production_orders(tenant_id, company_id, order_number) WHERE deleted_at IS NULL;
```

Work centers, work orders, quality — keep existing extension shapes but replace any item_id with product_variant_id.
