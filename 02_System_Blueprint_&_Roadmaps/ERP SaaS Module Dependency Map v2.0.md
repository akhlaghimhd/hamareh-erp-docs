# ERP SaaS Module Dependency Map v2.0

- **Version:** 2.2
- **Last Updated:** 2026-12-02
- **Category:** System Blueprint & Roadmaps
- **Status:** Approved
- **Source:** HamarehERP Architecture Documentation
- **Amendment:** ChannelPartner (2026-12-02); Marketing (2026-12-02)

---

__ERP SaaS Module Dependency Map__

__Version 2.2__

__Status:__ Architectural Decision Document  
__Project:__ HamarehERP SaaS Platform

__1. Purpose__

روابط وابستگی Moduleها؛ جلوگیری از Circular Dependency و تعیین ترتیب توسعه.

Dependency فقط از بالا به پایین است.

__2–3. Direction & Rules__

Unchanged global rules. Additions:

- Marketing must **not** depend on PartnerLayer L3.
- ChannelPartner must **not** own Marketing lead tables; may call Marketing contracts.
- Sales must **not** permanently own Lead SoR.

__4. Global Dependency Graph (excerpt)__

```
ERP Business Modules
  Accounting
  Inventory
  Sales
  Purchase
  Manufacturing
  HR
  Project Management
  ChannelPartner
  Marketing
```

__5–7. Platform / Identity / Foundation__

Unchanged; Marketing and ChannelPartner both use Identity + Organization + Master Data (logical).

__8. Business Module Dependencies__

__Sales__

Consumes Marketing handoff / qualification events. Does not own `mkt_leads`.

__Manufacturing__

Consumes production-request events from Channel or Marketing handoff.

__ChannelPartner__

Depends: Identity, Organization, Master Data, Documents.  
Collaborates: Marketing (lead create/own/refer), Sales, Manufacturing, Accounting.  
Produces channel commercial events.

__Marketing__

Depends On:

- IdentityCore
- Organization
- Master Data (optional currency)
- Document Management (optional)

Collaborates with (events / contracts — **no DB dependency**):

- ChannelPartner — ownership filter + refer flows
- Sales — qualify / convert to SO path
- Manufacturing — production request path

Produces:

LeadCreated.v1, LeadAssigned.v1, LeadStageChanged.v1, LeadReferredToPrincipal.v1,  
LeadQualifiedForSales.v1, LeadConvertedToSalesOrderRequest.v1, LeadProductionRequested.v1, CampaignCreated.v1

Must **not** depend on PartnerLayer L3.

__9. Forbidden__

- Physical FK Marketing ↔ Sales / Channel / Manufacturing
- Merging L3 partners with L6 channel or mkt tables
- Circular compile-time module dependency (use events)

__10. Communication Strategy__

Query via API/service; state change via events (same as Channel pattern).

__11. Development Order (updated)__

After Identity + Organization stable:

1. Accounting backbone as needed  
2. Inventory / Sales / Purchase contracts  
3. Manufacturing as needed  
4. **Marketing Phase 1** (Lead SoR — enables clean Channel referral)  
5. **ChannelPartner Phase 1** (can parallelize after Marketing lead API contract is defined)  
6. Marketing P2 (SMS, scoring) / Channel P2  
7. Messaging P3 / Communication module optional  

__12–13. Evolution & Final Statement__

Unchanged layering principle; Marketing is a Layer 6 business module.
