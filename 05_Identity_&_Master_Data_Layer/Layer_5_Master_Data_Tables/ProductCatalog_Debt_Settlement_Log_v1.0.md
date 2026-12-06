# ProductCatalog Debt Settlement Log v1.0

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | Demo seeder | Linux runtime. |
| 2026-12-06 | PC-DEBT-H06 | **Settled** | Pagination Feature | `data` + `meta`. |
| 2026-12-06 | PC-DEBT-A02 | **Settled** | FlagPolicy + A02 test | Cross-flag rules. |
| 2026-12-06 | PC-DEBT-C05 | **Settled** | Tied to A02 | Stockability by type. |
| 2026-12-06 | PC-DEBT-B06 | **Settled** | Combo uniqueness test | Attribute set uniqueness. |
| 2026-12-06 | PC-DEBT-A07 | **Settled** | Named profiles + defaultForFlags | |
| 2026-12-06 | PC-DEBT-H01 | **Settled** | CrossModuleVariantUsageGuard + H01 test | Local green. |
| 2026-12-06 | PC-DEBT-I02 | **Settled** | FlagPolicyI02Test | Local green. |
| 2026-12-06 | PC-DEBT-I03 | **Settled** | Outbox template/variant events | Local green. |
| 2026-12-06 | PC-DEBT-D05 | **Settled** | ManufacturableBomGate + D05 test | Local green. |
| 2026-12-06 | PC-DEBT-A08 | **Settled (lite)** | ProductUomCatalog + API + validation | Conversion factors / multi-UOM still A09. |
| 2026-12-06 | PC-DEBT-E04 | **Settled (lite)** | ProductTaxCategoryCatalog + API | Rates/jurisdiction remain Finance. |

## Next recommended

1. **PC-DEBT-B04** — combination exclusion / inclusion rules
2. **PC-DEBT-G03** — many-to-many categories + primary
3. **PC-DEBT-A09** — multi-UOM (depends on A08 conversions)

## Runtime

Backend Docker bind = `/home/mehdi/hamareh/hamareherp`.
