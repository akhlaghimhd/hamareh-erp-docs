# ProductCatalog Debt Settlement Log v1.0

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | Demo seeder | |
| 2026-12-06 | PC-DEBT-H06 | **Settled** | Pagination Feature | |
| 2026-12-06 | PC-DEBT-A02 | **Settled** | FlagPolicy | |
| 2026-12-06 | PC-DEBT-C05 | **Settled** | Tied to A02 | |
| 2026-12-06 | PC-DEBT-B06 | **Settled** | Combo uniqueness | |
| 2026-12-06 | PC-DEBT-A07 | **Settled** | Fulfillment profiles | |
| 2026-12-06 | PC-DEBT-H01 | **Settled** | Cross-module delete | |
| 2026-12-06 | PC-DEBT-I02 | **Settled** | Flag matrix tests | |
| 2026-12-06 | PC-DEBT-I03 | **Settled** | Outbox events | |
| 2026-12-06 | PC-DEBT-D05 | **Settled** | ManufacturableBomGate | |
| 2026-12-06 | PC-DEBT-A08 | **Settled (lite)** | UOM catalog | |
| 2026-12-06 | PC-DEBT-E04 | **Settled (lite)** | Tax category catalog | |
| 2026-12-06 | PC-DEBT-B04 | **Settled** | Combo exclusions | |
| 2026-12-06 | (hotfix) | **Settled** | matrix `sequence` | |
| 2026-12-06 | PC-DEBT-G03 | **Settled** | M2M categories + primary | |
| 2026-12-06 | (soft-delete) | **Settled** | template restore/force | |
| 2026-12-06 | PC-DEBT-A09 | **Settled (lite)** | ProductUomConversion + GET uom-convert | Tenant pack factors later |
| 2026-12-06 | PC-DEBT-A04/A05/A06 | **Settled (lite)** | Offering metadata policy + migrations | Catalog-side only |
| 2026-12-06 | PC-DEBT-D06/D07 | **Settled (lite)** | Planning strategy MTS/MTO + params | Catalog-side |
| 2026-12-10 | PC-DEBT-A03 | **Settled (lite+expand)** | Bundle table/API + `bundle-expand` + Feature tests | Expand multiplies qty; optional skip |
| 2026-12-10 | S1-seeder | **Settled** | `SmartPlanner1406DemoSeeder` | Mana/Keyvan hybrid offer |
| 2026-12-06 | PC-DEBT-H04 | **In progress** | templates export.csv | Import later |

## Next recommended

1. Local green: `docker compose exec app php artisan test --filter=ProductCatalogBundle`
2. Seed: `SmartPlanner1406DemoSeeder` then verify expand API
3. UI Bundle components panel (deferred UI)
4. H04 import side

## Runtime

Backend: `/home/mehdi/hamareh/hamareherp`
