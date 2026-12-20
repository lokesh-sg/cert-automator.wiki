# Web UI & Automation Guide

CertAutomator features a dark-mode **Cyber Vault** Web UI backed by an automated scheduler, multi-pack storage, one-click API provisioning, and real-time log streaming.

---

## Screenshots

| Certificate Manager | Certificate Details Inspector |
| :---: | :---: |
| ![Certificate Manager](https://raw.githubusercontent.com/lokesh-sg/cert-automator/main/assets/images/Certificate%20Manager.png) | ![Certificate Details](https://raw.githubusercontent.com/lokesh-sg/cert-automator/main/assets/images/Certificate%20Details.png) |

| Service Manager | Add / Edit Service |
| :---: | :---: |
| ![Service Manager](https://raw.githubusercontent.com/lokesh-sg/cert-automator/main/assets/images/Service%20Manager.png) | ![Add Service](https://raw.githubusercontent.com/lokesh-sg/cert-automator/main/assets/images/Add%20Service.png) |

---

## 1. Multi-Pack Certificate Manager

Manage as many independent certificate sets (**Certificate Packs**) as you need:

- **Default (Root) Pack (`default`)**: Stored directly in `CERT_DIR/fullchain.pem` and `CERT_DIR/privkey.enc`. Cannot be deleted.
- **Named Custom Packs**: Stored in `CERT_DIR/<pack-name>/` (allowed characters: `A–Z`, `a–z`, `0–9`, `_`, `-`).
- **Source-Managed Packs (`src-<id>`)**: Automatically created and refreshed by [ACME or NPM Certificate Sources](Certificate-Sources).
- **Chain Support**: Upload leaf certificate, private key, and optional intermediate + root CA files separately — CertAutomator validates PEM syntax, verifies RSA/EC key-to-certificate matching, normalizes newlines, and builds `fullchain.pem`.
- **Bulk Pack Assignment**: Click **Assign** on any pack to open a multi-service checklist modal (with **Select All**) and reassign multiple services atomically via `POST /api/services/bulk-update-pack`.

---

## 2. Certificate Details Inspector

Click **View Cert** (or the inspect icon on any pack) to inspect:

- Full chain breakdown (leaf + every intermediate/root certificate in `fullchain.pem`)
- Subject, Issuer, Serial Number, X.509 Version, Signature Algorithm
- Subject Alternative Names (`DNSName` SANs)
- Expiration timestamp and days remaining
- Key-to-certificate match verification (decrypted transparently in memory from `privkey.enc`)
- Dynamic modal glow: **Green** for valid/healthy chains, **Red** for expired certificates, broken chains, or key mismatches.

---

## 3. Service Manager & Dynamic Forms

Each service card displays live local pack health, remote TLS expiry status, a **live auto-ticking "Last Renewal" timer** (updates every 10 seconds), and quick action buttons:

- **Check**: Queries the remote service's live TLS certificate (HTTPS/API port or SSH file read) and persists `ssl_status`.
- **Renew**: Decrypts the assigned pack's private key to a `0600` temp file, runs the handler, wipes and deletes the temp file, waits 3 seconds, and runs a post-renewal verification check.
- **Delete Expired Certs**: Available in action modals for handlers implementing `cleanup_expired()` (currently **OPNsense** and **Aruba MM/MD**).
- **Live JSON Preview**: Service editors display a live JSON configuration preview with secret fields masked as `"********"`.

### Smart Platform Assistants

- **One-Click Credential Provisioning (`Fetch & Fill`)**: Automatically generates API tokens/keys using temporary admin credentials for **Proxmox VE**, **TrueNAS**, **Portainer**, and **OPNsense** (see `POST /api/provision`).
- **Portainer Auto-Detect (`✨ Auto-Detect (Docker)`)**: Inspects the running Portainer container over SSH (supporting distroless/scratch images) and auto-fills host cert/key bind-mount paths and stable `docker restart <container_name>`.
- **Aruba MM/MD Smart Path Switching**: Switching between `aruba_mm` and `aruba_md` automatically toggles default `config_path` between `/mm/mynode` and `/md`.

---

## 4. Custom Service-Type Aliases

Open **Manage Services → Manage Types** to map friendly labels onto any built-in handler:

- Examples: `Core-Firewall` → `opnsense`, `Campus-Switch` → `aruba_cx`, `Reverse-Proxy` → `linux`, `Custom-Appliance` → `webhook`.
- Aliases are stored in `config.yaml` under `service_types` and resolved transparently by `CertManager.get_handler()` during **renewals**, **expiry checks**, and **expired-certificate cleanup**.

---

## 5. Background Scheduler & Auto-Sync

CertAutomator starts a single daemon watchdog thread (`CertAutomator-Scheduler`) automatically on module load (works under both Gunicorn and direct Python execution):

```text
Container Start
   │
   ▼
Wait until vault unlocked (via UI login OR MASTER_PASSWORD / RECOVERY_KEY env)
   │
   ▼ (10s UX grace delay)
Initial Startup Run:
   1. Pull all configured Certificate Sources (ACME / NPM)
   2. SHA-256 diff each pulled cert against its existing src-<id> pack
   3. Auto-Sync: immediately renew every enabled service linked to a changed pack
   4. Run local certificate health check for all services
   5. Run remote expiry check for all enabled services
   │
   ▼
Sleep until 12:30 AM local time (controlled by TZ env var) → Repeat nightly
```

> [!TIP]
> You can also trigger this exact cycle on demand by clicking **Check Health** in the dashboard (calls `POST /api/health-check`) or clicking **Pull Now** on any source (which also auto-syncs all dependent enabled services if the certificate changed).

---

## 6. Live Logs & Security Settings

- **Live Log Console**: Streams the last 100 lines of `cert_automate.log` via `GET /api/logs`, with an **Auto-Scroll** toggle and HTML-escaped rendering.
- **Settings Modal**:
  - **Change Master Password**: Re-wraps `MVK` in `auth.json` without losing data (requires current password, min 8 chars).
  - **Regenerate Emergency Recovery Key**: Issues a brand-new 32-character key and overwrites `recovery_envelope` (old recovery key is immediately invalidated) with a one-click copy button.
  - **Sign Out**: Clears the authenticated browser session (note: leaves the server process unlocked so background scheduled tasks continue uninterrupted).
