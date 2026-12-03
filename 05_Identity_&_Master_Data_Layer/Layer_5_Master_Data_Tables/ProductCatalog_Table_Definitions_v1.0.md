# ProductCatalog Table Definitions v1.0

- **Version:** 1.0
- **Status:** Approved (documentation)
- **Date:** 2026-12-03
- **Category:** ERP Foundation – Layer 5
- **Aligned with:** ADR-MD-001 (Accepted), ProductCatalog Domain Architecture v1.0, Boundary v2.3, Ownership Matrix v1.2
- **Database:** PostgreSQL (hamareh_erp_tenants)
- **Schema:** `product_catalog`
- **Owner module:** ProductCatalog

---

## Design rules applied

- Every operational table: `tenant_id`, soft-delete (`deleted_at`, `deleted_by`), audit (`created_at/by`, `updated_at/by`), `row_version`.
- Primary key = singular entity name + `_id` (UUID).
- No physical FK to other Bounded Contexts (Inventory, Sales, Manufacturing, Organization). Only logical UUID references where needed.
- Physical FKs allowed only inside ProductCatalog.
- Capability flags instead of exclusive type enum.
- Progressive complexity: base tables support simple products; Attribute / Bundle / Packaging tables activate with Feature Packs.

---

## 1. product_categories

Classification tree. Attribute sets can inherit from category/family.

```sql
CREATE TABLE product_catalog.product_categories (
    product_category_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    parent_category_id    UUID REFERENCES product_catalog.product_categories(product_category_id) ON DELETE RESTRICT,
    code                  VARCHAR(50) NOT NULL,
    name                  VARCHAR(200) NOT NULL,
    description           TEXT,
    sort_order            INT NOT NULL DEFAULT 0,
    is_active             BOOLEAN NOT NULL DEFAULT TRUE,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);

CREATE UNIQUE INDEX uq_product_categories_tenant_code
    ON product_catalog.product_categories (tenant_id, code)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_product_categories_parent
    ON product_catalog.product_categories (parent_category_id)
    WHERE deleted_at IS NULL;
```

---

## 2. product_templates

Conceptual product (the idea customers recognize). Shared data for all variants.

```sql
CREATE TABLE product_catalog.product_templates (
    product_template_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    product_category_id   UUID REFERENCES product_catalog.product_categories(product_category_id) ON DELETE RESTRICT,
    code                  VARCHAR(50) NOT NULL,
    name                  VARCHAR(200) NOT NULL,
    description           TEXT,
    -- Capability flags (not mutually exclusive)
    is_stockable          BOOLEAN NOT NULL DEFAULT TRUE,
    is_sellable           BOOLEAN NOT NULL DEFAULT TRUE,
    is_purchasable        BOOLEAN NOT NULL DEFAULT TRUE,
    is_manufacturable     BOOLEAN NOT NULL DEFAULT FALSE,
    is_service            BOOLEAN NOT NULL DEFAULT FALSE,
    is_digital            BOOLEAN NOT NULL DEFAULT FALSE,
    is_license            BOOLEAN NOT NULL DEFAULT FALSE,
    is_subscription       BOOLEAN NOT NULL DEFAULT FALSE,
    is_bundle             BOOLEAN NOT NULL DEFAULT FALSE,
    -- Lifecycle
    lifecycle_status      SMALLINT NOT NULL DEFAULT 1,  -- 1 Draft, 2 Active, 3 Phase-out, 4 Obsolete
    base_uom_code         VARCHAR(20),                   -- logical ref to master_data units
    tax_category_code     VARCHAR(50),                   -- logical hint for Finance
    default_fulfillment_profile SMALLINT NOT NULL DEFAULT 1,
    /*
        1 PhysicalShip
        2 DigitalDelivery
        3 ServiceExecution
        4 SubscriptionBilling
        5 LicenseIssue
    */
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);

CREATE UNIQUE INDEX uq_product_templates_tenant_code
    ON product_catalog.product_templates (tenant_id, code)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_product_templates_category
    ON product_catalog.product_templates (product_category_id)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_product_templates_lifecycle
    ON product_catalog.product_templates (tenant_id, lifecycle_status)
    WHERE deleted_at IS NULL;
```

---

## 3. product_variants

Concrete sellable / stockable unit (SKU). Primary key referenced by Sales, Inventory, BOM, Pricing.

```sql
CREATE TABLE product_catalog.product_variants (
    product_variant_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    product_template_id   UUID NOT NULL
        REFERENCES product_catalog.product_templates(product_template_id) ON DELETE RESTRICT,
    sku                   VARCHAR(80) NOT NULL,
    barcode               VARCHAR(64),
    name_override         VARCHAR(200),                  -- optional; falls back to template name
    is_active             BOOLEAN NOT NULL DEFAULT TRUE,
    -- Optional overrides of template flags / settings
    is_stockable          BOOLEAN,                       -- NULL = inherit from template
    valuation_method      SMALLINT,                      -- 1 FIFO, 2 MovingAverage, 3 Standard (NULL = inherit)
    requires_batch        BOOLEAN NOT NULL DEFAULT FALSE,
    requires_serial       BOOLEAN NOT NULL DEFAULT FALSE,
    weight_net            NUMERIC(18,6),
    weight_gross          NUMERIC(18,6),
    weight_uom_code       VARCHAR(20),
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by            UUID,
    updated_at            TIMESTAMPTZ,
    updated_by            UUID,
    deleted_at            TIMESTAMPTZ,
    deleted_by            UUID,
    row_version           BIGINT NOT NULL DEFAULT 1
);

CREATE UNIQUE INDEX uq_product_variants_tenant_sku
    ON product_catalog.product_variants (tenant_id, sku)
    WHERE deleted_at IS NULL;

CREATE UNIQUE INDEX uq_product_variants_tenant_barcode
    ON product_catalog.product_variants (tenant_id, barcode)
    WHERE barcode IS NOT NULL AND deleted_at IS NULL;

CREATE INDEX idx_product_variants_template
    ON product_catalog.product_variants (product_template_id)
    WHERE deleted_at IS NULL;
```

---

## 4. attribute_definitions

Typed attributes. Scoped to category or template (or global for tenant).

```sql
CREATE TABLE product_catalog.attribute_definitions (
    attribute_definition_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id               UUID NOT NULL,
    product_category_id     UUID REFERENCES product_catalog.product_categories(product_category_id) ON DELETE RESTRICT,
    code                    VARCHAR(50) NOT NULL,
    name                    VARCHAR(150) NOT NULL,
    data_type               SMALLINT NOT NULL,
    /*
        1 Text
        2 Number
        3 Boolean
        4 Date
        5 Enum / List
        6 File / Media ref
    */
    uom_code                VARCHAR(20),                 -- for Number type
    is_required             BOOLEAN NOT NULL DEFAULT FALSE,
    is_variant_axis         BOOLEAN NOT NULL DEFAULT FALSE, -- used to generate variants (color, size)
    is_searchable           BOOLEAN NOT NULL DEFAULT FALSE,
    sort_order              INT NOT NULL DEFAULT 0,
    validation_rules        JSONB,                       -- min/max, regex, allowed values hint
    created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by              UUID,
    updated_at              TIMESTAMPTZ,
    updated_by              UUID,
    deleted_at              TIMESTAMPTZ,
    deleted_by              UUID,
    row_version             BIGINT NOT NULL DEFAULT 1
);

CREATE UNIQUE INDEX uq_attribute_definitions_tenant_code
    ON product_catalog.attribute_definitions (tenant_id, code)
    WHERE deleted_at IS NULL;
```

---

## 5. attribute_enum_options

Allowed values for Enum-type attributes.

```sql
CREATE TABLE product_catalog.attribute_enum_options (
    attribute_enum_option_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                UUID NOT NULL,
    attribute_definition_id  UUID NOT NULL
        REFERENCES product_catalog.attribute_definitions(attribute_definition_id) ON DELETE RESTRICT,
    code                     VARCHAR(50) NOT NULL,
    label                    VARCHAR(150) NOT NULL,
    sort_order               INT NOT NULL DEFAULT 0,
    is_active                BOOLEAN NOT NULL DEFAULT TRUE,
    created_at               TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at               TIMESTAMPTZ
);

CREATE UNIQUE INDEX uq_attribute_enum_options_code
    ON product_catalog.attribute_enum_options (attribute_definition_id, code)
    WHERE deleted_at IS NULL;
```

---

## 6. product_attribute_values

Values bound to a Template or a specific Variant.

```sql
CREATE TABLE product_catalog.product_attribute_values (
    product_attribute_value_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                  UUID NOT NULL,
    product_template_id        UUID REFERENCES product_catalog.product_templates(product_template_id) ON DELETE CASCADE,
    product_variant_id         UUID REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE CASCADE,
    attribute_definition_id    UUID NOT NULL
        REFERENCES product_catalog.attribute_definitions(attribute_definition_id) ON DELETE RESTRICT,
    -- Exactly one of the value columns is used according to data_type
    value_text                 TEXT,
    value_number               NUMERIC(24,6),
    value_boolean              BOOLEAN,
    value_date                 DATE,
    value_enum_option_id       UUID REFERENCES product_catalog.attribute_enum_options(attribute_enum_option_id) ON DELETE RESTRICT,
    value_json                 JSONB,                    -- for complex / multi values
    created_at                 TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at                 TIMESTAMPTZ,
    deleted_at                 TIMESTAMPTZ,
    CONSTRAINT chk_attr_value_owner CHECK (
        (product_template_id IS NOT NULL AND product_variant_id IS NULL)
        OR (product_template_id IS NULL AND product_variant_id IS NOT NULL)
    )
);

CREATE INDEX idx_product_attribute_values_template
    ON product_catalog.product_attribute_values (product_template_id)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_product_attribute_values_variant
    ON product_catalog.product_attribute_values (product_variant_id)
    WHERE deleted_at IS NULL;

CREATE UNIQUE INDEX uq_product_attribute_values_template
    ON product_catalog.product_attribute_values (product_template_id, attribute_definition_id)
    WHERE product_template_id IS NOT NULL AND deleted_at IS NULL;

CREATE UNIQUE INDEX uq_product_attribute_values_variant
    ON product_catalog.product_attribute_values (product_variant_id, attribute_definition_id)
    WHERE product_variant_id IS NOT NULL AND deleted_at IS NULL;
```

---

## 7. product_packaging

Packaging hierarchy and conversion factors at product level.

```sql
CREATE TABLE product_catalog.product_packaging (
    product_packaging_id  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    product_variant_id    UUID NOT NULL
        REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE CASCADE,
    packaging_level       SMALLINT NOT NULL,             -- 1 Piece, 2 Inner, 3 Outer, 4 Pallet, …
    packaging_uom_code    VARCHAR(20) NOT NULL,
    quantity_in_base      NUMERIC(18,6) NOT NULL,         -- how many base UOM in this package
    barcode               VARCHAR(64),
    is_default_sales      BOOLEAN NOT NULL DEFAULT FALSE,
    is_default_purchase   BOOLEAN NOT NULL DEFAULT FALSE,
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ
);

CREATE INDEX idx_product_packaging_variant
    ON product_catalog.product_packaging (product_variant_id)
    WHERE deleted_at IS NULL;
```

---

## 8. product_bundle_components

Composition of a Bundle / Offering. Each component can override fulfillment profile.

```sql
CREATE TABLE product_catalog.product_bundle_components (
    product_bundle_component_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                   UUID NOT NULL,
    parent_variant_id           UUID NOT NULL
        REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE CASCADE,
    component_variant_id        UUID NOT NULL
        REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE RESTRICT,
    quantity                    NUMERIC(18,6) NOT NULL DEFAULT 1,
    is_optional                 BOOLEAN NOT NULL DEFAULT FALSE,
    fulfillment_profile_override SMALLINT,               -- NULL = use component's own default
    sort_order                  INT NOT NULL DEFAULT 0,
    created_at                  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at                  TIMESTAMPTZ,
    CONSTRAINT chk_bundle_not_self CHECK (parent_variant_id <> component_variant_id)
);

CREATE INDEX idx_product_bundle_parent
    ON product_catalog.product_bundle_components (parent_variant_id)
    WHERE deleted_at IS NULL;

CREATE UNIQUE INDEX uq_product_bundle_component
    ON product_catalog.product_bundle_components (parent_variant_id, component_variant_id)
    WHERE deleted_at IS NULL;
```

---

## 9. product_external_codes

Supplier and customer product codes.

```sql
CREATE TABLE product_catalog.product_external_codes (
    product_external_code_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                UUID NOT NULL,
    product_variant_id       UUID NOT NULL
        REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE CASCADE,
    code_type                SMALLINT NOT NULL,           -- 1 Supplier, 2 Customer, 3 Manufacturer, 4 GTIN alternate
    partner_id               UUID,                       -- logical business_partner_id when applicable
    external_code            VARCHAR(100) NOT NULL,
    created_at               TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at               TIMESTAMPTZ
);

CREATE INDEX idx_product_external_codes_variant
    ON product_catalog.product_external_codes (product_variant_id)
    WHERE deleted_at IS NULL;

CREATE UNIQUE INDEX uq_product_external_codes
    ON product_catalog.product_external_codes (tenant_id, code_type, partner_id, external_code)
    WHERE deleted_at IS NULL;
```

---

## 10. product_relations

Substitutes, related, up-sell, cross-sell.

```sql
CREATE TABLE product_catalog.product_relations (
    product_relation_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id             UUID NOT NULL,
    from_variant_id       UUID NOT NULL
        REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE CASCADE,
    to_variant_id         UUID NOT NULL
        REFERENCES product_catalog.product_variants(product_variant_id) ON DELETE CASCADE,
    relation_type         SMALLINT NOT NULL,              -- 1 Substitute, 2 Related, 3 Upsell, 4 CrossSell
    created_at            TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at            TIMESTAMPTZ,
    CONSTRAINT chk_relation_not_self CHECK (from_variant_id <> to_variant_id)
);

CREATE INDEX idx_product_relations_from
    ON product_catalog.product_relations (from_variant_id)
    WHERE deleted_at IS NULL;
```

---

## Notes for consumers

| Consumer | How it references |
|----------|-------------------|
| Inventory | `stock_balances.product_variant_id` (logical) |
| Sales / Order lines | `sales_order_lines.product_variant_id` |
| Manufacturing BOM | `bom_components.product_variant_id` |
| Pricing | `price_list_items.product_variant_id` |
| Channel Agreement | product scope by category or variant list |
| Marketing | optional targeting by category / variant |

**Bundle expansion:** When an order line references a variant with `is_bundle = true`, OrderManagement expands `product_bundle_components` into separate fulfillment lines, each carrying its own `fulfillment_profile` (or override).

**Feature Pack gating (recommended):**
- Base: templates + variants (single variant per template is enough for simple cases)
- Pack Attributes: attribute_definitions + values + enum options
- Pack Packaging: product_packaging
- Pack Bundles: product_bundle_components + is_bundle flag
- Pack Digital/Subscription: is_digital, is_license, is_subscription flags + Contracts module

---

## Change log

| Date       | Change |
|------------|--------|
| 2026-12-03 | Initial v1.0 – full core model for multi-nature products. |
