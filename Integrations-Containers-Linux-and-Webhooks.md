# Integrations: Containers, Linux & Webhooks

Setup guides for **Portainer**, **Wazuh Dashboard**, **Syncthing**, **Heimdall**, **Generic Linux**, and **Generic Webhook**.

> [!NOTE]
> All SSH-based handlers extending `BaseSSHHandler` (`portainer`, `wazuh`, `syncthing`, `linux`, `omv`) automatically handle elevated paths by staging to a randomized `/tmp/certauto_<uuid>` file (`chmod 600`), running `sudo -S mv`, and cloning ownership with `chown --reference`.

---

## 1. Portainer (`portainer`)

- **Handler:** `dev/app/portainer_handler.py` (extends `BaseSSHHandler`)
- **Method:** SSH host bind-mount upload + `docker restart`
- **Remote Expiry Check:** TLS probe on port `9443`
- **Auto-Detect & Provisioning:**
  - **Path Auto-Detect (`✨ Auto-Detect (Docker)`)**: `POST /api/detect-paths`
  - **JWT Provisioning:** `POST /api/provision` (`type: "portainer"`, calls `POST /api/auth`)

### Distroless Auto-Detection & Self-Healing
- Portainer CE uses a scratch/distroless image without `ls` or `/bin/sh`. Auto-Detect inspects the container's CLI flags (`--sslcert`, `--sslkey`/`--tlskey`) and host bind mounts via `docker inspect` and checks standard `/data` paths directly on the **host OS**.
- Saves the stable **container name** (e.g., `docker restart portainer`) instead of ephemeral container IDs.
- If a container ID ever becomes stale after recreation, `renew()` automatically locates the running container matching `portainer` and retries `docker restart <active_name>` (validating container names strictly with `^[A-Za-z0-9][A-Za-z0-9_.-]*$`).

### Configuration Fields

| Field | Required | Description |
| :--- | :---: | :--- |
| `type` | Yes | `portainer` |
| `host` | Yes | Docker host IP/hostname |
| `user` | Yes | SSH username (Docker or `sudo` access) |
| `password` / `ssh_key_path` | One | SSH authentication |
| `remote_cert_path` | Yes | Host bind-mount path to `cert.pem` |
| `remote_key_path` | Yes | Host bind-mount path to `key.pem` |
| `restart_cmd` | Yes | e.g., `docker restart portainer` |

---

## 2. Wazuh Dashboard (`wazuh`)

- **Handler:** `dev/app/wazuh_handler.py` (extends `BaseSSHHandler`)
- **Method:** SSH upload + strict permission enforcement + YAML auto-correction + `systemctl restart`
- **Port:** `22` (SSH)

### Default Paths
- **Certificate:** `/etc/wazuh-dashboard/certs/fullchain.pem`
- **Private Key:** `/etc/wazuh-dashboard/certs/privkey.pem`
- **Restart Command:** `systemctl restart wazuh-dashboard`

### How It Works
1. Uploads cert and key via `BaseSSHHandler._upload_to_remote()`.
2. Enforces Wazuh's strict permissions via `sudo`:
   - Directory: `chown wazuh-dashboard:wazuh-dashboard` + `chmod 500`
   - Files: `chown wazuh-dashboard:wazuh-dashboard` + `chmod 440`
3. Scans `/etc/wazuh-dashboard/opensearch_dashboards.yml` and updates `server.ssl.certificate` and `server.ssl.key` via regex if they differ (staging safely via a randomized `/tmp/wazuh_cfg_<uuid>.yml` with `chmod 600`), preserving all comments and structure.
4. Restarts `wazuh-dashboard`.

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `wazuh` | Service type |
| `host` | Yes | — | Wazuh Dashboard host IP/hostname |
| `user` | Yes | — | SSH username (`root` or sudoer) |
| `password` / `ssh_key_path` | One | — | SSH authentication |
| `cert_path` | No | `/etc/wazuh-dashboard/certs/fullchain.pem` | Optional cert path override |
| `key_path` | No | `/etc/wazuh-dashboard/certs/privkey.pem` | Optional key path override |
| `restart_cmd` | No | `systemctl restart wazuh-dashboard` | Optional restart command override |

---

## 3. Syncthing (`syncthing`)

- **Handler:** `dev/app/syncthing_handler.py` (extends `BaseSSHHandler`)
- **Method:** SSH upload + service restart
- **Remote Expiry Check:** Reads `<remote_cert_path>/https-cert.pem` over SSH

### How It Works
Uploads directly to Syncthing's expected filenames inside the configured directory:
- `<remote_cert_path>/https-cert.pem`
- `<remote_cert_path>/https-key.pem`

Clones directory ownership, then executes `restart_cmd`.

### Configuration Fields

| Field | Required | Description |
| :--- | :---: | :--- |
| `type` | Yes | `syncthing` |
| `host` | Yes | Syncthing host IP/hostname |
| `user` | Yes | SSH username |
| `password` / `ssh_key_path` | One | SSH authentication |
| `remote_cert_path` | Yes | Syncthing config directory containing `https-cert.pem` / `https-key.pem` |
| `restart_cmd` | Yes | e.g., `systemctl restart syncthing@user` or `docker restart syncthing` |

---

## 4. Heimdall (`heimdall`)

- **Handler:** `dev/app/heimdall_handler.py`
- **Method:** Direct SSH key-based SFTP upload + optional `docker restart`

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `heimdall` | Service type |
| `host` | Yes | — | Heimdall Docker host IP/hostname |
| `ssh_user` | Yes | — | SSH username *(note key name `ssh_user`)* |
| `ssh_key_path` | No | — | Path to SSH private key on CertAutomator host |
| `cert_path` | No | `/data/heimdall/config/keys/fullchain1.pem` | Target certificate path |
| `key_path` | No | `/data/heimdall/config/keys/privkey1.pem` | Target key path |
| `container_name` | No | — | Optional Docker container name to restart (validated with `^[A-Za-z0-9][A-Za-z0-9_.-]*$`) |

---

## 5. Generic Linux (`linux`)

- **Handler:** `dev/app/linux_handler.py` (extends `BaseSSHHandler`)
- **Method:** SSH / `sudo` upload + ownership cloning + restart command
- **Ideal For:** Nginx, Apache, Caddy, HAProxy, Unbound, Docker volumes, or any Linux daemon.

### Configuration Fields

| Field | Required | Description |
| :--- | :---: | :--- |
| `type` | Yes | `linux` |
| `host` | Yes | Server IP/hostname |
| `user` | Yes | SSH username |
| `password` / `ssh_key_path` | One | SSH authentication |
| `remote_cert_path` | Yes | Exact remote path for `fullchain.pem` |
| `remote_key_path` | Yes | Exact remote path for `privkey.pem` |
| `restart_cmd` | Yes | e.g., `systemctl reload nginx` |

---

## 6. Generic Webhook (`webhook`)

- **Handler:** `dev/app/webhook_handler.py`
- **Method:** HTTP / HTTPS request with templated payload (**30-second timeout**)
- **Security Controls (`v1.2.2`):**
  - Strictly allows only `http://` and `https://` URLs with a valid host.
  - Allows only `POST`, `PUT`, or `PATCH`.
  - Rejects any header key or value containing `\r` or `\n` (CRLF header injection protection).
  - Supports configurable TLS verification via `verify_ssl` (defaults to **`true`**).

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `type` | Yes | `webhook` | Service type (or create a custom alias targeting `webhook`) |
| `url` | Yes | — | Target `http://` or `https://` endpoint |
| `method` | No | `POST` | `POST`, `PUT`, or `PATCH` |
| `headers` | No | `{}` | JSON object of HTTP headers (e.g., `Authorization`, `Content-Type`) |
| `body_template` | No | `{}` | Template supporting `{CERT}`, `{KEY}`, and `{CHAIN}` placeholders |
| `verify_ssl` | No | `true` | Set `false` only for internal targets with self-signed certificates |

### Example Payload Template

```json
{
  "certificate": "{CERT}",
  "private_key": "{KEY}",
  "chain": "{CHAIN}"
}
```

### Example Headers

```json
{
  "Authorization": "Bearer YOUR_ACCESS_TOKEN",
  "Content-Type": "application/json"
}
```

> [!TIP]
> Responses in the `200–299` range are treated as success. Any other status code logs the HTTP status and first 200 characters of the response body.
