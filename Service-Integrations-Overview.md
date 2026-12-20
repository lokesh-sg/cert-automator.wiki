# Service Integrations Overview

CertAutomator includes **15 built-in certificate deployment handlers** plus full support for **custom service-type aliases**. Every handler is registered in `dev/app/cert_manager.py` and `dev/app/config_manager.py`.

---

## Master Capability Matrix

| Handler Type | Platform | Primary Method | Default Port(s) | Remote Expiry Check | Provision / Detect | Expired Cleanup | CLI Batch (`main.py`) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `proxmox` | Proxmox VE | HTTPS REST API | `8006` | TLS `:8006` | Token Provision | — | Yes |
| `truenas` | TrueNAS SCALE / CORE | WebSocket JSON-RPC *(REST v2.0 fallback)* | `443` | TLS `:443` | API Key Provision | Auto deletes previous cert | Yes |
| `opnsense` | OPNsense | HTTPS REST + Optional SSH (in-place + auto-reload) | `443` / `22` | TLS `:443` | API Key Provision | Yes (`AutoRenew-*` / `CertAutomator-*`) | Yes |
| `omv` | OpenMediaVault | SSH + embedded helper (`omv-confdbadm`) | `22` | SSH / TLS | Zero-config helper | — | — |
| `clearpass` | Aruba ClearPass | OAuth2 REST + callback PFX pull | `443` + `:5050` | TLS `:443` | — | — | Yes |
| `aruba_mm` | Aruba Mobility Master / Conductor | AOS 8 REST + SCP/SFTP *(SSH fallback)* | `4343` + `22` | TLS `:4343` | — | Yes (prefix match) | Yes |
| `aruba_md` | Aruba Controller / Gateway | AOS 8 REST + SCP/SFTP *(SSH fallback)* | `4343` + `22` | TLS `:4343` | — | Yes (prefix match) | Yes |
| `aruba_cx` | Aruba CX Switches (AOS-CX) | REST `v10.xx` *(SSH fallback)* | `443` + `22` | TLS `:443` | — | — | Yes |
| `aruba_aoss` | Aruba ProCurve / AOS-S Switches | Interactive SSH + REST `cli_batch` | `22` + `443` | TLS `:443` | — | — | Yes |
| `portainer` | Portainer | SSH bind-mount upload + Docker restart | `22` / `9443` | TLS `:9443` | JWT + Path Auto-Detect | — | — |
| `wazuh` | Wazuh Dashboard | SSH + YAML auto-update + systemd | `22` | SSH file read | — | — | Yes |
| `syncthing` | Syncthing | SSH (`https-cert.pem` / `https-key.pem`) | `22` | SSH file read | — | — | Yes |
| `heimdall` | Heimdall | SSH key upload + Docker restart | `22` | — | — | — | Yes |
| `linux` | Generic Linux | SSH / sudo staging + restart command | `22` | SSH file read | — | — | — |
| `webhook` | Generic Webhook | HTTP/HTTPS (`POST`/`PUT`/`PATCH`) | Custom | — | — | — | — |

---

## Detailed Guides

- **[Infrastructure & Storage](Integrations-Infrastructure-and-Storage)** — Proxmox VE, TrueNAS SCALE/CORE, OPNsense, OpenMediaVault
- **[Aruba Networking](Integrations-Aruba-Networking)** — ClearPass, Mobility Master/Conductor, Controller/Gateway, Aruba CX, ProCurve/AOS-S
- **[Containers, Linux & Webhooks](Integrations-Containers-Linux-and-Webhooks)** — Portainer, Wazuh Dashboard, Syncthing, Heimdall, Generic Linux, Generic Webhook

---

## Custom Service-Type Aliases

Built-in types are stored in `config.yaml` under `service_types` and automatically merged with `DEFAULT_TYPES` on read for backward compatibility. You can define aliases in **Manage Services → Manage Types** (or via `POST /api/types`):

- Example: map `"Firewall-Prod"` → `"opnsense"` or `"Lab-Switch"` → `"aruba_cx"`.
- As of `v1.2.2`, `CertManager.renew_service()`, `CertManager.check_service_expiry()`, and `CertManager.cleanup_service()` all resolve aliases through `CertManager.get_handler()`.

> [!NOTE]
> `BaseSSHHandler` supports password or SSH key authentication (`ssh_key_path`) with automatic `sudo -S` staging via randomized `/tmp/certauto_<uuid>` paths (`chmod 600`) and ownership cloning (`chown --reference`).
