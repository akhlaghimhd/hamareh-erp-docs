# ADD 05 Inventory Domain Architecture

- **Version:** 1.1
- **Last Updated:** 2026-12-03
- **Category:** Vertical ERP Modules
- **Status:** Approved (aligned)
- **Source:** HamarehERP Architecture Documentation
- **Alignment note (2026-12-03):** Product definition ownership moved to **ProductCatalog** (ADR-MD-001 Accepted, Boundary v2.3, Ownership Matrix v1.2). Inventory no longer owns Item Master Catalog. `inv_items` (or equivalent) is deprecated as definition source; stock balances, movements, batches and locations reference `product_variant_id` from ProductCatalog. This ADD remains valid for logistics and stock truth.

---

__سند معماری دامنه (Domain Architecture Document)__

__کد سند:__ ADD-05  
__عنوان:__ معماری کلان دامنه مدیریت انبار و لجستیک چندمستأجری  
__بخش بالادستی:__ 06_Technical_Architecture  
__وضعیت:__ Approved (aligned with ProductCatalog)

__۱. مرزبندی دامنه و موجودیت‌های اصلی (Domain Boundaries & Aggregates)__

ماژول انبار یک زیرسیستم کاملاً ایزوله در لایه بک‌اَند است. بر اساس اصول DDD و تصمیم ADR-MD-001:

- __تعریف محصول (Product Definition):__ متعلق به **ProductCatalog** است (ProductTemplate, ProductVariant, Attribute, Packaging, Kind flags, Bundle). Inventory حق ایجاد جدول موازی item/product ندارد.
- __هسته تراکنشی انبار (Logistics & Stock Truth):__ ردیابی مکان‌های فیزیکی (warehouses و locations)، موجودی (stock_balances)، رزرو، اسناد جابجایی (حواله، رسید، انتقال، انبارگردانی)، بچ و سریال. تمام این جداول به `product_variant_id` (مرجع منطقی) ارجاع می‌دهند.

__۲. توپولوژی و جریان عبور داده‌ها (Data Flow Architecture)__

[Sales / OrderManagement] ➔ ثبت سفارش  
             ↓ (رویداد منطقی)  
[Inventory] ➔ بررسی موجودی، رزرو، ایجاد سند لجستیک  
             ↓  
[PostgreSQL] ➔ ثبت با شرط tenant_id (+ company_id در اسناد عملیاتی)

ProductCatalog فقط تأمین‌کننده تعریف Variant است؛ Inventory مالک موجودی و حرکت است.

__۳. قوانین حاکمیتی و خطوط قرمز دیتابیس (Database Enforced Rules)__

1. __ایزوله‌سازی ۱۰۰٪ مستأجران:__ تمام جداول تراکنشی انبار ستون tenant_id دارند. ایندکس‌های یونیک ترکیبی با tenant_id.
2. __ارتباط غیرفیزیکی با ماژول‌های دیگر:__ هیچ Foreign Key فیزیکی به Sales، Purchase، Accounting یا ProductCatalog وجود ندارد. ارجاع فقط از طریق UUID منطقی (`product_variant_id`, `source_document_id`).
3. __دقت عددی:__ مقادیر تعداد و ارزش‌گذاری با NUMERIC(20,4).
4. __مالکیت تعریف کالا:__ ایجاد یا نگهداری جدول تعریف محصول در Inventory ممنوع است (DEBT-MD-001).

__۴. پترن اتصال به موتور گردش کار و تسک‌منیجر__

اسناد حساس (کسر و اضافات، حواله کالاهای گران‌قیمت) از طریق رویداد به Workflow ارجاع می‌شوند و تا تأیید، موجودی آزاد نمی‌شود.

__۵. وابستگی__

- Hard dependency on ProductCatalog (for Variant identity and stockable flag).
- Soft dependency from Sales (only when stockable products are used).

---

**Change log**

| Date       | Change |
|------------|--------|
| 2026-08-18 | Initial frozen version |
| 2026-12-03 | v1.1 – Product definition ownership clarified; Inventory limited to stock & logistics; aligned with ADR-MD-001 and Ownership Matrix v1.2 |
