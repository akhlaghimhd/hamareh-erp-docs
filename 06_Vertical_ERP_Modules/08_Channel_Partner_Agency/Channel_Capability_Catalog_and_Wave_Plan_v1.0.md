# Channel Partner Capability Catalog and Wave Plan v1.0

- **Status:** Accepted (documentation lock 2026-12-03)
- **Parent:** ADD Channel v1.2, Capability Matrix, Interaction Rules, Table Definitions v1.0
- **Code module:** `App\Modules\ChannelPartner`

---

## Waves

| Wave | Scope |
|------|--------|
| **P1 / W0** | Partner identity, agreement, capabilities flags, commission rules, commission snapshot, payout; permissions `channel.*`; Marketing lead API when can_own_leads |
| **P1 / W1** | Optional product scope on agreement (category/variant lists from ProductCatalog); referral + agent commission on SalesInvoicePosted / configurable event |
| **P2** | Depot (Inventory warehouse link), margin trade, self-bill end customer |
| **P3** | Multi-tier, territory conflict |

---

## P1 exit criteria

- Create partner + agreement + capabilities  
- Channel user restricted to own partner data  
- Lead create via Marketing when allowed  
- Commission row on configured commercial event  
- No product master tables inside Channel  

## Dependencies

Identity Hard · Organization Hard · Marketing Soft/Hard for leads · ProductCatalog Soft · Sales Soft · Finance Soft (settlement events)

## Non-goals P1

Owning Lead SoR, product catalog, full Inventory, Layer 3 PartnerLayer schema reuse.
