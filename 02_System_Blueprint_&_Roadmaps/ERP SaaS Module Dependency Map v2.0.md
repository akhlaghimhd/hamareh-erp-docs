# ERP SaaS Module Dependency Map v2.3

- **Version:** 2.3
- **Last Updated:** 2026-12-03
- **Status:** Approved
- **Amendments:** ChannelPartner; Marketing; **ProductCatalog + Pricing (2026-12-03)**
- **Correction path:** Documentation_Contradiction_and_Correction_Path_v1.0.md

---

## 1. Purpose

روابط وابستگی Moduleها؛ جلوگیری از Circular Dependency و تعیین ترتیب توسعه.

Dependency فقط از بالا به پایین (یا event-based افقی بدون compile cycle).

## 2. Rules

- Marketing must **not** depend on PartnerLayer L3.
- ChannelPartner must **not** own Marketing lead tables.
- Sales must **not** own Lead SoR.
- **Product definition** only in **ProductCatalog**; Inventory/Sales/MFG depend on it (hard where goods apply).
- **Pricing** owns price lists; ProductCatalog does not store sell prices.

## 3. Foundation graph (excerpt)

```
IdentityCore, Organization, MasterData (lookups), DocumentManagement
        ↓
ProductCatalog  ←── Pricing
        ↓
Inventory, Sales, Purchase, Manufacturing
        ↓
Marketing, ChannelPartner  (collaborate via events)
        ↓
Accounting (consumes commercial/stock events)
```

## 4. Business dependencies

| Module | Depends on (hard/soft) |
|--------|------------------------|
| ProductCatalog | Organization (scope), Identity |
| Pricing | ProductCatalog (hard), Organization |
| Inventory | ProductCatalog (hard) |
| Sales / Purchase | ProductCatalog (hard for goods), Pricing (soft until live), Marketing (soft lead_id), Channel (soft) |
| Manufacturing | ProductCatalog (hard), Inventory (hard for issue/receipt) |
| Marketing | Organization, Identity; ProductCatalog soft; Sales/MFG/Channel via events |
| ChannelPartner | Organization, Identity; Marketing for leads; ProductCatalog soft (agreement scope) |
| Accounting | Events from Sales/Inventory/HR; not product master |

## 5. Development order (corrected 2026-12-03)

1. Identity + Organization stable  
2. **ProductCatalog W0**  
3. Inventory W0 (balances on variant)  
4. Sales/Purchase W0 (+ Pricing W0 optional parallel)  
5. Manufacturing W0  
6. Marketing W0 → W1 handoff  
7. ChannelPartner Phase 1  
8. Accounting bridges as needed  
9. Bundle expansion (Product W2 + Sales W2)  

## 6. Forbidden

- Physical FK across modules  
- Parallel product/item tables outside ProductCatalog  
- Circular compile-time module dependency  

## 7. Final statement

v2.2 omitted ProductCatalog node — **corrected in v2.3**. Older Dependency Map v1 is historical only.
