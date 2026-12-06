# ProductCatalog Debt Settlement Log v1.2

- **Date:** 2026-12-06
- **Backend suite:** ProductCatalog Feature tests **50 passed, 1 skipped** (after B06 fix)
- **Parent:** Settlement Log v1.1 + Debt Register v1.0

## Newly settled this wave

| Code | Title | Evidence |
|------|-------|----------|
| PC-DEBT-B06 | Combo uniqueness on createVariant | Persist `attribute_values` + assertUniqueOnTemplate |
| PC-DEBT-G01 | Media policy | `ProductMediaPolicy` + `GET media-catalog` |
| PC-DEBT-G02 | Translations | `product_template_translations` + sync API |
| PC-DEBT-H03 | Approval workflow (catalog) | statuses + request/approve/reject API |

## Still blocked / deferred (not Catalog-alone)

| Code | Status |
|------|--------|
| F01–F03 | Blocked — Holding |
| D01–D02 | Blocked — Manufacturing |
| D03–D04, A11, B07 | Deferred / Won't Do now |
| E01–E03, E05 | Pricing / Holding |
| B03 async job | Needs queue infra (helper exists) |

## Verify

```bash
cd /home/mehdi/hamareh/hamareherp
git pull origin develop
docker compose exec app php artisan migrate
docker compose exec app php artisan test --filter=ProductCatalog
```
