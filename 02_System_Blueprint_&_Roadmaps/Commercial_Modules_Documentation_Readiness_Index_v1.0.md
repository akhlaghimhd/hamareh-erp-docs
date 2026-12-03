# Commercial Modules Documentation Readiness Index v1.0

- **Date:** 2026-12-03
- **Status:** Locked for implementation planning
- **Purpose:** Single map of what is complete so code can proceed **without guessing** for Product → Inventory → Sales → Manufacturing → Marketing → Channel → Pricing

---

## Readiness legend

| Level | Meaning |
|-------|---------|
| **R1** | Architecture + ownership locked |
| **R2** | Tables + capability/wave + events/permissions |
| **R3** | Consumer ADDs aligned |
| **READY** | R1+R2+R3 — implement W0 from docs only |

---

## Module status

| Module | R1 | R2 | R3 | Overall | Primary docs |
|--------|----|----|----|---------|--------------|
| **ProductCatalog** | Yes | Yes | Yes | **READY** | ADR-MD-001, Domain Architecture, Table Def v1.0, Capability Catalog |
| **Pricing** | Yes | Yes | Yes | **READY (W0)** | ADR-MD-002, Pricing Capability+Tables v1.0 |
| **Inventory** | Yes | Yes | Yes | **READY** | ADD-05 v1.1, Table Def v1.1, Capability Catalog |
| **Sales / Procurement** | Yes | Yes | Yes | **READY** | ADD-06 v1.1, Table Def v1.1, Capability Catalog |
| **Manufacturing** | Yes | Yes | Yes | **READY** | ADD-08 v1.1, Table Def v1.1, Capability Catalog |
| **Marketing** | Yes | Yes | Yes | **READY** | ADD v1.0, Table Def v1.1, Capability Catalog, Matrix |
| **Channel Partner** | Yes | Partial* | Yes | **READY for P1 design** | ADD v1.2, Tables v1.0, Capability Matrix, Interaction Rules |
| **Finance** | Yes | Yes | Yes | **READY (existing)** | ADR-FIN-*, FIN Capability Catalog, tables |

\* Channel Table Definitions remain lighter than Sales/Product; P1 partner+agreement+commission is specified enough to start; product scope on agreement is defined conceptually in ADD v1.2.

---

## Cross-cutting locks

| Rule | Source |
|------|--------|
| Product definition only in ProductCatalog | ADR-MD-001, Ownership Matrix v1.2 |
| Stock only in Inventory; key = product_variant_id | ADD-05, INV Table v1.1 |
| Commercial lines use product_variant_id + company_id | Sales Table v1.1 |
| Lead SoR = Marketing | Boundary v2.3, Marketing ADD |
| Prices not on ProductCatalog | ADR-MD-002 |
| No physical FK across modules | Global laws |
| Bundle expansion at order time | Product Domain Architecture, Sales Capability W2 |

---

## Recommended implementation order (code)

1. ProductCatalog W0  
2. Inventory W0 (balances on variant)  
3. Sales/Procurement W0 (orders on variant + company_id)  
4. Pricing W0 (optional parallel; Sales can manual price until then)  
5. Manufacturing W0 (BOM on variant)  
6. Marketing W0 → W1 handoff  
7. Channel P1 (uses Marketing + optional product scope)  
8. Bundle expansion W2 when ProductCatalog W2 + Sales W2 ready  

---

## Explicitly deferred (do not invent in code)

- Full CPQ / PLM  
- Contracts & Subscriptions engine (flags only on product until ADR)  
- Communication/omnichannel Inbox  
- Process-manufacturing formula core  
- Silent auto-post finance from tax-critical docs  

---

## Implementer rule

If a column, event, or permission is not in the module’s **Table Definitions** or **Capability Catalog**, do not add it in code — open an ADR amendment first.

**Documentation baseline for commercial chain: FINAL as of 2026-12-03.**
