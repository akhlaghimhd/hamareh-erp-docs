# ProductCatalog Debt Settlement Log v1.0

Companion to `ProductCatalog_Debt_Register_v1.0.md`.  
Update this log on every settlement; then reflect Status in the register index when practical.

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | `hamarehSaasErp` develop `3025711` — `ProductCatalogDemoSeeder.php` | Demo catalog seeder; ran successfully on Linux runtime `/home/mehdi/hamareh/hamareherp`. |
| 2026-12-06 | PC-DEBT-H06 | **Settled** | develop service/controller/test (`b4b5e97`, `0079e3d`, `dff9b02`); local green: `ProductCatalogListPaginationH06Test` 1 passed (18 assertions); regression `ProductCatalogW0Test` 3 passed (20 assertions) | Server-side page/per_page/q/category/lifecycle/is_active/sort/direction; response `data` + `meta`. |
| 2026-12-06 | PC-DEBT-A02 | **Settled** | `ProductTemplateFlagPolicy` + controller enforcement; local green `ProductCatalogFlagPolicyA02Test` | Cross-flag rules: service/digital/license/subscription vs stockable; manufacturable requires stockable. |
| 2026-12-06 | PC-DEBT-C05 | **Settled** | Same as A02 | Stockability policy by type tied to A02 tests. |
| 2026-12-06 | PC-DEBT-B06 | **Pending local green** | `AttributeCombinationPolicy` + `VariantAttributeSupport` + `generateVariants` skip; test `ProductCatalogComboUniquenessB06Test` | Uniqueness of (template + ordered attribute value set) among active variants. |

## Next in recommended order

1. Confirm **PC-DEBT-B06** local Feature green → mark Settled
2. **PC-DEBT-I02** — broader flag policy matrix tests (partially covered by A02 test)
3. Remaining W1 attribute / matrix debts as prioritized

## Runtime note (2026-12-06)

Backend Docker bind = `/home/mehdi/hamareh/hamareherp` (see `DEV_ENVIRONMENT_RUNTIME_v1.0.md`).
