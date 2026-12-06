# ProductCatalog Debt Progress — 2026-12-06

## Settled (local green confirmed earlier)

| Code | Summary |
|------|---------|
| PC-DEBT-I01 | Demo seeder diversity matrix |
| PC-DEBT-H06 | Server-side list pagination/filter/sort |
| PC-DEBT-A02 / C05 | Flag + stockability policy |
| PC-DEBT-B06 | Attribute combination uniqueness |
| PC-DEBT-A07 | Named fulfillment profiles + labels API |

## Implemented — await local Feature green

| Code | Summary | Test filter |
|------|---------|-------------|
| PC-DEBT-H01 | Cross-module delete blockers | `ProductCatalogCrossModuleDeleteH01Test` |
| PC-DEBT-I02 | Extended flag matrix tests | `ProductCatalogFlagPolicyI02Test` |
| PC-DEBT-I03 | Outbox template/variant events (+ updated) | `ProductCatalogOutboxEventsI03Test` |
| PC-DEBT-D05 | Active manufacturable requires approved BOM | `ProductCatalogManufacturableBomD05Test` |

## A01-lite (no separate code)

`FulfillmentProfileCatalog::defaultForFlags` on template create when profile omitted.

## Recommended next (after green batch)

1. Close H01 / I02 / I03 / D05 in Settlement Log
2. PC-DEBT-A08 UOM master (ownership decision)
3. PC-DEBT-B04 combination exclusion rules
4. PC-DEBT-G03 many-to-many categories

## Runtime

Backend: `/home/mehdi/hamareh/hamareherp` (see `DEV_ENVIRONMENT_RUNTIME_v1.0.md`).
