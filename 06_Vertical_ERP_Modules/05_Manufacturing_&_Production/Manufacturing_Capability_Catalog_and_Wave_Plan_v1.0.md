# Manufacturing Capability Catalog and Wave Plan v1.0

- **Status:** Accepted (documentation lock 2026-12-03)
- **Parent:** ADD-08 v1.1, ADR-MD-001
- **Code module:** `App\Modules\Manufacturing`

---

## Capability index

| ID | Name | Wave |
|----|------|------|
| MFG-A | BOM header + components (variant-based) | W0 |
| MFG-B | Work centers | W0 |
| MFG-C | Production order | W0 |
| MFG-D | Material issue / FG receipt signals | W1 |
| MFG-E | Routing / work orders | W1 |
| MFG-F | Scrap / co-product | W2 |
| MFG-G | Quality gates (extension) | W2 |

---

## MFG-W0

### Database
- [ ] `mfg_boms`, `mfg_bom_components` with `product_variant_id` (finished + component)
- [ ] `mfg_work_centers`
- [ ] `mfg_production_orders` with company_id, finished `product_variant_id`
- [ ] Only variants with ProductCatalog `is_manufacturable`

### Backend
- [ ] BomService (versioned), ProductionOrderService release/complete
- [ ] Permissions `mfg.bom.*`, `mfg.production.*`
- [ ] Tests `#[Test]`

### Exit W0
BOM for a manufacturable variant; release PO reserves components via Inventory events.

---

## MFG-W1–W2

Routing, work orders, scrap, quality per existing extension doc — always variant ids.

## Events

ProductionOrderReleased.v1, ProductionOrderCompleted.v1, ProductionMaterialRequested.v1

## Dependencies

ProductCatalog Hard · Inventory Hard · Sales Soft
