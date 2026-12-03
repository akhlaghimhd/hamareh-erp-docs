# Database Ownership Matrix v1.3

- **Version:** 1.3
- **Last Updated:** 2026-12-03
- **Status:** Approved
- **Aligned with:** ADR-MD-001, Boundary v2.3, Layer Mapping v1.6, Contradiction Resolution Register

---

## Rules

- One table → one owner module  
- No parallel product/item/lead masters  
- Logical UUID across modules only  

## SaaS core (conceptual)

Tenant, plans, platform admin → SaasPlatform / SaasAdmin.  
Identity RBAC tables → IdentityCore (`tenant_*` names in DB).

## Layer 5 Foundation

| Area | Owner |
|------|--------|
| Organization | Organization |
| Lookups (currency, country, UOM global, …) | MasterData |
| Business Partner (party identity) | MasterData / BP |
| Documents | DocumentManagement |
| **Product definition (template, variant, attribute, bundle, …)** | **ProductCatalog** |

## Layer 6 Business

| Area | Owner |
|------|--------|
| Stock / warehouse / movement | Inventory |
| Sales/Purchase documents | Sales / Purchase (lines → product_variant_id; party → business_partner_id) |
| “customers” commercial usage | Uses BP; no second party catalog |
| Manufacturing BOM/orders | Manufacturing |
| Lead / Opportunity / campaign | **Marketing** |
| Channel partner / agreement / commission | ChannelPartner |
| Price lists | **Pricing** |
| Accounting | Accounting |
| **Workflow engine** | **Workflow (L6 — not Foundation)** |
| HR / Project | HR / Project |

## Forbidden duplicates

Product tables outside ProductCatalog; Lead under Sales; users/roles outside Identity; stock definition as product master inside Inventory.

## Note on Matrix filename

File path may still say `v1.0`; **content version is 1.3**.

**Changelog v1.3:** Workflow explicitly L6; Business Partner SoR for party; Sales does not own parallel customers master.
