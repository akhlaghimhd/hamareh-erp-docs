# نقطه بازگشت — ۲۰۲۶-۱۲-۰۴ شب (CET)

**زمان ثبت:** ۲۰۲۶-۱۲-۰۴ حدود ۱۹:۴۰ CET  
**دلیل ثبت:** توقف کار UI پس از بازیابی فایل‌های خراب‌شده؛ ادامه در جلسه بعد.

---

## ۱) وضعیت Git (تأییدشده روی remote)

| مخزن | شاخه | Commit سر | یادداشت |
|------|------|-----------|---------|
| **Front** `hamarehSaasErp-Front` | `develop` | `98e166d` | restore overview پس از placeholder push |
| **Backend** `hamarehSaasErp` | `develop` | (بدون تغییر در این نشست شب) | Commercial W0/W1 قبلی سبز |
| **Docs** `hamareh-erp-docs` | `main` | این commit | همین checkpoint |

### Front — اندازه فایل‌های حیاتی کاتالوگ (بعد از بازیابی)

| فایل | تقریبی | وضعیت |
|------|--------|--------|
| `product-detail.tsx` | ~11 KB | سالم — دکمه ذخیره کلیات در **هدر** |
| `product-overview-form.tsx` | ~20 KB | سالم — نسخه `99bc3cf`/`98e166d` (بدون bottom-save) |
| `templates-list.tsx` | ~17 KB | سالم — restore `50b1a89` |
| `product-pricing-panel.tsx` | ~40 KB | سالم |

**Commitهای بازیابی مهم Front:**

- `50b1a89` — restore templates-list
- `99bc3cf` / `98e166d` — restore product-overview-form
- `77bb623` — header save روی product-detail
- **اجتناب از:** `f1d88e9` (خالی کردن فایل‌ها)، `2978c61` (PLACEHOLDER)

---

## ۲) کار انجام‌شده تا قبل از حادثه (هنوز معتبر)

### بک‌اند (جلسه‌های قبل — Feature تست سبز)

ProductCatalog W0/W1 Attribute، Inventory W0+رزرو، Sales/PO variant، Pricing W0، Manufacturing W0/W1، Marketing W0/W1، ChannelPartner P1+commission.

### فرانت کاتالوگ محصول

- صفحه لیست قالب + جزئیات با تب‌ها: کلیات / ویژگی‌ها / واحد فروش / قیمت
- Attribute matrix + Variants panel (جدول، سطل، bulk، گالری محلی)
- Pricing panel: شرکت، لیست قیمت، پله تعداد، bulk dialog، سورت/صفحه‌بندی
- Overview form: دو ستونه، tooltip، دسته inline، dirty dialog سیستمی

---

## ۳) کارهای باز (اولویت برای جلسه بعد — یکی‌یکی)

1. **ذخیره کلیات پایین فرم** (الان فقط هدر) — بدون بازنویسی کل فایل
2. **خروجی اکسل / PDF تب قیمت**
3. **جدول لیست کاتالوگ:** سورت ستون، فیلتر دسته، ستون واحد/قابلیت‌ها
4. بهبودهای UX باقی‌مانده طبق بازخورد کاربر

**قانون جلسه بعد:** یک فایل در هر مرحله؛ بعد از push اندازه فایل روی remote چک شود؛ هیچ محتواى آزمایشی/PLACEHOLDER.

---

## ۴) دستور برگشت لوکال

```powershell
# Front
cd E:\\myProject\\hamarehSaasErp-Front
git fetch origin
git checkout develop
git pull origin develop
git log -3 --oneline
# انتظار: 98e166d در نوک develop

# Docs (اختیاری)
cd E:\\path\\to\\hamareh-erp-docs
git fetch origin
git pull origin main
```

Hard refresh مرورگر بعد از `pnpm dev`.

---

## ۵) برچسب پیشنهادی (اختیاری — لوکال کاربر)

```powershell
cd E:\\myProject\\hamarehSaasErp-Front
git tag -a checkpoint/ui-catalog-stable-2026-12-04-evening -m "stable after restore overview/templates; stop for night"
git push origin checkpoint/ui-catalog-stable-2026-12-04-evening
```

---

**خلاصه یک خطی:** کاتالوگ UI قابل استفاده است؛ شب با بازیابی git بسته شد؛ سه بهبود (ذخیره پایین / export قیمت / سورت لیست) برای جلسه بعد.
