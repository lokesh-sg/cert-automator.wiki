# Changelog

Public release history for **CertAutomator**.

---

## `[v1.2.2]` — 2026-12-20 *(Latest — Build `20261220.03`)*

### Added — OPNsense Zero-Touch In-Place Renewal (`Build 20261220.03`)
- **In-Place Renewal & `config.xml` Auto-Discovery** (`dev/app/opnsense_handler.py`): updates existing OPNsense certificates in-place via `POST /api/trust/cert/set/<uuid>` (preserving `refid`), inspects `/conf/config.xml` (SSH or backup API) across 13 subsystems (`webgui`, `haproxy`, `openvpn`, `ipsec`/`swanctl`, `captiveportal`, `nginx`, `caddy`, `unbound`, `syslog`, `monit`, `freeradius`, `proxy`/`postfix`, `bind`), falls back to native OPNsense PHP `config.inc` (`write_config()`) over SSH using randomized `0600` `/tmp` staging (`finally` cleanup) for fallback/consolidation/first-time WebGUI binding, and reloads non-WebGUI services first before restarting `webgui` last via `configctl webgui restart`.
- **Secret Masking & UI**: added `ssh_password` to `SECRET_FIELDS`, added **OPNsense In-Place Renewal & Auto-Reload** panel in `index.html`, escaped dynamic renewal modal text, and cleaned outdated details across repository docs.

### Added — HPE Aruba Networking Integrations
- **Aruba Mobility Master / Conductor (`aruba_mm`) & Controller / Gateway (`aruba_md`)** (`dev/app/aruba_aos8_handler.py`):
  - Shared ArubaOS 8 handler using the official REST API on port `4343` (`/v1/api/login`, `UIDARUBA`, optional `X-CSRF-Token`) paired with native SCP sink staging to device flash (with SFTP fallback).
  - Supports combined PEM and OpenSSL-generated PFX/PKCS#12 bundles (`-legacy` fallback, auto-generated ASCII passphrases), optional `TrustedCA` chain import, automatic certificate name rotation, and isolated `write_memory` commits.
  - Imports `ServerCert` via `/v1/configuration/object/crypto_local_pki_cert` (fallback: `crypto_local_pki`, then SSH `crypto pki-import`) and binds `web_server` (`switch-cert`, `cp-cert`, `both`, or `import-only`; fallback: `httpd_wrap_prof`).
  - Implements `check_remote_expiry()` (port `4343`) and `cleanup_expired()` (removes expired, unused matching certs).
- **Aruba CX Switches (`aruba_cx`)** (`dev/app/aruba_cx_handler.py`):
  - Native AOS-CX REST API (`v10.xx`) with `auto` version discovery via `/rest/` (probing `v10.15`–`v10.04`).
  - Enforces 32-character name limits, upserts Trust Anchor profiles (`/system/pki_ta_profiles`), uploads leaf certs + private keys (`/system/pki_x509_certificates`, fallback `/certificates`, HTTP `409` handling, optional SSH CLI fallback).
  - Preserves existing `certificate_association` mappings across applications (`https-server`, `captive-portal`, `radsec-client`, `syslog-client`, `est-client`, `dot1x-supplicant`), handles HTTPS reload disconnects gracefully, and persists `running-config` → `startup-config`.
- **Aruba ProCurve / AOS-S Switches (`aruba_aoss`)** (`dev/app/aruba_aoss_handler.py`):
  - Hybrid interactive SSH (`Press any key to continue` banner, `enable`, `no page`, `Ctrl-D` PEM streaming) + official AOS-S REST API (`/rest/vX/login-sessions`, base64 `/cli_batch` with `/cli` fallback).
  - Supports `auto`, `signed_csr`, and `ta_only` modes with clear reporting of classic ProCurve local-keypair CSR restrictions.
- **Web UI Integration**: Added friendly labels, setup guides, dynamic configuration panels, smart MM/MD `config_path` switching (`/mm/mynode` ↔ `/md`), and live JSON preview secret masking.
- **Alias Resolution & CLI Parity**: Resolved custom service-type aliases via `CertManager.get_handler()` in `renew_service()` and `cleanup_service()`; registered all 4 Aruba handlers in `main.py`.

### Security & Zero-CVE Dependency Hardening (`Build 20261220.02`)
- **Zero-CVE Dependencies** (33 installed packages scanned against OSV.dev, **0 vulnerable**): upgraded `paramiko>=5.1.0` (`CVE-2026-44405`), `setuptools>=84.2.1` (`GHSA-xmj3-9gf7-h52w`), `cryptography>=51.0.1`, `urllib3>=2.8.1`, `certifi>=2026.11.20`, `pyyaml>=6.0.5`, `gunicorn>=27.0.1`, `acme>=5.12.1`, `pip>=26.3.1`, and `wheel>=0.48.0`; removed unused `flask-cors`; added `PYTHONDONTWRITEBYTECODE=1` and `PYTHONUNBUFFERED=1`.
- **Auth, Session & API Hardening**: ephemeral `secrets.token_hex(32)` secret when `FLASK_SECRET` unset; blocked re-setup on `POST /setup` (`403`); 8-char password minimum; `session.clear()` on auth transitions; sliding-window rate limiting (`429`, 10/15m) + constant-time `hmac.compare_digest` checks; API secret masking (`"********"`) with write-back preservation; HTTP security headers (`CSP`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cache-Control: no-store`); `0600` perms on `auth.json`, `config.yaml`, and backups.
- **Injection, Path Traversal & XSS Fixes**: `realpath` + `commonpath` checks on `/api/download/` and cert packs; zero-wipe + `fsync` temp key deletion; `shlex.quote`, regex allowlists, and randomized `/tmp` staging paths across SSH handlers & NPM source; OpenSSL `-passout env:PFX_PASS`; webhook URL scheme & CRLF header checks; `try/finally` DNS-01 TXT cleanup in ACME source; `escapeHtml()` XSS escaping in `index.html`.

---

## `[v1.2.1]` — 2026-10-18

### Fixed
- **Background Watchdog & Startup Scheduler**: Ensured `start_scheduler()` runs under Gunicorn WSGI, executing initial checks 10s post-unlock and nightly at 12:30 AM. Added optional unattended auto-unlock via `MASTER_PASSWORD` or `RECOVERY_KEY`.
- **Portainer Distroless Detection & Recovery**: Switched Auto-Detect from `docker exec ls` to host bind-mount inspection; saved stable container names and added self-healing lookup if container IDs change.
- **SSH Sudo Execution & Logging**: Added `SSHHelper.execute_sudo_command()` using `sudo -S -p ''`, switched to `not_valid_after_utc`, and mirrored logs to `stdout`.
- **Dual-Envelope Password Change & Reset**: Re-wrapped `MVK` on password change and enforced rolling backups when unlocked via `MVK`.

### Added
- **Dual-Envelope Cryptography**: Replaced single-password encryption with 256-bit `MVK` wrapped in `password_envelope` + `recovery_envelope`, zero-loss `/api/recover`, Emergency Recovery Key setup UI, and automatic legacy vault migration.
- **Self-Healing Key Migration**: Automatic fallback & re-encryption from legacy password-encrypted `privkey.enc` to `MVK` on unlock/renewal; unified `/api/cert/inspect` decryption.

### Security
- Never log plaintext Emergency Recovery Keys.
- October 2026 PyPI dependency upgrades (`cryptography>=50.0.2`, `urllib3>=2.8.0`, `certifi>=2026.10.19`, `requests>=2.34.2`, etc.) and `apt-get dist-upgrade -y`.

---

## `[v1.2.0.20260308.02]` — 2026-03-08
- **Added**: Bulk Service Pack Assignment modal & `POST /api/services/bulk-update-pack`.
- **Fixed**: `CyberSelect` dropdown label sync, `secureFetch` usage, and missing `await` in `populatePackSelect`.

## `[v1.2.0.20260308.01]` — 2026-03-08
- **Added**: Native **ACME** source (Let's Encrypt / ZeroSSL + Cloudflare DNS-01) and **Nginx Proxy Manager** source with SHA-256 deduplication.
- **Security**: Mandatory 10–30s timeouts across external handlers, upgraded base image to `python:3.13-slim-bookworm`.
- **Fixed**: ACME PEM CSR formatting, library compatibility, and double `src-src-` pack prefix bug.

---

## `[v1.1.3.20260127.14]` — 2026-01-27
- Cyber Vault login UI overhaul, high-contrast app icon, `Inter` + `JetBrains Mono` typography, dynamic Green/Red Certificate Details modal glow, and dependency pins.

## `[v1.1.2.20260127.13]` — 2026-01-27
- **Added**: **Wazuh Dashboard** handler (`sudo` staging, `0500`/`0440` perms, `opensearch_dashboards.yml` regex auto-correction).

## `[v1.1.2.20260109.12]` — 2026-01-09
- **Added**: **OpenMediaVault** zero-config handler with auto-deployed helper script, comment auto-tagging, and on-disk serial verification.

## `[v1.1.1.20260109.11]` — 2026-01-09
- **Security**: Encrypted private keys at rest (`privkey.enc`) with `0600` fallback.

## `[v1.1.0]` — 2026-01-06 to 2026-01-09
- Smart path resolution (`/certs`, `/backup`), ClearPass multi-node & one-time download tokens, `callback_host` override, log rotation (10 MB × 5), non-root `appuser` (`UID 1000`), Gunicorn WSGI (`1w × 4t`), dynamic Portainer detection, TrueNAS `ui_restart` & reload verification, live UI timers, and unified `certs/` layout.

## `[v1.0.0]` — 2026-01-02 to 2026-01-06
- Initial release: Aruba ClearPass PFX integration, Portainer auto-detect, multi-pack manager, TrueNAS async job polling, rolling `config.yaml` backups (last 20), global CSRF protection, `HttpOnly`/`SameSite` cookies, fail-fast `FLASK_SECRET` in prod, Docker health checks, and initial maintenance/recovery guides.
