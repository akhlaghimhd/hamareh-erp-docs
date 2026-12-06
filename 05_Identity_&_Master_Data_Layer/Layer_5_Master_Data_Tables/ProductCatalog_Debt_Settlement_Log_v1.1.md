# ProductCatalog Debt Settlement Log v1.1

- **Date:** 2026-12-06
- **Scope:** Backend `hamarehSaasErp` develop (catalog module only — **no Front UI** in this closeout)
- **Parent:** ProductCatalog_Debt_Register_v1.0
- **Rule:** Status below is for **API/domain/schema**. UI binding remains separate Front debt unless noted.

---

## 1. Settled (backend evidence on develop)

| Code | Title | Evidence (summary) |
|------|-------|--------------------|
| PC-DEBT-I01 | Demo seeder | `ProductCatalogDemoSeeder` |
| PC-DEBT-H06 | List pagination/filter/sort | Feature tests green |
| PC-DEBT-A02 | Cross-flag validation | `ProductTemplateFlagPolicy` + tests |
| PC-DEBT-C05 | Stockability by type | Same policy |
| PC-DEBT-B06 | Combo uniqueness | `AttributeCombinationPolicy` |
| PC-DEBT-B04 | Combo exclusions | `ComboExclusionPolicy` + API |
| PC-DEBT-A07 | Fulfillment profiles | Named catalog + API |
| PC-DEBT-A03 | Bundle composition | Components table + sync API + tests |
| PC-DEBT-G03 | M2M categories + primary | Junction + sync |
| PC-DEBT-H01 | Cross-module delete guards | Soft-delete parity + document guards |
| PC-DEBT-I02 | Flag policy tests | Feature tests |
| PC-DEBT-I03 | Domain events outbox | `OutboxPublisher` on template CRUD |
| PC-DEBT-A08 | UOM catalog + convert | `ProductUomCatalog` + convert API |
| PC-DEBT-A09 | Multi-UOM columns | sales/purchase/stock UOM on template |
| PC-DEBT-E04 | Tax category catalog | `ProductTaxCategoryCatalog` |
| PC-DEBT-H04 | Import/export CSV | export + import controllers |
| PC-DEBT-H05 | External ref keys | columns + persist |
| PC-DEBT-A10 | Brand / MPN | columns + persist |
| PC-DEBT-B05 | Matrix defaults | generate options weight/barcode/min qty |
| PC-DEBT-A01 | Product kind policy | `ProductKindPolicy` + `product_kind` + API |
| PC-DEBT-B01 | Spec vs axis attributes | `usage_kind` / `is_variant` |
| PC-DEBT-C01 | Tracking contract | `InventoryTrackingContract` |
| PC-DEBT-C02 | Valuation methods | catalog 1–4 + API |
| PC-DEBT-C03 | Shelf life / expiry | variant columns + policy |
| PC-DEBT-C04 | Packing hierarchy | inner/outer/pallet |
| PC-DEBT-A04 | Subscription metadata | interval/trial fields + policy |
| PC-DEBT-A05 | License class | class/term fields + policy |
| PC-DEBT-A06 | Digital delivery | channel/asset ref + policy |
| PC-DEBT-D06 | Planning parameters | lead/safety/reorder |
| PC-DEBT-D07 | MTS/MTO strategy | `planning_strategy` + API |
| PC-DEBT-H02 | Change audit log | `product_change_logs` + writer + API |
| PC-DEBT-G04 | Tags | tags + template junction + API |
| PC-DEBT-B02 | Template specs | `product_template_specs` + API |
| PC-DEBT-B03 | Partial generate options | `ProductAttributeGenerateOptions` (cap/offset/limit helpers) |
| PC-DEBT-D05 | Manufacturable/BOM gate | prior settle when BOM check present |

---

## 2. Explicitly deferred / blocked / won't do

| Code | Status | Reason |
|------|--------|--------|
| PC-DEBT-B07 | Deferred | CTO is Sales/CPQ boundary — not Catalog pre-generate |
| PC-DEBT-A11 | Won't Do (now) | ECO/PLM revision needs industry pack ADR |
| PC-DEBT-D01 | Blocked | Needs Manufacturing UX + BOM version SoR integration |
| PC-DEBT-D02 | Blocked | Routing lives in Manufacturing |
| PC-DEBT-D03 | Deferred | Phantom/by-product industry pack |
| PC-DEBT-D04 | Deferred | EBOM/MBOM industry pack |
| PC-DEBT-E01 | Deferred | Unified product+price **UI** (Pricing SoR) |
| PC-DEBT-E02 | Deferred | List-price hint non-SoR |
| PC-DEBT-E03 | Open (Pricing) | Quantity-break tiers **UI** in Pricing module |
| PC-DEBT-E05 | Blocked | Holding price/company scope needs Layer 4 ADR |
| PC-DEBT-F01 | Blocked | Company-scoped catalog visibility — Org/Holding wave |
| PC-DEBT-F02 | Blocked | Company-local SKU overlay — Holding wave |
| PC-DEBT-F03 | Blocked | Shared catalog + local extension — Holding wave |
| PC-DEBT-G01 | Open (partial) | Variant images exist; full CDN/DAM policy later |
| PC-DEBT-G02 | Open | Multi-language content not started |
| PC-DEBT-H03 | Open | Product approval workflow (BPM) not started |
| PC-DEBT-B08 | Partial | Defaults on generate exist; full controlled override matrix later |
| PC-DEBT-B03 | Partial | Helper + higher hard max; true async job needs queue infra |

---

## 3. Front UI debt (not started in this backend closeout)

All Settled rows above still need Front screens where UX is required, for example:

- product_kind selector + offering metadata fields
- multi-UOM fields
- tags / specs tabs
- import CSV / export button
- planning strategy + lead time
- bundle components editor polish
- change-log viewer

Track Front work as separate tickets; do not rewrite list pages without explicit approval (rules 7.1 / G3).

---

## 4. Local verify checklist

```bash
cd /home/mehdi/hamareh/hamareherp
git fetch origin && git pull origin develop
docker compose exec app php artisan migrate
docker compose exec app php artisan test --filter=ProductCatalog
```

---

## 5. Next recommended focus

1. Front UI binding for Settled APIs (one screen at a time).
2. Holding wave F01–F03 after Org ADR.
3. H03 approval only after workflow engine readiness.
4. G02 i18n content when platform i18n pack is chosen.
