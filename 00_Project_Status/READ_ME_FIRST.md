# READ ME FIRST — نقطه بازگشت جاری

**آخرین به‌روزرسانی محیط اجرا:** 2026-12-06 — `DEV_ENVIRONMENT_RUNTIME_v1.0.md`

| چه | کجا |
|----|-----|
| **مسیر اجرای بک‌اند (قفل)** | `00_Project_Status/DEV_ENVIRONMENT_RUNTIME_v1.0.md` |
| بدهی کاتالوگ محصول | `05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/ProductCatalog_Debt_Register_v1.0.md` |
| Settlement بدهی کاتالوگ | `ProductCatalog_Debt_Settlement_Log_v1.0.md` (همان لایه) |
| Checkpoint شب ۲۰۲۶-۱۲-۰۴ | `PROGRESS_CHECKPOINT_2026-12-04_EVENING.md` |
| Front develop بازگشت امن | commit `08dfdba` (densify); list base `6fae0fb` |

---

## بک‌اند — از ۲۰۲۶-۱۲-۰۶

| مورد | مقدار |
|------|--------|
| مسیر اجرای Docker / Git روزمره | **`/home/mehdi/hamareh/hamareherp`** (لینوکس/WSL) |
| `E:\myProject\hamareherp` | کلون موازی ویندوز — **منبع اجرای کانتینر نیست** |
| bind واقعی کانتینر | `/home/mehdi/hamareh/hamareherp` → `/var/www/html` |

```bash
cd /home/mehdi/hamareh/hamareherp
git fetch origin
git pull origin develop
git log ORIG_HEAD..HEAD --oneline
git diff --name-status ORIG_HEAD..HEAD
```

جزئیات کامل و علت حادثه سیدر: **`DEV_ENVIRONMENT_RUNTIME_v1.0.md`**.

---

## فرانت (هنوز مسیر ویندوز مگر بعداً منتقل شود)

```powershell
cd E:\myProject\hamarehSaasErp-Front
git fetch origin
git pull origin develop
git log ORIG_HEAD..HEAD --oneline
git diff --name-status ORIG_HEAD..HEAD
```

اگر `templates-list.tsx` خراب شد:

```powershell
git checkout 08dfdba -- src/modules/product-catalog/pages/templates-list.tsx
```
