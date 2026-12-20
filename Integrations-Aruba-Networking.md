# Integrations: Aruba Networking

CertAutomator provides native certificate automation across the **HPE Aruba Networking** portfolio:

1. **Aruba ClearPass Policy Manager (`clearpass`)**
2. **Aruba Mobility Master / Conductor (`aruba_mm`)** — AOS 8
3. **Aruba Controller / Gateway / Managed Device (`aruba_md`)** — AOS 8
4. **Aruba CX Switches (`aruba_cx`)** — AOS-CX
5. **Aruba ProCurve / ArubaOS-Switch (`aruba_aoss`)** — AOS-S

---

## 1. Aruba ClearPass Policy Manager (`clearpass`)

- **Handler:** `dev/app/clearpass_handler.py`
- **Method:** OAuth2 REST API + temporary one-time PKCS#12 (`.pfx`) HTTP callback pull

### Prerequisites (ClearPass Guest)
1. Ensure **OAuth2 API User Access** is enabled.
2. Log into **ClearPass Guest** → **Administration → API Services → API Clients**.
3. Click **Create API client**:
   - **Name:** `cert-automate`
   - **Operator Profile:** `Super Administrator` (or custom profile with `Certificates > Read, Write`)
   - **Grant Type:** **Client credentials**
4. Save the displayed **Client ID** and **Client Secret** immediately.

### How It Works
1. Packages `fullchain.pem` + `privkey.pem` into a temporary `0600` `.pfx` file in `/tmp/clearpass_*.pfx` using OpenSSL (`-legacy` fallback, passphrase passed securely via `env:PFX_PASS` — never exposed in process `argv`).
2. Iterates through the primary `host` and every node in `additional_nodes`:
   - Obtains an OAuth2 bearer token via `POST <host>/api/oauth`.
   - Discovers cluster Server UUIDs via `GET <host>/api/cluster/server`.
   - Registers a **fresh, one-time-use, 10-minute token** (`secrets.token_urlsafe(32)`) per server node so Publisher and Subscribers never collide on consumed tokens.
   - Issues `PUT <host>/api/server-cert/name/<uuid>/<usage>` with `pkcs12_file_url` (`http://<callback_host>:5050/api/download/<token>/clearpass.pfx`) and `pkcs12_passphrase`.
3. Deletes the temporary `.pfx` file in a `finally` block.

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `clearpass` | Service type |
| `host` | Yes | — | Primary Publisher IP/hostname (`https://` auto-prepended) |
| `client_id` | Yes | — | OAuth2 API Client ID |
| `client_secret` | Yes | — | OAuth2 API Client Secret (encrypted at rest; masked in API) |
| `cert_usage` | No | `https` | `HTTPS`, `HTTPS(RSA)`, `HTTPS(ECC)`, `RADIUS`, `RadSec`, or `Database` |
| `pfx_password` | No | Random 16-char alphanumeric | Optional PKCS#12 export passphrase |
| `callback_host` | No | Auto-detected local IP | Reachable IP/hostname of CertAutomator so ClearPass can download the PFX on port `5050` |
| `additional_nodes` | No | — | Comma-separated Subscriber IPs/hostnames (e.g., `10.1.1.2, 10.1.1.3`) |

> [!TIP]
> If ClearPass returns HTTP `422` during import, verify `callback_host` is reachable from the ClearPass nodes on TCP port `5050`.

---

## 2. Aruba Mobility Master / Conductor (`aruba_mm`) & Controller / Gateway (`aruba_md`)

- **Handler:** `dev/app/aruba_aos8_handler.py` (`ArubaAOS8Handler`, `ArubaMobilityMasterHandler`, `ArubaControllerHandler`)
- **Method:** Hybrid **AOS 8 REST API (`:4343`) + SCP/SFTP flash staging** (with SSH CLI fallback)
- **Remote Expiry Check:** TLS probe on port `4343`
- **Expired Certificate Cleanup:** Yes (**Delete Expired Certs** button / `cleanup_expired()`)

### Prerequisites (AOS 8 CLI)
```text
configure terminal
  service scp
end
write memory
```
Ensure HTTPS port `4343` and SSH/SCP port `22` are reachable from CertAutomator.

### Renewal Workflow
1. Authenticates via `POST https://<host>:4343/v1/api/login` (`UIDARUBA` token + optional `X-CSRF-Token` for AOS 8.7+).
2. Packages a combined `.pem` bundle (or `.pfx` / PKCS#12 via OpenSSL with `-legacy` fallback and `env:PFX_PASS`).
3. Stages the bundle to device flash via native SCP sink (with SFTP fallback).
4. Optionally imports intermediate/root CA certificates as `TrustedCA` (`<prefix>-ca`).
5. Imports `ServerCert` via `/v1/configuration/object/crypto_local_pki_cert` (fallback: `crypto_local_pki`, then SSH `crypto pki-import`).
6. Binds to `web_server` (`switch_cert` / `cp_cert`, fallback: `httpd_wrap_prof`) unless set to `import-only`.
7. Commits via an isolated `POST /v1/configuration/object/write_memory` (`{}`) and logs out cleanly.

### Configuration Fields

| Field | Default | Description |
| :--- | :--- | :--- |
| `type` | `aruba_mm` / `aruba_md` | Mobility Master/Conductor (`aruba_mm`) or Controller/Gateway (`aruba_md`) |
| `host` | — | Device hostname or IP (optional `https://` stripped automatically) |
| `user` | `admin` | Admin username with read/write API + SCP access |
| `password` | — | Account password |
| `api_port` | `4343` | AOS 8 WebUI / REST API port |
| `ssh_port` | `22` | SCP/SFTP staging & CLI fallback port |
| `config_path` | `/mm/mynode` (`aruba_mm`) / `/md` (`aruba_md`) | AOS 8 hierarchy node path (auto-switched in Web UI) |
| `cert_name_prefix` | `certautomator` | Base certificate name prefix |
| `cert_format` | `pem` | `pem` (recommended) or `pfx` (PKCS#12) |
| `pfx_password` | Auto-generated | Optional ASCII passphrase for `pfx` format |
| `cert_usage` | `switch-cert` | `switch-cert`, `cp-cert`, `both`, or `import-only` |
| `enable_password` | Optional | Used if SSH fallback starts in user EXEC (`>`) mode |
| `rotate_cert_name` | Enabled | Appends `-YYYYMMDD-<hex>` to avoid collisions with the active bound cert |
| `upload_ca_chain` | Disabled | Also imports intermediate/root certs as `TrustedCA` |

### Expired Certificate Cleanup
Queries `show crypto-local pki ServerCert` via `/v1/configuration/showcommand`, removes **only expired, unused** certificates matching the configured prefix, and commits `write_memory`.

---

## 3. Aruba CX Switches (`aruba_cx`)

- **Handler:** `dev/app/aruba_cx_handler.py`
- **Method:** Native **AOS-CX REST API (`v10.xx`)** with optional SSH CLI fallback

### Prerequisites (AOS-CX CLI)
```text
switch(config)# https-server rest access-mode read-write
switch(config)# https-server vrf mgmt
switch(config)# write memory
```
*(Replace `mgmt` with `default` or your management VRF if applicable.)*

### Renewal Workflow
1. Auto-discovers the highest supported REST API version via `GET /rest/` (probes `v10.15` → `v10.04`) and logs in via `POST /rest/<ver>/login`.
2. Splits `fullchain.pem` into leaf + CA chain and enforces the **32-character** AOS-CX name limit.
3. Upserts the Trust Anchor profile at `/system/pki_ta_profiles` (when enabled and a CA chain is present).
4. Uploads the leaf cert + private key via `/system/pki_x509_certificates` (fallback: `/certificates`). Handles HTTP `409` conflicts by updating in place or rotating within 32 characters.
5. Fetches `GET /system?selector=configuration`, **preserves all existing `certificate_association` entries**, updates only configured applications, and applies via `PUT /system?selector=configuration` (fallback: `PATCH /system`). Handles HTTPS daemon reload disconnects gracefully.
6. Saves `running-config` → `startup-config` via `PUT /fullconfigs/startup-config?from=/rest/<ver>/fullconfigs/running-config` (re-logging in if needed after reload).

### Configuration Fields

| Field | Default | Description |
| :--- | :--- | :--- |
| `type` | `aruba_cx` | Aruba CX Switch (AOS-CX) |
| `user` | `admin` | Switch administrator username |
| `password` | — | Switch password |
| `port` | `443` | Switch HTTPS / REST API port |
| `api_version` | `auto` | `auto` or pin `v10.15`–`v10.04` |
| `cert_name` | `certautomator` | Max 32 alphanumeric/`-`/`_` chars |
| `ta_profile_name` | `certautomator-ca` | Max 32 chars |
| `applications` | `https-server` | Comma-separated: `https-server`, `captive-portal`, `radsec-client`, `syslog-client`, `est-client`, `dot1x-supplicant` |
| `upload_ca_chain` | Enabled | Upserts root/intermediate CAs to `/system/pki_ta_profiles` |
| `save_config` | Enabled | Saves `running-config` to `startup-config` |
| `ssh_fallback` | Enabled | Falls back to interactive SSH `crypto pki` if REST login/import is rejected |

---

## 4. Aruba ProCurve / AOS-S Switches (`aruba_aoss`)

- **Handler:** `dev/app/aruba_aoss_handler.py`
- **Method:** Interactive **SSH CLI** (`Ctrl-D` PEM streaming) + **AOS-S REST API** (`/rest/vX/cli_batch`)

### Prerequisites (AOS-S CLI)
```text
switch(config)# web-management ssl
switch(config)# rest-interface
switch(config)# write memory
```

### Deployment Modes

> [!IMPORTANT]
> **Classic ProCurve Limitation:** Many older ProCurve / ArubaOS-Switch firmware releases prohibit importing external private keys and require generating the keypair locally on-switch (`crypto pki create-csr`).

| Mode | Behavior | When to Use |
| :--- | :--- | :--- |
| `auto` *(default)* | Imports TA profile (if present), attempts full PEM cert + key import via `crypto pki certificate <name>`, binds `https-server`, and saves config. | Newer AOS-S builds allowing external PEM key imports. Reports a clear message pointing to `signed_csr` or `ta_only` if firmware rejects external keys. |
| `signed_csr` | Imports TA profile (if present) and installs the CA-signed leaf cert for a pending on-switch CSR (`crypto pki install-signed-certificate`). | Classic ProCurve / AOS-S switches using an on-switch CSR keypair. |
| `ta_only` | Updates only the Trust Anchor CA profile (`crypto pki ta-profile <name>`). | Rotating root/intermediate CA trust anchors only. |

### Configuration Fields

| Field | Default | Description |
| :--- | :--- | :--- |
| `type` | `aruba_aoss` | Aruba ProCurve / AOS-S Switch |
| `user` | `manager` | Manager username |
| `password` | — | Account password |
| `enable_password` | Optional | Used if SSH shell starts in operator (`>`) mode |
| `port` | `443` | REST API and TLS expiry check port |
| `ssh_port` | `22` | Interactive CLI SSH port |
| `api_version` | `auto` | `auto` or pin `v8`, `v7`, `v6`, `v4`, `v3`, `v1` |
| `mode` | `auto` | `auto`, `signed_csr`, or `ta_only` |
| `cert_name` | `certautomator` | Certificate profile name (`auto` mode) |
| `ta_profile_name` | `certautomator-ca` | Trust Anchor profile name |
| `use_rest_api` | Enabled | Uses `/rest/vX/cli_batch` (fallback `/cli` → SSH) to bind and save config |
