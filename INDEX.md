# 🏗️ HamarehERP Architecture Documentation Index

This repository contains the official architecture, database design, and technical standards for the HamarehERP SaaS Platform.

## ⚠️ Layer numbering SSOT

**Official layer numbers and code-module mapping:**  
[ADD_Layer_Module_Code_Mapping_v1.0](./02_System_Blueprint_&_Roadmaps/ADD_Layer_Module_Code_Mapping_v1.0.md)

Do **not** use superseded numbering (e.g. Identity as Layer 2 from older Blueprint drafts).

| Layer | Name | Primary code module |
|-------|------|---------------------|
| 1 | SaaS Platform Business | `SaasPlatform` |
| 2 | SaaS Admin | `SaasAdmin` |
| 3 | Partner & Affiliate | partner_layer |
| 4 | Identity & Access Core | `IdentityCore` |
| 5 | ERP Foundation | `Organization`, `MasterData`, `DocumentManagement` |
| 6 | ERP Business Modules | vertical modules |
| 7 | Extensions & Integrations | future |

## 📚 Documentation Map

### 1. Architecture Governance & Foundation
- [ERP SaaS Architecture Foundation Rules](./01_Architecture_Governance/ERP%20SaaS%20Architecture%20Foundation%20Rules.md)
- [ERP SaaS Shared Language](./01_Architecture_Governance/ERP%20SaaS%20Shared%20Language.md)
- [Naming Convention Standard](./01_Architecture_Governance/Naming%20Convention%20Standard.md)

### 2. System Blueprint & Roadmaps
- [**ADD Layer / Module / Code Mapping (SSOT)**](./02_System_Blueprint_&_Roadmaps/ADD_Layer_Module_Code_Mapping_v1.0.md)
- [**Project Debt Register v1.0 (SSOT بدهی‌ها)**](./02_System_Blueprint_&_Roadmaps/Project_Debt_Register_v1.0.md)
- [Consolidated Blueprint v2.1](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20Architecture%20Consolidated%20Blueprint%20v2.0.md)
- [Module Architecture Map v1.2+](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20Module%20Architecture%20Map%20v1.md)
- [Module Boundary Definition v2.1+](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20Module%20Boundary%20Definition%20v2.0.md)
- [Module Dependency Map v2.1+](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20Module%20Dependency%20Map%20v2.0.md)
- [System Architecture Blueprint](./02_System_Blueprint_&_Roadmaps/ERP%20SaaS%20System%20Architecture%20Blueprint.md)
- Other maps and roadmaps in [02_System_Blueprint_&_Roadmaps](./02_System_Blueprint_&_Roadmaps/)

### 3. Technical Infrastructure Standards
- [Backend Architecture](./03_Technical_Infrastructure_Standards/ERP%20SaaS%20Backend%20Architecture.md)
- [Frontend Architecture](./03_Technical_Infrastructure_Standards/ERP%20SaaS%20Frontend%20Architecture.md)
- [API & Event Architecture](./03_Technical_Infrastructure_Standards/)

### 4. SaaS Core Platform Layers (Database)
- [Layer 1: SaaS Platform Business](./04_SaaS_Core_Platform_Layers/Layer_1_SaaS_Platform_Business/Database%20Layer%201%20-%20SaaS%20Platform%20Business%20Layer.md)
- [Layer 2: SaaS Admin](./04_SaaS_Core_Platform_Layers/Layer_2_SaaS_Admin/Database%20Layer%202%20-%20SaaS%20Admin%20Layer.md)
- [Layer 3: Partner & Affiliate (SaaS platform only)](./04_SaaS_Core_Platform_Layers/Layer_3_Partner_Affiliate/Database%20Layer%203%20-%20Partner%20Layer.md)

### 5. Identity & Master Data / Foundation
- [Layer 4: Identity & Access Core](./05_Identity_&_Master_Data_Layer/Layer_4_Identity_Core/Database%20Layer%204%20-%20Identity%20%26%20Access%20Core.md)
- [Layer 5 Master Data](./05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/ERP%20SaaS%20Master%20Data%20Architecture%20Standard%20v1.1.md)
- [**ADR-ID-ORG-003 Holding Access Model & Delegated Admin (LOCKED)**](./05_Identity_&_Master_Data_Layer/ADR-ID-ORG-003_Holding_Access_Model_and_Delegated_Admin_v1.0.md)
- [ADR Competitive Upgrade Identity & Organization](./05_Identity_&_Master_Data_Layer/ADR_Competitive_Upgrade_Identity_Organization_v1.0.md)
- [ORG Smart Hierarchy Product Law](./05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/ORG_Smart_Hierarchy_Product_Law_v1.0.md)
- [ORG DDL Notes](./05_Identity_&_Master_Data_Layer/Layer_5_Master_Data_Tables/ORG_DDL_Notes_v1.1.md)

### 6. Vertical ERP Modules (Layer 6)
- [Workflow Engine](./06_Vertical_ERP_Modules/01_Workflow_Engine_Portal/)
- [Inventory & Logistics](./06_Vertical_ERP_Modules/02_Inventory_&_Logistics/)
- [Procurement & Sales](./06_Vertical_ERP_Modules/03_Procurement_&_Sales/)
- [Financial Accounting](./06_Vertical_ERP_Modules/04_Financial_Accounting/)
- [Manufacturing & Production](./06_Vertical_ERP_Modules/05_Manufacturing_&_Production/)
- [HR Module](./06_Vertical_ERP_Modules/06_HR_Module/)
- [Project Management](./06_Vertical_ERP_Modules/07_Project_Management_Module/)
- [**Channel Partner / Operational Agency**](./06_Vertical_ERP_Modules/08_Channel_Partner_Agency/) — not Layer 3; not Organization Branch
  - [ADD Architecture v1.0](./06_Vertical_ERP_Modules/08_Channel_Partner_Agency/ADD_Channel_Partner_Architecture_v1.0.md)
  - [Capability Matrix v1.0](./06_Vertical_ERP_Modules/08_Channel_Partner_Agency/Channel_Capability_Matrix_v1.0.md)
  - [Table Definitions v1.0](./06_Vertical_ERP_Modules/08_Channel_Partner_Agency/Channel_Table_Definitions_v1.0.md)
  - [Principal Interaction Rules v1.0](./06_Vertical_ERP_Modules/08_Channel_Partner_Agency/Channel_Principal_Interaction_Rules_v1.0.md)
- [**Marketing (CRM Lead domain)**](./06_Vertical_ERP_Modules/09_Marketing/) — SoR for Lead; ERP-centric not Marketing Cloud
  - [ADD Architecture v1.0](./06_Vertical_ERP_Modules/09_Marketing/ADD_Marketing_Architecture_v1.0.md)
  - [Capability Matrix v1.0](./06_Vertical_ERP_Modules/09_Marketing/Marketing_Capability_Matrix_v1.0.md)
  - [Table Definitions v1.0](./06_Vertical_ERP_Modules/09_Marketing/Marketing_Table_Definitions_v1.0.md)
  - [Messaging Channels v1.0](./06_Vertical_ERP_Modules/09_Marketing/Marketing_Messaging_Channels_v1.0.md)

---
*Last Updated: 2026-12-02*
