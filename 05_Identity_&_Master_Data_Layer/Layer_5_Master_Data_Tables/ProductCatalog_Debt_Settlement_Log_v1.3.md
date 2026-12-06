# ProductCatalog Debt Settlement Log v1.3

- **Date:** 2026-12-06
- **Backend:** hamarehSaasErp `develop`
- **Parent:** Settlement Log v1.2 + Debt Register v1.0

## Settled this session (catalog-executable)

| Code | Title | Evidence |
|------|-------|----------|
| PC-DEBT-F01 | Company visibility scopes | `product_template_company_scopes` + API |
| PC-DEBT-F02 | Company-local SKU overlay | `product_variant_company_overlays` + resolve |
| PC-DEBT-F03 | Shared catalog + local extension | `catalog_share_mode` + extensions API |
| PC-DEBT-D01 | BOM versions from product UX | read-only MFG link APIs |
| PC-DEBT-D02 | Routing via production orders | read-only PO + routing |
| PC-DEBT-E03 | Quantity-break read from product | `quantity-breaks` / price-lines |
| PC-DEBT-B03 | Partial + async generate | offset/limit + `GenerateVariantsJob` (`async=1`) |
| PC-DEBT-B08 | Richer variant inherit | `inheritTemplateDefaults` in createVariant |
| PC-DEBT-G01/G02/H03 | Media / i18n / approval | prior wave |
| PC-DEBT-B06 | Combo uniqueness on create | persist attribute_values |

## Still outside Catalog-alone

| Code | Notes |
|------|-------|
| E01 / E03 UI | Front: product+price screens |
| B07 | CTO deferred |
| A11 | Won't do (ECO formal) |
| Queue worker ops | `queue:work` must run for async B03 |

## Verify

```bash
cd /home/mehdi/hamareh/hamareherp
git pull origin develop
docker compose exec app php artisan migrate
docker compose exec app php artisan test --filter=ProductCatalog
```
