# ADD 06 Procurement Sales Architecture

- **Version:** 1.1
- **Last Updated:** 2026-12-03
- **Category:** Vertical ERP Modules
- **Status:** Approved (aligned)
- **Source:** HamarehERP Architecture Documentation
- **Alignment note (2026-12-03):**
  - Product definition owned by **ProductCatalog** (ADR-MD-001). Sales order lines reference `product_variant_id` (logical UUID), not inv_items.
  - Lead / Opportunity owned by **Marketing** (Boundary v2.2+). Sales consumes conversion events only.
  - company_id required on all commercial documents (Holding isolation).
  - Bundle expansion into fulfillment lines is responsibility of OrderManagement / Sales orchestration.

---

__سند معماری دامنه (Domain Architecture Document)__

__کد سند:__ ADD-06  
__عنوان:__ معماری کلان دامنه خرید، فروش و بازرگانی چندمستأجری  
__بخش بالادستی:__ 06_Technical_Architecture  
__وضعیت:__ Approved (aligned)

__۱. مرزبندی دامنه و موجودیت‌های اصلی__

ماژول خرید و فروش مسئول چرخه‌های تجاری و اسناد بازرگانی است:

- __چرخه فروش:__ پیش‌فاکتور، سفارش فروش، فاکتور فروش.  
- __چرخه خرید:__ درخواست خرید، سفارش خرید، رسید/فاکتور خرید.

**مالکیت‌های خارج از این ماژول:**
- تعریف محصول → ProductCatalog  
- Lead / Opportunity → Marketing  
- موجودی و لجستیک → Inventory  
- قیمت‌گذاری پیشرفته → Pricing (planned)

__۲. قوانین حاکمیتی__

1. کنترل سقف اعتبار قبل از فاکتور نهایی. مبالغ NUMERIC(20,4).
2. ایزوله‌سازی tenant_id + company_id روی اسناد عملیاتی.
3. بدون Foreign Key فیزیکی به Inventory، Accounting یا ProductCatalog. فقط مرجع منطقی `product_variant_id`.
4. شماره اسناد یکتا در محدوده tenant (و در صورت نیاز company).
5. Bundleها در زمان سفارش به خطوط fulfillment شکسته می‌شوند و هر خط به ماژول مسئول خود (Inventory / Service / License / Subscription) هدایت می‌شود.

__۳. اتصال به Workflow و پورتال__

اسناد نیازمند تأیید از طریق Workflow تسک می‌گیرند. پورتال خارجی فقط داده‌های مربوط به business_partner_id خود را می‌بیند.

---

**Change log**

| Date       | Change |
|------------|--------|
| 2026-08-18 | Initial frozen version |
| 2026-12-03 | v1.1 – ProductCatalog ownership, Marketing Lead ownership, company_id, bundle expansion note |
