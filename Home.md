# CertAutomator Wiki

> **The Centralized Vault for Automated SSL/TLS Certificate Management**  
> Current release: **`v1.2.2` (`Build 20261220.03`)** · Multi-arch Docker (`linux/amd64`, `linux/arm64`) · Zero-CVE Dependencies

![CertAutomator Main Dashboard](https://raw.githubusercontent.com/lokesh-sg/cert-automator/main/assets/images/CertAutomator%20Dashboard.png)

> [!NOTE]
> CertAutomator is a free, open-source, self-hosted project designed to eliminate manual certificate renewals across homelabs, SMB networks, and HPE Aruba enterprise infrastructure.

---

## What Is CertAutomator?

**CertAutomator** acts as a single source of truth for your SSL/TLS certificates. Instead of logging into Proxmox, TrueNAS, OPNsense, Portainer, switches, and wireless controllers every time a certificate nears expiry, you issue, pull, or upload each certificate **once**. CertAutomator encrypts private keys at rest, detects changes via SHA-256 deduplication, converts formats (PEM / PFX / PKCS#12), and pushes updates using each platform's native API or SSH workflow.

---

## Key Capabilities

| Area | Highlights |
| :--- | :--- |
| **Dual-Envelope Vault** | 256-bit Master Vault Key (`MVK`) encrypts `config.yaml` and private keys (`privkey.enc`) via Fernet AES-256 + PBKDF2HMAC (100,000 SHA-256 iterations). Dual password & 32-character recovery envelopes enable zero-data-loss password resets. |
| **Security Hardening (`v1.2.2`)** | Non-root container (`UID 1000`), global CSRF protection, `HttpOnly`/`SameSite=Lax` cookies, sliding-window auth rate limiting, API secret redaction (`"********"`), zero-wipe temp key deletion, HTTP security headers/CSP, and **0 OSV CVEs** across all 33 installed Python packages. |
| **Automated Sourcing** | Pull certificates automatically via **Native ACME** (Let's Encrypt / ZeroSSL with Cloudflare DNS-01) or over SSH from **Nginx Proxy Manager**, or upload PEM packs manually. |
| **Zero-Touch Scheduling** | Background watchdog runs **10 seconds after vault unlock** and nightly at **12:30 AM** (container `TZ`). Supports unattended boot auto-unlock via `MASTER_PASSWORD` or `RECOVERY_KEY`. |
| **Smart Deduplication** | SHA-256 diffing compares inbound source certificates with active vault packs and triggers downstream syncs only when certificate bytes actually change. |
| **Alias-Aware Dispatch** | Create custom service-type aliases (e.g., `Core-Router` → `opnsense`, `Campus-Switch` → `aruba_cx`) with full renewal, expiry checking, and cleanup resolution. |
| **CLI & Web UI** | Modern Cyber Vault Web UI with live log streaming, chain inspection, bulk pack assignment, and one-click API credential provisioning — plus a standalone CLI batch runner (`main.py`). |

---

## Supported Platforms

### Certificate Sources (2)

| Source Type | Method | Description |
| :--- | :--- | :--- |
| `acme` | ACME v2 + DNS-01 | Native Let's Encrypt / ZeroSSL issuance using Cloudflare DNS-01 validation |
| `npm` | SSH / `docker exec` | Pulls certificates from Nginx Proxy Manager by scanning SANs via `openssl x509` |

### Deployment Targets / Handlers (15)

| Category | Platform | Type Key | Protocol / Transport | Guide |
| :--- | :--- | :--- | :--- | :--- |
| **Virtualization** | Proxmox VE | `proxmox` | HTTPS REST (`:8006`) | [Infrastructure & Storage](Integrations-Infrastructure-and-Storage#1-proxmox-ve-proxmox) |
| **Storage** | TrueNAS SCALE & CORE | `truenas` | WebSocket JSON-RPC / REST v2.0 | [Infrastructure & Storage](Integrations-Infrastructure-and-Storage#2-truenas-scale--core-truenas) |
| **Storage** | OpenMediaVault | `omv` | SSH + embedded helper (`omv-confdbadm`) | [Infrastructure & Storage](Integrations-Infrastructure-and-Storage#4-openmediavault-omv) |
| **Firewall** | OPNsense | `opnsense` | HTTPS REST + Optional SSH (in-place + auto-reload) | [Infrastructure & Storage](Integrations-Infrastructure-and-Storage#3-opnsense-opnsense) |
| **Network (Aruba)** | Aruba ClearPass | `clearpass` | OAuth2 REST + one-time PFX callback | [Aruba Networking](Integrations-Aruba-Networking#1-aruba-clearpass-policy-manager-clearpass) |
| **Network (Aruba)** | Aruba Mobility Master / Conductor | `aruba_mm` | AOS 8 REST (`:4343`) + SCP/SFTP | [Aruba Networking](Integrations-Aruba-Networking#2-aruba-mobility-master--conductor-aruba_mm--controller--gateway-aruba_md) |
| **Network (Aruba)** | Aruba Controller / Gateway | `aruba_md` | AOS 8 REST (`:4343`) + SCP/SFTP | [Aruba Networking](Integrations-Aruba-Networking#2-aruba-mobility-master--conductor-aruba_mm--controller--gateway-aruba_md) |
| **Network (Aruba)** | Aruba CX Switches | `aruba_cx` | AOS-CX REST (`v10.xx`) + SSH fallback | [Aruba Networking](Integrations-Aruba-Networking#3-aruba-cx-switches-aruba_cx) |
| **Network (Aruba)** | Aruba ProCurve / AOS-S Switches | `aruba_aoss` | Interactive SSH + REST `cli_batch` | [Aruba Networking](Integrations-Aruba-Networking#4-aruba-procurve--aos-s-switches-aruba_aoss) |
| **Containers** | Portainer | `portainer` | SSH bind-mount upload + Docker restart | [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks#1-portainer-portainer) |
| **Security / SIEM** | Wazuh Dashboard | `wazuh` | SSH + YAML auto-update + systemd | [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks#2-wazuh-dashboard-wazuh) |
| **Sync / Files** | Syncthing | `syncthing` | SSH (`https-cert.pem` / `https-key.pem`) | [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks#3-syncthing-syncthing) |
| **Dashboard** | Heimdall | `heimdall` | SSH key upload + Docker restart | [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks#4-heimdall-heimdall) |
| **Generic** | Generic Linux | `linux` | SSH / sudo staging + restart command | [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks#5-generic-linux-linux) |
| **Generic** | Generic Webhook | `webhook` | HTTP/HTTPS (`POST`/`PUT`/`PATCH`) | [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks#6-generic-webhook-webhook) |

---

## 60-Second Quick Start

```bash
mkdir -p cert-automator/{certs,backup,logs} && cd cert-automator
touch config.yaml auth.json
chown -R 1000:1000 config.yaml auth.json certs backup logs
```

```yaml
services:
  cert-automator:
    image: lokeshsg/cert-automator:latest
    container_name: cert-automator
    restart: unless-stopped
    ports:
      - "5050:5050"
    volumes:
      - ./config.yaml:/app/config.yaml
      - ./auth.json:/app/auth.json
      - ./certs:/certs
      - ./backup:/backup
      - ./logs:/app/logs
    environment:
      - FLASK_SECRET=replace-with-openssl-rand-hex-32
      - TZ=America/Los_Angeles
```

```bash
docker compose up -d
```

Open `http://localhost:5050` to complete initial vault setup and save your **32-character Emergency Recovery Key**.

---

## Documentation Map

| Guide | What It Covers |
| :--- | :--- |
| [Installation & Quick Start](Installation-and-Quick-Start) | Docker Compose, Docker CLI, UID 1000 permissions, reverse proxy HTTPS, local dev, and CLI batch mode |
| [Environment Variables](Environment-Variables) | Every environment variable, smart path fallback resolution, and unattended auto-unlock |
| [Web UI & Automation Guide](Web-UI-and-Automation-Guide) | Multi-pack manager, chain inspector, bulk assign, aliases, provisioning, scheduler, and live logs |
| [Certificate Sources](Certificate-Sources) | Automated ACME DNS-01 (Cloudflare) and SSH-based Nginx Proxy Manager pulling |
| [Service Integrations Overview](Service-Integrations-Overview) | Side-by-side capability matrix across all 15 handlers |
| [Infrastructure & Storage](Integrations-Infrastructure-and-Storage) | Proxmox VE, TrueNAS SCALE/CORE, OPNsense, and OpenMediaVault |
| [Aruba Networking](Integrations-Aruba-Networking) | ClearPass, Mobility Master/Conductor, Controllers/Gateways, CX, and ProCurve/AOS-S |
| [Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks) | Portainer, Wazuh, Syncthing, Heimdall, Generic Linux, and Generic Webhook |
| [Architecture & Security](Architecture-and-Security) | Source-Storage-Sink design, Dual-Envelope crypto, Mermaid diagram, and security hardening |
| [REST API Reference](REST-API-Reference) | Complete endpoint catalog covering auth, certs, packs, services, sources, types, and downloads |
| [Maintenance, Backup & Recovery](Maintenance-Backup-and-Recovery) | Rolling backups, zero-loss password recovery, factory reset, updates, and migration |
| [Changelog](Changelog) | Release history from `v1.0.0` through `v1.2.2 (Build 20261220.03)` |
