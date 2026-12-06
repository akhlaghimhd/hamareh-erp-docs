# READ ME FIRST — نقطه بازگشت جاری

**آخرین checkpoint:** `00_Project_Status/PROGRESS_CHECKPOINT_2026-12-04_EVENING.md`

| چه | کجا |
|----|-----|
| وضعیت شب ۲۰۲۶-۱۲-۰۴ | `PROGRESS_CHECKPOINT_2026-12-04_EVENING.md` |
| Checkpoint صبح/روز | `PROGRESS_CHECKPOINT_2026-12-04.md` |
| **بدهی کاتالوگ محصول (جدید)** | `05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/ProductCatalog_Debt_Register_v1.0.md` |
| Front develop سر (بازگشت امن) | commit `08dfdba` (densify spacing); list base `6fae0fb` |
| کار بعدی پیشنهادی | سیدر دمو کاتالوگ `PC-DEBT-I01` → سپس تسویه بدهی‌های P0 |

```powershell
cd E:\\myProject\\hamarehSaasErp-Front
git fetch origin
git pull origin develop
git log ORIG_HEAD..HEAD --oneline
git diff --name-status ORIG_HEAD..HEAD
```

اگر `templates-list.tsx` خراب شد (بازنویسی ناخواسته):

```powershell
git checkout 08dfdba -- src/modules/product-catalog/pages/templates-list.tsx
# یا ابزار catalog-list-upgrade — بدون بازنویسی کامل بدون اجازه صریح
```
