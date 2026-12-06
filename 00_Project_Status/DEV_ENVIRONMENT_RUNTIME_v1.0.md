# DEV ENVIRONMENT RUNTIME — v1.0

**Locked:** 2026-12-06  
**Status:** Canonical for local backend + Docker  
**Audience:** Developer machine (Windows host + WSL/Linux)

---

## 1) What happened (incident summary)

Around 2026-12-05 the local stack was moved toward Linux/WSL because the Windows-side environment felt slow.

After that move:

| Copy | Path | Role after move |
|------|------|-----------------|
| **Linux (WSL)** | `/home/mehdi/hamareh/hamareherp` | **Runtime source of truth** — Docker bind-mounts this path into the app container |
| **Windows** | `E:\myProject\hamareherp` | Parallel git clone only — **not** what the running container reads |

Evidence from live inspection (2026-12-06):

- `docker compose ls` project `hamareherp` config includes:
  - `/home/mehdi/hamareh/hamareherp/docker-compose.yml`
  - `E:\myProject\hamareherp\docker-compose.yml`
- Container mount for code:
  - **bind** `src=/home/mehdi/hamareh/hamareherp` → `dst=/var/www/html`
- Named volumes (unchanged pattern):
  - `hamareherp_hamareh_vendor` → `/var/www/html/vendor`
  - `hamareherp_hamareh_bootstrap_cache` → `/var/www/html/bootstrap/cache`
  - `hamareherp_hamareh_storage_framework` → `/var/www/html/storage/framework`
  - `hamareherp_postgres_data` → Postgres data

Symptom that exposed the split:

- `git pull` on Windows brought `database/seeders/ProductCatalogDemoSeeder.php` (commit `3025711`).
- Inside the container the file was missing → `Target class [Database\Seeders\ProductCatalogDemoSeeder] does not exist`.
- Host Windows had the file; container tree still looked like ~2026-12-05 16:06.

**Root cause:** two clones diverged; Docker runs the Linux clone only.

---

## 2) Rule locked from 2026-12-06

### Backend (hamarehSaasErp / local folder `hamareherp`)

| Action | Where |
|--------|--------|
| `git fetch` / `pull` / `checkout` / commit workflow for **running** backend | **Linux only:** `/home/mehdi/hamareh/hamareherp` |
| `docker compose exec app …` (artisan, migrate, test, seed, composer) | From that Linux project directory (or any shell that uses the same compose project) |
| Windows path `E:\myProject\hamareherp` | **Not** the runtime path. Do not assume pull there updates the container. Treat as optional mirror / legacy; prefer stop using it for day-to-day backend work. |

### Front / Docs

- Front remains under its own local path (historically `E:\myProject\hamarehSaasErp-Front`) unless later migrated the same way — **this document only locks backend runtime**.
- Docs remote: `hamareh-erp-docs` (path local may vary).

### Docker project name

- Compose project: `hamareherp`
- App service: `app` (image `hamareherp-app`, container name pattern `hamareherp-php`)
- Postgres: `hamareherp-postgres`

---

## 3) Daily commands (backend runtime)

```bash
cd /home/mehdi/hamareh/hamareherp

git fetch origin
git pull origin develop
git log ORIG_HEAD..HEAD --oneline
git diff --name-status ORIG_HEAD..HEAD

# confirm a new file is visible to the container
docker compose exec app ls -la database/seeders/ProductCatalogDemoSeeder.php

docker compose exec app composer dump-autoload -o
docker compose exec app php artisan db:seed --class=ProductCatalogDemoSeeder
```

All `php artisan` / `composer` / tests: **only** via `docker compose exec app …` (project rule 0.5.9).

---

## 4) What not to do

1. Do not `git pull` only on `E:\myProject\hamareherp` and expect seed/migrate inside Docker to see new files.
2. Do not run host Windows `php artisan` or host `composer dump-autoload` expecting container classmap to update (`vendor` is a named volume).
3. Do not recreate containers as the first reaction to “class does not exist” — first verify **which path is mounted** with:
   ```bash
   docker inspect "$(docker compose ps -q app)" --format '{{range .Mounts}}{{.Type}} src={{.Source}} dst={{.Destination}}{{"\n"}}{{end}}'
   ```
4. Avoid maintaining two active backend clones long-term; one runtime tree reduces this class of failure.

---

## 5) Optional: Windows clone

If the Windows tree is kept at all:

- Use it only as a secondary checkout (editor preference, backup browse).
- After any intentional sync, still confirm container mount path before claiming “deployed locally”.
- Prefer eventually pointing tools/editor at `/home/mehdi/hamareh/hamareherp` (via WSL remote / `\\wsl$\...`) so there is a single working tree.

---

## 6) Related

- ProductCatalog demo seeder (PC-DEBT-I01): commit `3025711` on `hamarehSaasErp` `develop` — must be present on the **Linux** tree before seed succeeds.
- Settlement log: `ProductCatalog_Debt_Settlement_Log_v1.0.md`
- Debt register: `ProductCatalog_Debt_Register_v1.0.md`

---

**One-line rule:** Backend runtime = `/home/mehdi/hamareh/hamareherp` (Linux). Windows `E:\myProject\hamareherp` is not what Docker runs.
