# ProductCatalog Debt Settlement Log v1.0

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | Demo seeder | Linux runtime. |
| 2026-12-06 | PC-DEBT-H06 | **Settled** | Pagination Feature | `data` + `meta`. |
| 2026-12-06 | PC-DEBT-A02 | **Settled** | FlagPolicy + A02 test | Cross-flag rules. |
| 2026-12-06 | PC-DEBT-C05 | **Settled** | Tied to A02 | Stockability by type. |
| 2026-12-06 | PC-DEBT-B06 | **Settled** | Combo uniqueness test | Attribute set uniqueness. |
| 2026-12-06 | PC-DEBT-A07 | **Settled** | FulfillmentProfileCatalog + A07 test | Named profiles 1–5. |
| 2026-12-06 | PC-DEBT-H01 | **Pending local green** | `CrossModuleVariantUsageGuard` + H01 test | Sales/stock/pricing/BOM/PO blockers. |
| 2026-12-06 | PC-DEBT-I02 | **Pending local green** | `ProductCatalogFlagPolicyI02Test` | Extended flag matrix (license/sub/mfg/update). |

## Next after local green

- Confirm **H01** + **I02** → Settled
- Then W1 items as prioritized (e.g. B04 combo rules, A08 UOM)

## Runtime

Backend Docker bind = `/home/mehdi/hamareh/hamareherp`.
