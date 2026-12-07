# ProductCatalog — RETURN POINT 2026-12-07

## Status
- **Backend PC-DEBT P0/P1:** settled (Feature tests green ~59 pass / 1 skip on last full run).
- **Frontend recovery wave:** closed.
- **Remaining now:** logical + functional testing by user (UI + API with real data / DemoSeeder).
- **Deferred UI (not blocking):** F02 company picker (UUID→select), Bundle components UI, quantity-break edit, template trash/restore list, matrix exclusions UI.

## Front (hamarehSaasErp-Front)
- Branch: `develop`
- **HEAD (return hash):** `b1d6c319bc945fdcd0a62fa15ef5644bddcdd1a4`
- Short: `b1d6c31`
- Key commits:
  - `00c202c` — wire company overlay F02 into VariantsPanel
  - `b1d6c31` — restore UTF-8 Persian strings in VariantsPanel (keep F02 overlay)

### Safe restore (if panel breaks again)
```powershell
cd E:\myProject\hamarehSaasErp-Front
git fetch origin
git checkout b1d6c31 -- src/modules/product-catalog/components/variants-panel.tsx
```

### Update local
```powershell
cd E:\myProject\hamarehSaasErp-Front
git fetch origin
git pull origin develop
git log ORIG_HEAD..HEAD --oneline
git diff --name-status ORIG_HEAD..HEAD
```

## Backend (hamarehSaasErp) — Linux runtime only
- Path: `/home/mehdi/hamareh/hamareherp` (Docker bind). Windows `E:\myProject\hamareherp` is parallel clone only.
- Demo seeder:
```bash
docker compose exec app php artisan db:seed --class=ProductCatalogDemoSeeder
```
- Regression:
```bash
cd /home/mehdi/hamareh/hamareherp
docker compose exec app php artisan test --filter=ProductCatalog
```

## What user should test now
1. List templates (search/sort/page).
2. Product detail tabs: overview save + dirty-guard, attributes matrix, variants CRUD + generate from matrix, soft-delete/restore, F02 overlay on edit, pricing + quantity breaks view, links.
3. Flag combinations (service/digital/stockable/manufacturable).
4. Tenant isolation smoke if multi-tenant demo available.

## Do not
- Full rewrite of `templates-list.tsx` or `variants-panel.tsx` without explicit ask.
- Expect Windows backend path to drive Docker (Linux path is SoT).

## Next after test feedback
Resume from this RETURN POINT; pick deferred UI item or fix bugs found in test.
