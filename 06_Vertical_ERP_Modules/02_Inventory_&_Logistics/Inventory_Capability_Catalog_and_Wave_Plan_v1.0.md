# Inventory Capability Catalog and Wave Plan v1.0

- **Status:** Accepted (documentation lock 2026-12-03)
- **Parent:** ADD-05 v1.1, ADR-MD-001, Ownership Matrix v1.2
- **Code module:** `App\Modules\Inventory`
- **Rule:** Inventory owns **stock truth** only. Product definition = ProductCatalog.

---

## Capability index

| ID | Name | Wave |
|----|------|------|
| INV-A | Warehouses & locations | W0 |
| INV-B | Stock balances by variant | W0 |
| INV-C | Movements (in/out/transfer/adjust) | W0 |
| INV-D | Reservation against SO/PO signals | W1 |
| INV-E | Batch / serial | W1 |
| INV-F | Valuation execution (FIFO/MA) | W2 |
| INV-G | Channel depot link | W2 |

---

## INV-W0 — Stock core

### Database
- [ ] `inv_warehouses`, `inv_locations`
- [ ] `inv_stock_balances` keyed by `(tenant_id, company_id?, warehouse_id, location_id, product_variant_id, batch_id?)`
- [ ] `inv_movements` + movement lines with `product_variant_id`
- [ ] **No** product definition table (`inv_items` deprecated)
- [ ] RLS, soft delete, row_version

### Backend
- [ ] WarehouseService, StockBalanceQuery, MovementService
- [ ] Permissions `inventory.warehouse.*`, `inventory.stock.view`, `inventory.movement.*`
- [ ] Tests `#[Test]`

### Exit W0
Receive adjustment increases balance for a variant; transfer between locations; report on-hand by variant.

---

## INV-W1 — Reservation + batch/serial

- [ ] Reservation rows linked to source_document_type/id (SO line)
- [ ] Batch/serial tables
- [ ] Consume `ProductStockabilityChanged.v1` / variant stockable flag via API

### Exit W1
SO confirm can reserve; insufficient stock blocks or backorders per policy.

---

## INV-W2 — Valuation + channel depot

- [ ] Valuation layers / cost layers as designed
- [ ] Logical warehouse owner = channel_partner_id when capability allows

---

## Events

| Event | Direction |
|-------|-----------|
| InventoryReservationRequested.v1 | from Sales |
| InventoryReserved.v1 / Failed.v1 | to Sales |
| InventoryMovementPosted.v1 | to Finance (optional) |

## Dependencies

| Module | Type |
|--------|------|
| ProductCatalog | Hard |
| Organization | Hard (company/warehouse scope) |
| Sales | Soft |
| Manufacturing | Soft |
