# Architecture & Security

CertAutomator **`v1.2.2 (Build 20261220.03)`** uses a modular **Source–Storage–Sink** architecture protected by **Dual-Envelope Cryptography** and defense-in-depth runtime hardening.

---

## 1. System Architecture Diagram

```mermaid
flowchart TD
    User["Admin User (Browser)"] -->|"HTTPS / CSRF"| WebUI["Cyber Vault Web UI"]
    WebUI -->|"REST API (:5050)"| Flask["Flask + Gunicorn (1w x 4t, UID 1000)"]

    subgraph DualEnv["Dual-Envelope Cryptography"]
        Pass["Master Password"] -->|"PBKDF2HMAC (SHA-256, 100k)"| PE["password_envelope (auth.json)"]
        RecKey["32-char Recovery Key"] -->|"PBKDF2HMAC (SHA-256, 100k)"| RE["recovery_envelope (auth.json)"]
        PE -->|"Unwraps"| MVK["256-bit Master Vault Key (MVK)"]
        RE -->|"Unwraps"| MVK
    end

    MVK -->|"Fernet AES-256"| Vault[("config.yaml & privkey.enc (0600)")]

    subgraph Sources["Inbound Certificate Sources"]
        ACME["Native ACME (Cloudflare DNS-01)"]
        NPM["NPM Source (SSH + openssl)"]
        Upload["Manual PEM Upload"]
    end

    ACME --> Manager["CertManager Orchestrator & Scheduler"]
    NPM --> Manager
    Upload --> Manager

    Manager -->|"Decrypt / Self-Heal"| Vault
    Manager -->|"SHA-256 Diff & Alias Lookup"| Factory["Handler Factory (15 Handlers)"]

    subgraph Sinks["Outbound Sinks / Handlers"]
        H1["Proxmox / TrueNAS / OPNsense / OMV"]
        H2["Aruba ClearPass / AOS 8 / CX / AOS-S"]
        H3["Portainer / Wazuh / Syncthing / Heimdall / Linux"]
        H4["Generic Webhook (HTTP/S)"]
    end

    Factory --> H1
    Factory --> H2
    Factory --> H3
    Factory --> H4
```

---

## 2. Dual-Envelope Cryptography

Implemented in `dev/app/crypto_utils.py`, `dev/app/server.py`, and `dev/app/cert_manager.py`:

| Component | Details |
| :--- | :--- |
| **Master Vault Key (`MVK`)** | Random 256-bit key (`base64.urlsafe_b64encode(os.urandom(32))`) generated once at initial setup. |
| **Key Derivation** | `PBKDF2HMAC` with `SHA-256`, 32-byte key length, random 16-byte salt per write, and **100,000 iterations**. |
| **Cipher Format** | `ENC:<16-byte salt><Fernet AES-256 token>` stored in `config.yaml` and `privkey.enc`. |
| **Password Envelope** | Wraps `MVK` under the admin's Master Password inside `auth.json`. |
| **Recovery Envelope** | Wraps `MVK` under the 32-char hex Emergency Recovery Key (`os.urandom(16).hex()`) inside `auth.json`. |
| **Zero-Data-Loss Recovery** | Recovering via `/api/recover` unwraps `MVK` from `recovery_envelope` and writes a new `password_envelope` — configs and private keys remain 100% intact. |
| **Self-Healing Migration** | Legacy vaults (single-password) automatically upgrade to Dual-Envelope on login; `privkey.enc` decryption falls back to `master_password` and immediately re-encrypts with `MVK`. |

---

## 3. Core Lifecycle Flow

1. **Startup & Unlock:** Loads config locked in memory until unlocked via browser login or `MASTER_PASSWORD` / `RECOVERY_KEY` environment variable.
2. **Source Pull:** Automated ACME or NPM sources fetch upstream certificates and save to `src-<id>` packs.
3. **SHA-256 Deduplication:** Compares inbound `fullchain.pem` SHA-256 hash against the local pack; unchanged certs skip downstream renewals to avoid unnecessary restarts.
4. **Alias Resolution:** `CertManager.get_handler()` resolves custom service-type aliases via `config.yaml`'s `service_types` map for renewals, expiry checks, and cleanups.
5. **Ephemeral Decryption & Wipe:** Private keys are decrypted to a `0600` temp file (`tempfile.mkstemp`), passed to the handler, then **overwritten with zero bytes, `fsync`'d, and unlinked** inside a `finally` block.
6. **Post-Renewal Verification:** After a successful renewal, CertAutomator waits 3 seconds, checks remote expiry, and persists `last_renewal` and `ssl_status`.

---

## 4. Security Hardening Matrix (`v1.2.2 Build 20261220.03`)

| Layer | Protection Implemented |
| :--- | :--- |
| **Authentication & Sessions** | Ephemeral `secrets.token_hex(32)` secret if `FLASK_SECRET` unset (refuses boot if `NODE_ENV=production`); `POST /setup` locked (`403`) once configured; sliding-window rate limiter (**10 attempts / 15 min**, returns `429` + `Retry-After`) on `/login`, `/api/recover`, `/api/reset`, `/api/change-password`, `/api/recovery-key`; `hmac.compare_digest` constant-time checks; generic `"Invalid credentials"` messages; `session.clear()` on auth transitions; 8-char password minimum; `HttpOnly` + `SameSite=Lax` + optional `Secure` cookies; 2-hour session lifetime. |
| **CSRF & Same-Origin** | Global `Flask-WTF` `CSRFProtect` across state-changing endpoints; `flask-cors` removed to enforce Same-Origin policy. |
| **HTTP Security Headers** | Sets `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, strict `Content-Security-Policy`, and `Cache-Control: no-store` on `/api/*`. |
| **API Secret Redaction** | `GET /api/status` and `GET /api/sources` redact `password`, `ssh_password`, `api_key`, `api_secret`, `token_secret`, `client_secret`, `pfx_password`, `enable_password`, `dns_token`, and `access_token` as `"********"`; updates sending `"********"` preserve stored secrets. |
| **Filesystem & Temp Hygiene** | `0600` permissions enforced on `auth.json`, `config.yaml`, config backups, temp decrypted keys, and ClearPass/Aruba PFX bundles; zero-byte overwrite + `fsync` before unlinking temp keys; recovery keys are never logged. |
| **Path Traversal Defense** | `_resolve_safe_pack_dir()` enforces `[A-Za-z0-9_-]+` + `realpath` + `commonpath` inside `CERT_DIR`; `/api/download/` enforces `realpath` + `commonpath` inside `/tmp`, one-time-use tokens (`secrets.token_urlsafe(32)`), and expiry cleanup. |
| **Command & Header Injection Defense** | `shlex.quote`, strict regex validation (domains, container names, UUIDs, NPM cert dirs), randomized `/tmp` staging paths, OpenSSL `-passout env:PFX_PASS` (no secrets in process `argv`), webhook URL scheme (`http`/`https`) validation, and CRLF rejection in webhook headers. |
| **XSS Prevention** | `escapeHtml()` helper across dashboard log lines, tables, and status messages; toasts use `textContent`. |
| **Container & Dependencies** | Runs as non-root `appuser` (`UID 1000`); `python:3.13-slim-bookworm` with `apt-get dist-upgrade -y`; **0 OSV.dev vulnerabilities** across all 33 installed Python packages (incl. `paramiko>=5.1.0`, `cryptography>=51.0.1`, `setuptools>=84.2.1`, `urllib3>=2.8.1`, `certifi>=2026.11.20`, `pyyaml>=6.0.5`, `gunicorn>=27.0.1`, `acme>=5.12.1`). |

---

## 5. Technology Stack

| Component | Technology / Minimum Version |
| :--- | :--- |
| **Base Image** | `python:3.13-slim-bookworm` (`linux/amd64`, `linux/arm64`) |
| **WSGI Server** | `gunicorn>=27.0.1` (1 worker, 4 threads, port `5050`) |
| **Web Framework** | `flask>=3.1.3`, `werkzeug>=3.1.9`, `Flask-WTF>=1.3.0` |
| **Cryptography** | `cryptography>=51.0.1`, `openssl` (system binary for PFX/PKCS#12) |
| **HTTP / ACME** | `requests>=2.34.2`, `urllib3>=2.8.1`, `certifi>=2026.11.20`, `acme>=5.12.1` |
| **SSH / WS / Docker** | `paramiko>=5.1.0`, `websocket-client>=1.9.2`, `docker>=7.2.0` |
| **Serialization** | `pyyaml>=6.0.5` |

---

## 6. Repository Layout

```text
cert-automator/
├── dev/
│   ├── app/
│   │   ├── server.py               # Flask app, auth, security headers, API & scheduler
│   │   ├── cert_manager.py         # Core orchestrator, pack vault & alias resolution
│   │   ├── config_manager.py       # Encrypted config, secret masking & DEFAULT_TYPES
│   │   ├── crypto_utils.py         # PBKDF2HMAC + Fernet Dual-Envelope crypto
│   │   ├── cert_validator.py       # X.509 parsing, key-match & chain assembly
│   │   ├── network_utils.py        # TLS expiry probing
│   │   ├── ssh_helper.py           # Paramiko SSH / SFTP / sudo -S helper
│   │   ├── base_handler.py         # Handler base interface
│   │   ├── base_ssh_handler.py     # Hardened sudo staging + chown --reference
│   │   ├── base_source.py          # Source base interface
│   │   ├── acme_source.py          # Native ACME v2 client
│   │   ├── dns_providers.py        # Cloudflare DNS-01 provider
│   │   ├── npm_source.py           # SSH-based Nginx Proxy Manager puller
│   │   ├── aruba_aos8_handler.py   # Aruba MM / Conductor & Controller / Gateway
│   │   ├── aruba_cx_handler.py     # Aruba CX Switches (AOS-CX)
│   │   ├── aruba_aoss_handler.py   # Aruba ProCurve / AOS-S Switches
│   │   ├── clearpass_handler.py    # Aruba ClearPass Policy Manager
│   │   ├── proxmox_handler.py      # Proxmox VE
│   │   ├── truenas_handler.py      # TrueNAS SCALE & CORE
│   │   ├── opnsense_handler.py     # OPNsense Firewall
│   │   ├── omv_handler.py          # OpenMediaVault
│   │   ├── portainer_handler.py    # Portainer
│   │   ├── wazuh_handler.py        # Wazuh Dashboard
│   │   ├── syncthing_handler.py    # Syncthing
│   │   ├── heimdall_handler.py     # Heimdall
│   │   ├── linux_handler.py        # Generic Linux
│   │   ├── webhook_handler.py      # Generic HTTP/HTTPS Webhook
│   │   ├── main.py                 # Standalone CLI batch runner
│   │   ├── requirements.txt        # Pinned zero-CVE Python dependencies
│   │   ├── static/                 # Cyber Vault CSS & assets
│   │   └── templates/              # index.html, login.html, setup.html
│   ├── Dockerfile                  # Hardened multi-arch image
│   └── docker-compose.yml          # Development compose stack
├── documentation/                  # Source guides & specs
└── assets/images/                  # Web UI screenshots
```
