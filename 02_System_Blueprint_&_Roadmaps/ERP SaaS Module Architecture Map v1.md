# ERP SaaS Module Architecture Map v1

- **Version:** 1.3
- **Last Updated:** 2026-12-02
- **Category:** System Blueprint & Roadmaps
- **Status:** Approved (aligned with ADD_Layer_Module_Code_Mapping_v1.5)
- **Source:** HamarehERP Architecture Documentation
- **Amendment:** ChannelPartner (2026-12-02); Marketing (2026-12-02)

---

__ERP SaaS Module Architecture Map v1.3__

__هدف:__ ساختار کلان ماژول‌ها، مرز مسئولیت، ترتیب توسعه.

**شماره‌گذاری لایه‌ها:** `ADD_Layer_Module_Code_Mapping_v1.0.md` (SSOT).

__1–2. اصول__

استقلال ماژول، عدم Coupling دیتابیس، Tenant Isolation — بدون تغییر.

__3. ساختار کلان لایه‌ها__

Layers 1–5 unchanged summary.

__Layer 6: ERP Business Modules__

1. Accounting & Finance  
2. Inventory & Warehouse  
3. Sales & Purchase (Procurement & Sales)  
4. Human Resource  
5. Manufacturing  
6. Project Management  
7. **Channel Partner / Operational Agency** (`ChannelPartner`)  
8. **Marketing** (`Marketing`) — Lead SoR, pipeline, activities, light campaign; P1–P3 capability matrix; messaging staged  

Docs:

- Channel: `06_Vertical_ERP_Modules/08_Channel_Partner_Agency/`  
- Marketing: `06_Vertical_ERP_Modules/09_Marketing/`

__Layer 7:__ Extensions; optional **Communication** (unified messenger inbox) if product requires Level D messaging.

__4. Cross cutting__ — Event architecture, versioned APIs, tenant-aware cache.

__5. ترتیب اجرا__

Phase 3 business modules include Marketing P1 before or in parallel with ChannelPartner P1 once lead API contract exists.

__6. قوانین تغییر__

ماژول جدید فقط با مالکیت داده، مرز، dependency و Tenant Isolation. تغییر شماره لایه فقط از طریق Amendment روی Layer Mapping ADD.
