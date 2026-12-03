# Marketing Table Definitions v1.1

- **Version:** 1.1
- **Date:** 2026-12-03
- **Status:** Approved (documentation)
- **Extends:** Marketing_Table_Definitions_v1.0.md with ProductCatalog alignment

---

## mkt_leads (core columns)

```sql
CREATE TABLE marketing.mkt_leads (
    lead_id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id                 UUID NOT NULL,
    company_id                UUID NOT NULL,
    lead_number               VARCHAR(50),
    display_name              VARCHAR(200) NOT NULL,
    organization_name         VARCHAR(200),
    email                     VARCHAR(255),
    phone                     VARCHAR(50),
    lead_source_id            UUID,
    pipeline_stage_id         UUID NOT NULL,
    status                    SMALLINT NOT NULL DEFAULT 1, -- 1 Open 2 Qualified 3 Converted 4 Lost 5 Junk
    owner_user_id             UUID,
    owner_channel_partner_id  UUID, -- logical ChannelPartner
    campaign_id               UUID,
    -- Product interest (logical ProductCatalog)
    product_category_id       UUID,
    product_variant_id        UUID,
    estimated_value           NUMERIC(20,4),
    currency_code             VARCHAR(10),
    notes                     TEXT,
    converted_sales_order_id  UUID, -- logical after convert
    created_at                TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    created_by                UUID,
    updated_at                TIMESTAMPTZ,
    updated_by                UUID,
    deleted_at                TIMESTAMPTZ,
    deleted_by                UUID,
    row_version               BIGINT NOT NULL DEFAULT 1
);
CREATE INDEX idx_mkt_leads_owner_channel ON marketing.mkt_leads(tenant_id, owner_channel_partner_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_mkt_leads_stage ON marketing.mkt_leads(tenant_id, pipeline_stage_id) WHERE deleted_at IS NULL;
CREATE INDEX idx_mkt_leads_variant ON marketing.mkt_leads(product_variant_id) WHERE deleted_at IS NULL AND product_variant_id IS NOT NULL;
```

## mkt_lead_activities / mkt_pipeline_stages / mkt_campaigns / mkt_lead_sources

Keep v1.0 shapes; ensure tenant_id + soft delete. Activities reference lead_id only.

## mkt_opportunities (W2 optional)

Separate table when introduced; still Marketing-owned; may reference product_variant_id and convert to sal_orders.
