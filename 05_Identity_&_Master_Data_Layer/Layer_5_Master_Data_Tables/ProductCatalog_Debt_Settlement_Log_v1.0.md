# ProductCatalog Debt Settlement Log v1.0

Companion to `ProductCatalog_Debt_Register_v1.0.md`.  
Update this log on every settlement; then reflect Status in the register index when practical.

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | `hamarehSaasErp` develop commit `30257117c507e350def42e7a4480d86f337b38b5` — file `database/seeders/ProductCatalogDemoSeeder.php` | Demo tenant catalog: categories, COLOR/SIZE/MATERIAL, templates A–L + lifecycle samples, apparel 3×4 matrix, batch/serial samples. Idempotent by code/SKU. |
| 2026-12-06 | PC-DEBT-H06 | **Settled** (pending local green test) | develop: service `b4b5e97` + controller `0079e3d` + test `dff9b02` (`ProductCatalogListPaginationH06Test`) | `listTemplates` now server-side page/per_page/q/category/lifecycle/is_active/sort/direction; API returns `data` + `meta`. Default per_page=25, max 100. |

## Next in recommended order

1. **PC-DEBT-A02** + **PC-DEBT-C05** — flag validation + stockability policy
2. **PC-DEBT-B06** — attribute combination uniqueness
3. **PC-DEBT-I02** — Feature tests for flag policy matrix

## How to run I01 on local (Linux runtime)

```bash
cd /home/mehdi/hamareh/hamareherp
docker compose exec app php artisan db:seed --class=ProductCatalogDemoSeeder
```

Optional env: `DEMO_TENANT_ID=<uuid>` (defaults to TenantSeeder demo tenant).

## How to test H06

```bash
cd /home/mehdi/hamareh/hamareherp
git pull origin develop
docker compose exec app php artisan test --filter=ProductCatalogListPaginationH06Test
```
