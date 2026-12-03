# Project Debt Register

**Document ID:** DEBT-REGISTER  
**SSOT for open project debts**  
**Version:** 2.7  
**Last updated:** 2026-12-03

> Closed debts retained with Status: CLOSED.  
> **Architecture correction path:** `Documentation_Contradiction_and_Correction_Path_v1.0.md`

---

## D. Master Data / Product (updated 2026-12-03)

| Debt ID | Title | Status |
|---------|-------|--------|
| DEBT-MD-001 | Dual ownership of product/item | **DESIGN-CLOSED** — code migration OPEN |
| DEBT-MD-002 | Missing Variant / Attribute / Packaging | **DESIGN-CLOSED** — implementation OPEN (ProductCatalog waves) |
| DEBT-MD-003 | Missing Bundle + Fulfillment Profile | **DESIGN-CLOSED** — implementation OPEN (W2) |
| DEBT-MD-004 | Module Entitlement + hard/soft dependency | **OPEN** (platform ADR still required) |
| DEBT-MD-005 | company_id on Layer 6 trade documents | **OPEN** (docs require it in Table Def v1.1; code not done) |
| DEBT-HOLD-W7 | Non-finance company operate isolation | **OPEN** |

### Meaning of DESIGN-CLOSED

Architecture SSOT no longer contradicts itself (ProductCatalog owns definition; tables and waves exist).  
Debt remains until **backend migration + tests** prove no dual item master and variant keys are live.

### DEBT-MD-001 detail

| Field | Value |
|-------|--------|
| Owner decision | ADR-MD-001 **Accepted**; Ownership Matrix v1.2; Boundary v2.3 |
| Doc remediation | Done 2026-12-03 |
| Code remediation | ProductCatalog W0; retire inv_items as master; C1–C5 in Correction Path |
| Status | DESIGN-CLOSED / code OPEN |

### DEBT-MD-002 / 003

| Field | Value |
|-------|--------|
| Owner decision | Model in ProductCatalog Table Def v1.0 + Capability Catalog |
| Code remediation | PC-W1 attributes/packaging; PC-W2 bundles |
| Status | DESIGN-CLOSED / implementation OPEN |

### DEBT-MD-004 — still OPEN

Platform-wide Module Entitlement (buy Sales without Inventory cleanly) needs its own ADR after ProductCatalog is in code.

### DEBT-MD-005 / HOLD-W7

Table Defs v1.1 **require** company_id; status stays OPEN until services enforce operate-by-company like Finance.

---

## Other index sections (unchanged summary)

Identity/Org residuals: see prior rows (DEBT-ID-009 PARTIAL, DEBT-ORG-001 PARTIAL, DEBT-ORG-012 OPEN, ceiling CLOSED, etc.).

---

## Document control

| Version | Date | Notes |
|---------|------|-------|
| 2.6 | 2026-12-03 | Registered DEBT-MD-001…005 |
| **2.7** | **2026-12-03** | **DESIGN-CLOSED** MD-001/002/003 after SSOT lock; Correction Path registered; MD-004/005 + HOLD-W7 remain OPEN for platform/code |
