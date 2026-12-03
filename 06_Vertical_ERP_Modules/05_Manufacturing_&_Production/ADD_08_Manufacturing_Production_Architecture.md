# ADD 08 Manufacturing Production Architecture

- **Version:** 1.1
- **Last Updated:** 2026-12-03
- **Category:** Vertical ERP Modules
- **Status:** Approved (aligned)
- **Source:** HamarehERP Architecture Documentation
- **Alignment note (2026-12-03):**
  - Product definition is owned by **ProductCatalog** (ADR-MD-001).
  - BOM components and finished goods reference **`product_variant_id`** (logical UUID), not Inventory `items`.
  - Manufacturing consumes `is_manufacturable` flag and attributes from ProductCatalog; it does not own product master data.
  - company_id required on production orders for Holding isolation.
  - See ProductCatalog Domain Architecture & Shared Boundaries v1.0 and Table Definitions v1.0.

---

__سند معماری دامنه (Domain Architecture Document)__

__کد سند:__ ADD-08  
__عنوان:__ معماری کلان دامنه مدیریت تولید، درختواره مواد (BOM) و کارگاه‌های ساخت چندمستأجری  
__بخش بالادستی:__ 06_Technical_Architecture  
__وضعیت:__ Approved (aligned with ProductCatalog)

__۱. مرزبندی دامنه و موجودیت‌های اصلی__

ماژول تولید مسئولیت تبدیل مواد به محصول نهایی را دارد و به دو کانتکست عملیاتی تقسیم می‌شود:

- __مهندسی ساخت (Design & Engineering):__ BOM نسخه‌بندی‌شده، Work Centers، Routing.  
  اجزاء BOM و کالای نهایی = `product_variant_id` از ProductCatalog.
- __اجرای کارگاه (Shop Floor Execution):__ Production Order، Work Order، مصرف واقعی مواد، رسید محصول/نیمه‌ساخته به انبار، ضایعات، co/by-product.

**مالکیت‌های خارج از این ماژول:**
- تعریف محصول / Variant / Attribute → ProductCatalog  
- موجودی و رزرو مواد → Inventory  
- سفارش فروش محرک → Sales / OrderManagement

__۲. جریان داده__

[Sales Order / MRP] → نیاز تولید  
→ Production Order (با product_variant_id کالای نهایی + company_id)  
→ رزرو مواد از Inventory (رویداد ناهمگام)  
→ اجرای Work Orders روی Work Centers  
→ ثبت مصرف / ضایعات / رسید  
→ به‌روزرسانی موجودی Inventory

__۳. قوانین حاکمیتی__

1. tenant_id روی تمام جداول؛ ایندکس یکتا ترکیبی با tenant_id.  
2. بدون Foreign Key فیزیکی به Sales، Purchase، Accounting یا ProductCatalog — فقط UUID منطقی.  
3. NUMERIC(20,4) برای مقادیر BOM، مصرف و ضایعات.  
4. FKهای داخلی ماژول ON DELETE RESTRICT.  
5. فقط محصولاتی که در ProductCatalog فلگ `is_manufacturable` دارند می‌توانند موضوع BOM / Production Order باشند.

__۴. تعامل با Workflow__

نسخه جدید BOM یا تغییر مهندسی از مسیر Workflow تأیید می‌شود؛ تا تأیید، صدور Production Order روی آن نسخه مجاز نیست.

__۵. وابستگی__

- Hard dependency on ProductCatalog (variant identity + manufacturable flag).  
- Hard dependency on Inventory for material reservation and receipt of finished goods.  
- Soft dependency on Sales (demand signal).

---

**Change log**

| Date       | Change |
|------------|--------|
| 2026-08-18 | Initial frozen version |
| 2026-12-03 | v1.1 – ProductCatalog ownership; product_variant_id; company_id; dependency matrix |
