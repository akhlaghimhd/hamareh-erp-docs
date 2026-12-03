# ADD: Layer Numbering & Code Module Mapping

- **Version:** 1.6
- **Last Updated:** 2026-12-03
- **Category:** System Blueprint & Roadmaps
- **Status:** Locked
- **Project:** HamarehERP SaaS Platform

---

## 1. Purpose

SSOT for official layer numbers, names, and code module mapping.

---

## 2. Official Layer Model (Locked)

| Layer | Official name | Code module(s) | Responsibility |
|-------|---------------|----------------|----------------|
| **1** | SaaS Platform Business | `SaasPlatform` | Tenant, plans, subscription, platform billing |
| **2** | SaaS Admin | `SaasAdmin` | Platform admin IAM, audit, settings, support |
| **3** | Partner & Affiliate | `PartnerLayer` | **SaaS platform** partner network only |
| **4** | Identity & Access Core | `IdentityCore` | User, role, permission, scope, membership |
| **5** | ERP Foundation | `Organization`, `MasterData`, `DocumentManagement`, **`ProductCatalog`** | Org, shared lookups, documents, **product definition** |
| **6** | ERP Business Modules | `Accounting`, `ProcurementSales`, `Manufacturing`, `HrManagement`, `ProjectManagement`, `Inventory`, `Workflow`, `ChannelPartner`, `Marketing`, **`Pricing`** | Verticals + workflow + channel + CRM + price lists |
| **7** | Extensions & Integrations | future | BI, mobile, Communication inbox |

### Layer 5 sub-modules

| Sub-domain | Code module |
|------------|-------------|
| Organization | `App\Modules\Organization` |
| Master Data (lookups, Business Partner) | `App\Modules\MasterData` |
| Document Management | `App\Modules\DocumentManagement` |
| **ProductCatalog** | `App\Modules\ProductCatalog` |

### Layer 6 notes

- **Workflow** = L6 (not Foundation).
- **ChannelPartner** = tenant product agencies; ≠ L3 PartnerLayer; ≠ Branch.
- **Marketing** = Lead SoR.
- **Pricing** = price lists on `product_variant_id`; not product master.

---

## 3. Database split (logical)

| Logical DB | Layers |
|------------|--------|
| `hamareh_saas_core` | 1–4 |
| `hamareh_erp_tenants` | 5–6 |

Physical deploy may be one PostgreSQL instance.

---

## 4. Deprecated aliases

Identity ≠ L2; Foundation ≠ L3; Workflow ≠ L5 future; agency ≠ L3/Branch; Lead ≠ permanent Sales ownership; product master ≠ Inventory.

---

## 5. Final map

```
L1 SaasPlatform
L2 SaasAdmin
L3 PartnerLayer (platform only)
L4 IdentityCore
L5 Organization + MasterData + DocumentManagement + ProductCatalog
L6 Accounting + Sales/Purch + MFG + HR + Project + Inventory
   + Workflow + ChannelPartner + Marketing + Pricing
L7 future
```

**Locked v1.6 — 2026-12-03**
