# HamarehERP Architecture Documentation Index

## Layer numbering SSOT

**Official mapping (v1.6):** [ADD_Layer_Module_Code_Mapping](./02_System_Blueprint_&_Roadmaps/ADD_Layer_Module_Code_Mapping_v1.0.md)

| Layer | Name | Primary code module |
|-------|------|---------------------|
| 1 | SaaS Platform Business | `SaasPlatform` |
| 2 | SaaS Admin | `SaasAdmin` |
| 3 | Partner & Affiliate (platform) | `PartnerLayer` |
| 4 | Identity & Access Core | `IdentityCore` |
| 5 | ERP Foundation | `Organization`, `MasterData`, `DocumentManagement`, **`ProductCatalog`** |
| 6 | ERP Business Modules | Inventory, Sales, MFG, Marketing, Channel, Finance, Workflow, **`Pricing`**, … |
| 7 | Extensions & Integrations | future |

## If documents disagree — read first

1. [**Documentation Contradiction Resolution Register v1.0**](./02_System_Blueprint_&_Roadmaps/Documentation_Contradiction_Resolution_Register_v1.0.md) ← **primary ruling list**
2. [Documentation Contradiction and Correction Path v1.0](./02_System_Blueprint_&_Roadmaps/Documentation_Contradiction_and_Correction_Path_v1.0.md)
3. [Commercial Modules Documentation Readiness Index v1.0](./02_System_Blueprint_&_Roadmaps/Commercial_Modules_Documentation_Readiness_Index_v1.0.md)

**Normative:** `product_variant_id`; Lead = Marketing; prices = Pricing; F4 Sanctum+DB scopes; RLS ENABLE+FORCE; old `item_id` DDL superseded.

## Governance / Blueprint / Tech / Layers

See folders `01_` … `07_`. Ownership Matrix content **v1.3**. Tenant Isolation **v1.2**. F4 = Layer 4 concern.

---
*Last Updated: 2026-12-03*
