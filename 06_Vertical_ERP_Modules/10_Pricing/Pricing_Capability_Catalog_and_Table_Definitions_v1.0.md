# Pricing Capability Catalog and Table Definitions v1.0

- **Status:** Accepted
- **Date:** 2026-12-03
- **Parent ADR:** ADR-MD-002
- **Code module (planned):** `App\Modules\Pricing`

---

## Waves

| Wave | Scope |
|------|--------|
| W0 | price_lists + items by product_variant_id; resolve price API |
| W1 | partner / channel agreement price list assignment |
| W2 | quantity breaks, simple promotions |

## W0 tables

```sql
CREATE TABLE pricing.price_lists (
    price_list_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL,
    company_id      UUID NOT NULL,
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(200) NOT NULL,
    currency_code   VARCHAR(10) NOT NULL,
    valid_from      DATE,
    valid_to        DATE,
    is_default      BOOLEAN NOT NULL DEFAULT FALSE,
    status          SMALLINT NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by      UUID,
    updated_at      TIMESTAMPTZ,
    updated_by      UUID,
    deleted_at      TIMESTAMPTZ,
    deleted_by      UUID,
    row_version     BIGINT NOT NULL DEFAULT 1
);
CREATE UNIQUE INDEX uq_price_lists_code ON pricing.price_lists(tenant_id, company_id, code) WHERE deleted_at IS NULL;

CREATE TABLE pricing.price_list_items (
    price_list_item_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id          UUID NOT NULL,
    price_list_id      UUID NOT NULL REFERENCES pricing.price_lists(price_list_id) ON DELETE RESTRICT,
    product_variant_id UUID NOT NULL,
    uom_code           VARCHAR(20) NOT NULL,
    min_qty            NUMERIC(20,4) NOT NULL DEFAULT 1,
    unit_price         NUMERIC(20,4) NOT NULL,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at         TIMESTAMPTZ
);
CREATE INDEX idx_price_list_items_variant ON pricing.price_list_items(price_list_id, product_variant_id) WHERE deleted_at IS NULL;
```

## API contract

`resolvePrice(tenant, company, variant_id, qty, partner_id?, agreement_id?) → unit_price`

## Permissions

`pricing.list.view|manage`

## Non-goals

CPQ, complex promotion engine, storing price on ProductCatalog.
