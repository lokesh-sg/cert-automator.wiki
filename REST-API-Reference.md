# REST API Reference

CertAutomator serves its REST API and Web UI on port **`5050`**.

> [!IMPORTANT]
> **Authentication & CSRF:**
> - Except where noted as **Public**, all endpoints require an authenticated session cookie (returns `401` for JSON requests or redirects to `/login`).
> - All state-changing requests (`POST`, `DELETE`) require a valid **`Flask-WTF` CSRF token** (`X-CSRFToken` header or form token).
> - Authentication endpoints marked **Rate-Limited** enforce a sliding-window limit of **10 failed attempts per 15 minutes per IP** (`HTTP 429` with `Retry-After`).
> - All `/api/*` responses include `Cache-Control: no-store, no-cache, must-revalidate, private`.

---

## 1. Web Views & Health

| Method | Path | Auth | Description |
| :---: | :--- | :---: | :--- |
| `GET` | `/` | Session | Main dashboard (redirects to `/setup` if unconfigured, `/login` if locked) |
| `GET` | `/setup` | Public | Initial vault setup page (redirects to `/` once configured) |
| `GET` | `/login` | Public | Admin login & password recovery page |
| `GET` | `/logout` | Session | Clears session cookie and redirects to `/login` |
| `GET` | `/api/health` | **Public** | Container health check; returns `{"status": "healthy"}` |

---

## 2. Authentication, Setup & Vault Security

| Method | Path | Auth | Rate-Limited | Request Body (JSON) / Notes |
| :---: | :--- | :---: | :---: | :--- |
| `POST` | `/setup` | Public *(locked `403` once set up)* | — | `{username, password}` (min 8 chars). Returns `{success, reset_token}` (32-char recovery key). |
| `POST` | `/login` | Public | Yes | `{username, password}`. Constant-time check; auto-migrates legacy vaults (`migrated: true, recovery_key`). |
| `POST` | `/api/recover` | Public | Yes | `{recovery_key, new_password}` (min 8 chars). Zero-loss password reset via `recovery_envelope`. |
| `POST` | `/api/reset` | Session | Yes | `{confirm_reset: true, password \| token}`. Backs up `config.yaml` and `auth.json` to `*.reset_backup_<timestamp>`, deletes originals, clears session. |
| `POST` | `/api/change-password` | Session | Yes | `{current_password, new_password}` (min 8 chars). Re-wraps `MVK` inside `password_envelope`. |
| `POST` | `/api/recovery-key` | Session | Yes | `{action: "regenerate", current_password}`. Replaces `recovery_envelope` and returns `{success, recovery_key, message}`. |

---

## 3. System Status, Renewals & Logs

| Method | Path | Description |
| :---: | :--- | :--- |
| `GET` | `/api/status` | Returns `{locked, certs_ready, cert_details, services, is_unlocked}` with **all secret fields masked** as `"********"`. |
| `POST` | `/api/renew/all` | Renews all enabled services; returns per-service result map. |
| `POST` | `/api/renew/<service_name>` | Renews a single service (resolves aliases via `get_handler()`), verifies remote expiry after 3s, persists `last_renewal`. |
| `POST` | `/api/check/<service_name>` | Runs `check_remote_expiry()` for a service and persists `ssl_status`. |
| `POST` | `/api/cleanup/<service_name>` | Calls `cleanup_expired()` for supported handlers (`opnsense`, `aruba_mm`, `aruba_md`). |
| `POST` | `/api/health-check` | Manually triggers `perform_daily_health_check()` (pull sources + auto-sync + local/remote checks). |
| `GET` | `/api/logs` | Returns the last 100 lines from `cert_automate.log` (`{logs: [...]}`). |

---

## 4. Certificates & Certificate Packs

| Method | Path | Request / Parameters | Description |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/upload` | Multipart: `cert`, `key`, optional `chain` / `inter` / `root` | Validates PEM + key match and saves encrypted **default** pack. |
| `GET` | `/api/certificates` | — | Lists all packs (`default` + subdirs) with expiry and `days_remaining`. |
| `POST` | `/api/certificates/upload` | Multipart: `name`, `cert_file`, `key_file`, optional `inter_file`, `root_file` | Validates and saves named certificate pack (`[A-Za-z0-9_-]+`). |
| `DELETE` | `/api/certificates/<name>` | Path param `name` | Deletes a named pack (`default` cannot be deleted). |
| `GET` | `/api/cert/inspect` | Query param `?pack=<name>` | Decrypts key in memory and returns full chain details, SANs, key match status, and expiry. |

---

## 5. Services

| Method | Path | Request Body (JSON) | Description |
| :---: | :--- | :--- | :--- |
| `POST` | `/api/services/add` | `{name, host, type, ...}` | Validates and adds a new service (encrypted in `config.yaml`). |
| `POST` | `/api/services/update` | `{name, original_name?, ...}` | Updates (or renames) a service; masked `"********"` fields preserve stored secrets. |
| `POST` | `/api/services/bulk-update-pack` | `{service_names: [...], cert_pack_id}` | Atomically assigns multiple services to a certificate pack. |
| `POST` | `/api/services/delete` | `{name}` | Deletes a service from configuration. |

---

## 6. Certificate Sources

| Method | Path | Request Body (JSON) | Description |
| :---: | :--- | :--- | :--- |
| `GET` | `/api/sources` | — | Lists all sources with secret fields masked as `"********"`. |
| `POST` | `/api/sources/add` | `{id, name, type, ...}` | Adds an `acme` or `npm` source. |
| `POST` | `/api/sources/update` | `{id, ...}` | Updates a source; masked `"********"` fields preserve stored secrets. |
| `POST` | `/api/sources/delete` | `{id}` | Deletes a source. |
| `POST` | `/api/sources/pull/<source_id>` | — | Triggers immediate pull; if certificate SHA-256 changed, **auto-syncs all dependent enabled services**. |

---

## 7. Custom Service-Type Aliases

| Method | Path | Request Body (JSON) | Description |
| :---: | :--- | :--- | :--- |
| `GET` | `/api/types` | — | Returns `{success, types, base_handlers}`. |
| `POST` | `/api/types` | `{name, base_handler}` | Creates a new alias mapping to any built-in handler key. |
| `DELETE` | `/api/types` | `{name}` | Removes a service-type alias. |

---

## 8. Provisioning, Auto-Detect & One-Time Downloads

| Method | Path | Auth | Request / Notes | Description |
| :---: | :--- | :---: | :--- | :--- |
| `POST` | `/api/provision` | Session | `{type, host, user, password}` | Provisions API credentials for `proxmox`, `truenas`, `portainer`, or `opnsense`. |
| `POST` | `/api/detect-paths` | Session | `{type: "portainer", host, user, password}` | SSH-based host bind-mount detection for Portainer containers. |
| `GET` | `/api/download/<token>` <br> `GET` `/api/download/<token>/<filename>` | **Token** *(Public)* | One-time-use token (10m expiry) | Serves ClearPass `.pfx` strictly inside `/tmp` (`realpath` + `commonpath` enforced), then immediately deletes the token. |
