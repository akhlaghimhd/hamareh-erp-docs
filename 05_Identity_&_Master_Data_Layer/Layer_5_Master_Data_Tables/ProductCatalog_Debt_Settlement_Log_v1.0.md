# ProductCatalog Debt Settlement Log v1.0

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | Demo seeder | Linux runtime. |
| 2026-12-06 | PC-DEBT-H06 | **Settled** | Pagination Feature | `data` + `meta`. |
| 2026-12-06 | PC-DEBT-A02 | **Settled** | FlagPolicy + A02 test | Cross-flag rules. |
| 2026-12-06 | PC-DEBT-C05 | **Settled** | Tied to A02 | Stockability by type. |
| 2026-12-06 | PC-DEBT-B06 | **Settled** | Combo uniqueness test | Attribute set uniqueness. |
| 2026-12-06 | PC-DEBT-A07 | **Settled** | Named profiles + API | + `defaultForFlags` (A01-lite). |
| 2026-12-06 | PC-DEBT-H01 | Pending local green | CrossModuleVariantUsageGuard | Sales/stock/pricing/BOM/PO. |
| 2026-12-06 | PC-DEBT-I02 | Pending local green | FlagPolicyI02Test | Extended matrix. |
| 2026-12-06 | PC-DEBT-I03 | Pending local green | Outbox events | template/variant v1. |
| 2026-12-06 | PC-DEBT-D05 | Pending local green | ManufacturableBomGate | Active+mfg needs approved BOM. |

## A01-lite (no separate debt code)

On template **create**, if `default_fulfillment_profile` omitted:
- service → SERVICE (4)
- digital / license / subscription → DIGITAL (3)
- else → SHIP (1)

## Runtime

Backend Docker bind = `/home/mehdi/hamareh/hamareherp`.
