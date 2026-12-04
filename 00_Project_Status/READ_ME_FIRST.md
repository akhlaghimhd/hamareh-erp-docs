# READ ME FIRST — نقطه بازگشت جاری

**آخرین checkpoint:** `00_Project_Status/PROGRESS_CHECKPOINT_2026-12-04_EVENING.md`

| چه | کجا |
|----|-----|
| وضعیت شب ۲۰۲۶-۱۲-۰۴ | `PROGRESS_CHECKPOINT_2026-12-04_EVENING.md` |
| Checkpoint صبح/روز | `PROGRESS_CHECKPOINT_2026-12-04.md` |
| Front develop سر | commit `98e166d` (restore overview) |
| کار بعدی | ذخیره پایین فرم کلیات → export قیمت → سورت جدول کاتالوگ |

```powershell
cd E:\\myProject\\hamarehSaasErp-Front
git pull origin develop
git log -1 --oneline
```

اگر `product-overview-form.tsx` یا `templates-list.tsx` خالی شد:

```powershell
git checkout 98e166d -- src/modules/product-catalog/pages/product-overview-form.tsx
git checkout 50b1a89 -- src/modules/product-catalog/pages/templates-list.tsx
```
