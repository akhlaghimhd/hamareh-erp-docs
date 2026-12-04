# ADR — Product Media Storage (Local → Object Bucket)

**Status:** Accepted (interim)  
**Date:** 2026-12-04  
**Scope:** ProductCatalog variant image gallery  
**Code:** `product_variant_images` + `ProductVariantImageService` (local `public` disk)

## Decision

Until the platform object-storage layer is wired (S3-compatible bucket / MinIO / cloud CDN):

1. Product variant images are stored on the **local public disk** of the application:
   - Path pattern: `storage/app/public/product-catalog/{tenant_id}/variants/{variant_id}/…`
   - Served via Laravel `public` disk URL (`/storage/...`) after `php artisan storage:link`.
2. Metadata lives in `product_variant_images` (tenant-scoped, RLS ENABLE + FORCE, soft-delete).
3. Primary image is mirrored to `product_variants.image_url` for list/card display.
4. UI exposes a **gallery**: multi-upload, set primary, soft-delete.

## Non-goals (this wave)

- CDN, image transforms, virus scan, signed URLs.
- Moving ownership to DocumentManagement for SKU images (kept in ProductCatalog for operational simplicity; logical integration later is allowed).

## Future completion (platform)

- Introduce a **FileStorage / Media** platform capability (or extend DocumentManagement Attachment) with:
  - Driver switch: `local` | `s3` | `minio` via env (`FILESYSTEM_DISK` / dedicated `media` disk).
  - Bucket per environment; optional per-tenant prefix.
  - Signed short-lived download URLs for private assets.
- Migration path: move rows’ `storage_path` + physical objects with a one-off job; keep API contract (`url`, `is_primary`) stable for UI.

## Rules alignment

- Tenant isolation by design (`tenant_id` + RLS).
- Soft-delete on metadata; physical purge via retention job.
- No secret hardcoding; bucket credentials only via env.
- Same Bounded Context physical FK from `product_variant_images` → `product_variants` is allowed (Law 2.4).
