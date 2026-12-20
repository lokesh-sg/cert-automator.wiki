# Integrations: Infrastructure & Storage

Setup guides for virtualization, storage, and firewall targets: **Proxmox VE**, **TrueNAS SCALE / CORE**, **OPNsense**, and **OpenMediaVault**.

---

## 1. Proxmox VE (`proxmox`)

- **Handler:** `dev/app/proxmox_handler.py`
- **Method:** HTTPS REST API (`https://<host>:8006/api2/json`)
- **Remote Expiry Check:** TLS probe on port `8006`
- **One-Click Provisioning:** Yes (`POST /api/provision` with `type: "proxmox"`)

### How It Works
1. Queries `GET /api2/json/nodes` to **auto-detect the local node name** (checks `local == 1`, falling back to the first returned node, or the configured `node` value).
2. Uploads `fullchain.pem` and `privkey.pem` via `POST /api2/json/nodes/<node>/certificates/custom` with `force=1` and `restart=1` (automatically restarts `pveproxy`).
3. Authenticates using `Authorization: PVEAPIToken=<token_id>=<token_secret>`.

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `proxmox` | Service type |
| `host` | Yes | — | Proxmox hostname or IP (port `8006` assumed) |
| `node` | No | `pve` | Fallback node name if auto-detection fails |
| `token_id` | Yes | — | API Token ID (`user@realm!tokenname`) |
| `token_secret` | Yes | — | API Token secret (encrypted at rest; masked in API) |

### One-Click Token Provisioning
In the Service Editor, enter temporary credentials (e.g. `root@pam` + password) and click **Fetch & Fill**. CertAutomator calls `/access/ticket`, detects the node name, and creates a token `cert-auto-<timestamp>` with `privsep=0`.

> [!NOTE]
> `ProxmoxHandler` connects with `verify=False` and a 10-second timeout so initial self-signed Proxmox certificates work out of the box.

---

## 2. TrueNAS SCALE & CORE (`truenas`)

- **Handler:** `dev/app/truenas_handler.py`
- **Primary Method:** WebSocket JSON-RPC (`wss://<host>/api/current`)
- **Fallback Method:** REST API v2.0 (`https://<host>/api/v2.0`)
- **One-Click Provisioning:** Yes (`POST /api/provision` with `type: "truenas"`)

### How It Works
1. **Primary (WebSocket JSON-RPC):**
   - Authenticates via `auth.login_with_api_key`.
   - Uploads a timestamped certificate (`auto-cert-<timestamp>`) via `certificate.create` (`CERTIFICATE_CREATE_IMPORTED`).
   - Handles TrueNAS SCALE async job IDs via `core.job_wait`, then polls `certificate.query` (up to 15 × 2s = 30s) until the certificate is indexed by name.
   - Reads the active `ui_certificate` from `system.general.config`.
   - Activates the new certificate via `system.general.update`, handling expected Nginx reload connection drops gracefully, and triggers `system.general.ui_restart`.
   - Waits **15 seconds**, reconnects to verify the active certificate ID/name, and **deletes the previous certificate** (`certificate.delete`).
2. **Fallback (REST API v2.0):**
   - Automatically engages if WebSocket renewal fails, performing the equivalent upload (`POST /certificate`), job polling (`GET /job/id/<id>`), activation (`PUT /system/general`), `POST /system/general/ui_restart`, 15s wait + verification, and `DELETE /certificate/id/<old_id>`.

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `truenas` | Service type |
| `host` | Yes | — | TrueNAS hostname or IP |
| `api_key` | Yes | — | TrueNAS API key (encrypted at rest; masked in API) |

### One-Click API Key Provisioning
Click **Fetch & Fill** with a TrueNAS admin username/password. CertAutomator generates a key named `cert-auto-prov-<timestamp>` via WebSocket `auth.generate_api_key` (falling back to REST `POST /api/v2.0/api_key`).

---

## 3. OPNsense (`opnsense`)

- **Handler:** `dev/app/opnsense_handler.py`
- **Primary Method:** In-place HTTPS REST API (`POST /api/trust/cert/set/<uuid>`) + `config.xml` auto-discovery
- **Optional SSH Enhancements:** Native PHP `config.inc` (`write_config()`) fallback, stale duplicate `refid` consolidation, initial WebGUI binding, and `configctl webgui restart`
- **One-Click Provisioning:** Yes (`POST /api/provision` with `type: "opnsense"`)
- **Expired Certificate Cleanup:** Yes (**Delete Expired Certs** button / `POST /api/cleanup/<name>`)

### How Zero-Touch In-Place Renewal Works (`v1.2.2 Build 20261220.03+`)
1. **Inspects `config.xml` & Trust Store:** Reads `/conf/config.xml` over SSH (or falls back to `GET /api/core/backup/download/this`), parses `<cert>` entries (CN, SANs, `refid`, `uuid`, `descr`), and walks the entire XML tree (skipping `<cert>`/`<ca>` definitions) to map every reference (including comma-separated lists such as HAProxy `ssl_certificates`) to OPNsense subsystems.
2. **Supported Subsystems (13):** `webgui`, `haproxy`, `openvpn`, `ipsec` (`swanctl`), `captiveportal`, `nginx`, `caddy`, `unbound`, `syslog`, `monit`, `freeradius`, `proxy` (`postfix`), and `bind`.
3. **Auto-Selects Target Certificate:** Priority order is explicit `cert_uuid` → explicit `cert_descr` → active (`in_use`) cert matching the incoming CN/SAN (preferring WebGUI, then highest reference count) → existing `AutoRenew-*` / `CertAutomator-*` cert matching CN/SAN → first-time import (`POST /api/trust/cert/add`).
4. **Updates In-Place (Preserving `refid`):**
   - Calls `POST /api/trust/cert/set/<uuid>` and verifies `refid` was preserved so every bound service keeps working without manual reassignment.
   - If REST `/set/<uuid>` fails or alters `refid` (or when consolidating stale duplicate `refid`s for the same domain, or binding `<ssl-certref>` on first-time import), safely stages randomized `/tmp/opn_<nonce>_{cert.pem,key.pem,apply.php}` files (`chmod 600`, `shlex.quote`d `argv`, strict ID regex validation, removed in `finally`) and updates `config.xml` via OPNsense's native `config.inc` + `write_config()`.
5. **Automatically Reloads Affected Services (`webgui` Last):**
   - Reloads all non-WebGUI affected services **first** via plugin REST `POST /api/<svc>/service/reconfigure` (falling back to SSH `configctl <svc> restart` / `configctl strongswan restart`).
   - Restarts **`webgui` last** via SSH `configctl webgui restart` (handling expected lighttpd connection drops gracefully).

> [!NOTE]
> **API-Only Mode (No SSH):** If SSH credentials are omitted, CertAutomator still updates certificates in-place and reloads plugin services via REST APIs, and returns `manual_activation: true` with a reminder to restart/assign WebGUI manually (or add SSH credentials).

### Expired Certificate Cleanup
Running **Delete Expired Certs** calls `POST /api/trust/cert/del/<uuid>` **only** for expired certificates matching `"AutoRenew-"` or `"CertAutomator-"` in their description (leaving unrelated or active certificates untouched).

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `opnsense` | Service type |
| `host` | Yes | — | OPNsense hostname or IP |
| `api_key` | Yes | — | OPNsense API key |
| `api_secret` | Yes | — | OPNsense API secret (encrypted at rest; masked in API) |
| `update_mode` | No | `in_place` | `in_place` (preserve `refid`, recommended) or `add_new` (import new & rebind) |
| `cert_descr` | No | Auto-detect | Optional target certificate description (auto-detects by CN/SAN if blank) |
| `ssh_user` | No | — | Optional SSH username (e.g., `root`) for auto-reload, PHP fallback & ref consolidation |
| `ssh_password` | No | — | Optional SSH password (encrypted at rest; masked as `"********"` in API) |
| `ssh_key_path` | No | — | Optional SSH private key path inside container |
| `ssh_port` | No | `22` | SSH port |
| `auto_reload_services` | No | `true` | Automatically reload affected plugins & WebGUI |
| `auto_consolidate_refs` | No | `true` | Consolidate stale duplicate refs for the same CN / managed prefix |

### One-Click API Key Provisioning
Use **Fetch & Fill** with OPNsense admin credentials: CertAutomator logs into the WebGUI session, finds the user UUID (via `/api/core/user/searchUser` or legacy `/system_usermanager.php`), and downloads a fresh keypair via `/api/core/user/createApiKey` (fallback: `act=newapikey`).

---

## 4. OpenMediaVault (`omv`)

- **Handler:** `dev/app/omv_handler.py`
- **Method:** SSH + auto-deployed helper script (`omv-confdbadm`, `omv-salt`)
- **Port:** `22` (SSH)

### Prerequisites
1. SSH access with a user able to run `sudo` (or `root`).
2. **One existing SSL certificate** created in OMV (**System → Certificates → SSL**) and assigned to the Workbench (**System → Workbench**).

### How It Works ("Zero-Config Helper")
1. Uploads an embedded helper script to `/tmp/omv_cert_helper.sh` (no manual installation required) and stages certificate files in `/tmp/`.
2. Auto-discovers the active certificate UUID from `config.xml` (or uses the optional configured `uuid`).
3. Runs the helper via `sudo`:
   - Updates the OMV database (`omv-confdbadm update conf.system.certificate.ssl`) with comment `CertAutomator Renewed: YYYY-MM-DD HH:MM:SS`.
   - Overwrites `/etc/ssl/certs/openmediavault-<UUID>.crt` (`0644`) and `/etc/ssl/private/openmediavault-<UUID>.key` (`0600`, `root:ssl-cert`).
   - Runs `omv-salt deploy run nginx` and `systemctl restart nginx`.
4. Cleans up temporary staging files and **verifies the deployed certificate serial number on disk** matches the source certificate.

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `omv` | Service type |
| `host` | Yes | — | OMV hostname or IP |
| `user` | Yes | — | SSH username (`root` or sudoer) |
| `password` | No | — | SSH password (also used for `sudo -S`) |
| `uuid` | No | Auto-detected | Optional certificate UUID override if auto-discovery fails |
