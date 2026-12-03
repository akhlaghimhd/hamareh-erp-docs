# گزارش پیشرفت و وضعیت — HamarehERP
**Checkpoint:** ۲۰۲۶-۱۲-۰۴ · شاخه `develop`

---

## ۱) آخرین جایی که بودیم

| موضوع | وضعیت |
|--------|--------|
| **کار جاری** | UI کاتالوگ محصول تا حد W0 API (قالب کامل‌تر + مدیریت Variant) |
| **تصمیم UI** | به‌جای thin روی همه ماژول‌ها، هر صفحه را عمق بدهیم؛ اول **کاتالوگ محصول** |
| **الگوی UI** | هم‌تراز صفحه «کاربران سازمان»: جدول + فیلتر + Drawer راست + Toast + مجوز + Confirm حذف |
| **مسدودکنندهٔ درک کاربر** | فرم قالب ≠ کل محصول؛ رنگ/سایز/قیمت روی **Variant** و **Pricing** است |
| **لوکال فرانت** | `git log -1` = `02e3eb2` — کد آمده؛ اگر UI عوض نشد → restart `pnpm dev` + hard refresh |

---

## ۲) بک‌اند (`hamarehSaasErp` / develop)

**شاخه checkpoint:** `checkpoint/commercial-core-w0w1-2026-12-04`  
**Commit:** `7fc9a547d452b2566687c15604bf39b368e44759`  
*(آخرین روی develop در زمان ثبت: GET list سفارش فروش)*

### موج تجاری تکمیل‌شده (تست Feature سبز در جلسات قبل)

| ماژول | موج | یادداشت |
|--------|-----|---------|
| ProductCatalog | W0 | template / variant / category · RLS |
| Inventory | W0 + رزرو W1 | warehouse, stock, reservation |
| ProcurementSales | variant + company_id | SO confirm/reserve، delivery consume، PO/receipt |
| Pricing | W0 | price list + resolve |
| Manufacturing | W0/W1 | BOM، release reserve، complete |
| Marketing | W0/W1 | lead، activity، qualify + outbox |
| ChannelPartner | P1 + W1 | partner، agreement، commission on invoice |

### مسیر بعدی منطقی بک‌اند (هنوز باز)

- Attribute / ماتریس ویژگی ساخت‌یافته روی Variant  
- اتصال صریح قیمت به UI فروش  
- تکمیل list API برای ماژول‌هایی که فقط POST دارند (MFG، Channel) در صورت نیاز UI عمیق  

---

## ۳) فرانت (`hamarehSaasErp-Front` / develop)

**شاخه checkpoint:** `checkpoint/ui-product-catalog-2026-12-04`  
**Commit:** `02e3eb2e41fa19f2736274986689ecd126e0ce9d`

### صفحات / hubها

| مسیر | عمق | توضیح |
|------|------|--------|
| `/dashboard/product-catalog` | **در حال تکمیل (اولویت)** | لیست قالب + فرم غنی + `VariantsSheet` (CRUD SKU) |
| `/dashboard/inventory` | نازک+select شرکت | انبار / موجودی |
| `/dashboard/sales` | نازک+select | سفارش فروش + تأیید |
| `/dashboard/marketing` | نازک | lead |
| `/dashboard/pricing` | نازک | list / item / resolve |
| `/dashboard/manufacturing` | نازک | BOM → PO → release → complete |
| `/dashboard/channel` | نازک | شریک / قرارداد / کمیسیون |
| Identity / Organization / Finance | بالغ‌تر | الگوی مرجع UI |

### فایل‌های کلیدی کاتالوگ

- `src/modules/product-catalog/pages/templates-list.tsx`  
- `src/modules/product-catalog/components/variants-sheet.tsx`  
- `src/modules/product-catalog/services/product-catalog-service.ts`  
- `src/modules/product-catalog/services/paths.ts`  
- `src/shared/commercial/lookups.ts` · `EntitySelect.tsx`  

---

## ۴) مدل محصول (یادآوری برای ادامه)

```
Template (چیستی + پرچم‌ها)
  └── Variant / SKU (واحد فروش، موجودی، قیمت)
        └── فعلاً: SKU + name_override (مثلاً RED-42)
        └── بعداً: Attribute matrix (رنگ×سایز ساخت‌یافته)
Pricing → unit price روی product_variant_id
Inventory / Sales → فقط variant_id
```

---

## ۵) کارهای باز — اولویت پیشنهادی بعد از برگشت

1. **تأیید بصری UI کاتالوگ** (فیلتر + آیکن لایه‌ها + ثبت Variant) پس از restart فرانت  
2. در صورت کمبود مجوز: seed و اختصاص `product-catalog.template.*` و `product-catalog.variant.*`  
3. اتصال **قیمت** به variant از UI (یا deep link به Pricing)  
4. عمق‌دهی **انبار** سپس **فروش** با همان الگوی DataTable/Drawer  
5. Attribute (نیاز طراحی/API اگر در W0 کامل نیست)  

---

## ۶) مسیرهای لوکال کاربر

| نقش | مسیر تقریبی |
|-----|----------------|
| فرانت | `E:\myProject\hamarehSaasErp-Front` |
| بک‌اند | `E:\myProject\hamareherp` |
| بک‌آپ subtree | `E:\ERP- Backup\ERPBackup` |

---

## ۷) دستور ادامه برای عامل

1. بخوان: `artifacts/READ_ME_FIRST.md` + این فایل (یا `00_Project_Status/` در docs)  
2. `git fetch` روی Front/Backend develop و تطبیق با شاخه‌های checkpoint  
3. ادامه از **تأیید/پالایش UI کاتالوگ** یا موردی که کاربر بگوید  
4. قوانین: `AGENTS.md` / rules پروژه؛ کامیت انگلیسی؛ گزارش فارسی؛ `docker compose exec app` برای artisan  

---

*نقطه بازگشت کد = شاخه‌های `checkpoint/...` روی GitHub (و همان commit روی develop در زمان ثبت).*
