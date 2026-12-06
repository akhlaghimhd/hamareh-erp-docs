# ProductCatalog Debt Settlement Log v1.0

Companion to `ProductCatalog_Debt_Register_v1.0.md`.  
Update this log on every settlement; then reflect Status in the register index when practical.

| Date | Code | Status | Evidence | Notes |
|------|------|--------|----------|-------|
| 2026-12-06 | PC-DEBT-I01 | **Settled** | `hamarehSaasErp` develop commit `30257117c507e350def42e7a4480d86f337b38b5` — file `database/seeders/ProductCatalogDemoSeeder.php` | Demo tenant catalog: categories, COLOR/SIZE/MATERIAL, templates A–L + lifecycle samples, apparel 3×4 matrix, batch/serial samples. Idempotent by code/SKU. |

## Next in recommended order

1. **PC-DEBT-H06** — server-side list pagination/filter/sort
2. **PC-DEBT-A02** + **PC-DEBT-C05** — flag validation + stockability policy
3. **PC-DEBT-B06** — attribute combination uniqueness

## How to run I01 on local

```bash
docker compose exec app php artisan db:seed --class=ProductCatalogDemoSeeder
```

Optional env: `DEMO_TENANT_ID=<uuid>` (defaults to TenantSeeder demo tenant).
