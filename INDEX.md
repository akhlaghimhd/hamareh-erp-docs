# HamarehERP Architecture Documentation Index

## Layer numbering SSOT

**Official mapping:** [ADD_Layer_Module_Code_Mapping_v1.0](./02_System_Blueprint_&_Roadmaps/ADD_Layer_Module_Code_Mapping_v1.0.md)

| Layer | Name | Primary code module |
|-------|------|---------------------|
| 1 | SaaS Platform Business | `SaasPlatform` |
| 2 | SaaS Admin | `SaasAdmin` |
| 3 | Partner & Affiliate (platform) | `PartnerLayer` |
| 4 | Identity & Access Core | `IdentityCore` |
| 5 | ERP Foundation | `Organization`, `MasterData`, `DocumentManagement`, **`ProductCatalog`**, **`Pricing`** |
| 6 | ERP Business Modules | Inventory, Sales, MFG, Marketing, Channel, Finance, … |
| 7 | Extensions & Integrations | future |

## If documents disagree — read first

- [**Documentation Contradiction and Correction Path v1.0**](./02_System_Blueprint_&_Roadmaps/Documentation_Contradiction_and_Correction_Path_v1.0.md)
- [**Commercial Modules Documentation Readiness Index v1.0**](./02_System_Blueprint_&_Roadmaps/Commercial_Modules_Documentation_Readiness_Index_v1.0.md)

**Normative rules after 2026-12-03:** product key = `product_variant_id`; Lead SoR = Marketing; prices = Pricing module; old `item_id` DDL = superseded.

## 1. Governance

- [Foundation Rules](./01_Architecture_Governance/ERP%20SaaS%20Architecture%20Foundation%20Rules.md)
- [Shared Language](./01_Architecture_Governance/ERP%20SaaS%20Shared%20Language.md)
- [Naming Convention](./01_Architecture_Governance/Naming%20Convention%20Standard.md)

## 2. Blueprint & debts

- [Boundary Definition v2.3](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20Module%20Boundary%20Definition%20v2.0.md)
- [Dependency Map v2.3](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20Module%20Dependency%20Map%20v2.0.md)
- [Project Debt Register v2.7](./02_System_Blueprint_&_Roadmaps/Project_Debt_Register_v1.0.md)
- Backend Closure L1–L6: historical legacy scope — interpret via Correction Path

## 3. Technical standards

[03_Technical_Infrastructure_Standards](./03_Technical_Infrastructure_Standards/)

## 4. SaaS layers 1–3

[04_SaaS_Core_Platform_Layers](./04_SaaS_Core_Platform_Layers/)

## 5. Identity, Org, Product, Pricing

- [05_Identity_&_Master_Data_Layer](./05_Identity_&_Master_Data_Layer/) — Identity, Holding ADRs, Ownership Matrix v1.2
- **ProductCatalog:** ADR-MD-001, Domain Architecture, Table Def v1.0, Capability Catalog under `Layer_5_Master_Data_Tables/`
- **Pricing:** ADR-MD-002 + [10_Pricing](./06_Vertical_ERP_Modules/10_Pricing/)

## 6. Vertical modules — commercial SSOT

| Module | SSOT |
|--------|------|
| Inventory | ADD-05 v1.1, Table Def **v1.1**, Capability Catalog |
| Sales/Purch | ADD-06 v1.1, Table Def **v1.1**, Capability Catalog (Aug file superseded) |
| Manufacturing | ADD-08 v1.1, Table Def **v1.1**, Capability Catalog |
| Marketing | ADD + Table Def **v1.1** + Capability Catalog |
| Channel | ADD v1.2 + Wave Plan + Matrix + Tables |
| Finance | ADR-FIN-* + FIN Capability Catalog |
| HR / Project | Table skeletons only |

---
*Last Updated: 2026-12-03*
