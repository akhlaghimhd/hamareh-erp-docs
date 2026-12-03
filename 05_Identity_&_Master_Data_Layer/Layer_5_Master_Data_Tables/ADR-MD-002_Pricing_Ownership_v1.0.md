# ADR-MD-002 Pricing Ownership

- **Version:** 1.0
- **Status:** Accepted
- **Date:** 2026-12-03
- **Category:** ERP Foundation / Commercial

---

## Context

ProductCatalog must not store selling prices (SSOT for definition only). Sales must not become the long-term owner of complex price lists. Channel agreements need price scope.

## Decision

**Pricing** is a distinct bounded context (code module planned: `App\Modules\Pricing`).

Owns:
- price_lists, price_list_items (keyed by product_variant_id)
- optional customer/channel/agreement price overrides
- simple discount rules (phase 1)

Does not own: product master, orders, invoices, promotions engine (advanced later).

Sales consumes Pricing API at quote/order line price resolution.

## Minimal tables (phase 1)

```sql
-- pricing.price_lists: price_list_id, tenant_id, company_id, code, name, currency_code, valid_from, valid_to, status
-- pricing.price_list_items: item_id, price_list_id, product_variant_id, unit_price, min_qty, uom_code
-- optional: pricing.partner_price_lists linking business_partner_id or channel agreement_id to price_list_id
```

## Dependencies

ProductCatalog Hard · Organization Hard · Sales Soft consumer · Channel Soft

## Status

Accepted — implement after ProductCatalog W0; Sales may use manual unit_price on lines until Pricing W0 is live.
