# Installation & Quick Start

CertAutomator ships as a hardened, non-root, multi-architecture Docker image supporting **`linux/amd64`** and **`linux/arm64`**. It can also be run locally for development or invoked directly as a CLI batch tool.

---

## 1. Docker Compose (Recommended)

### Step 1: Prepare Host Files & Permissions

> [!IMPORTANT]
> **UID 1000 Requirement:** The container runs as non-root user `appuser` (`UID 1000`, `GID 1000`). Pre-create `config.yaml` and `auth.json` as **files** (not directories) and assign ownership before starting the container.

```bash
mkdir -p cert-automator/{certs,backup,logs}
cd cert-automator
touch config.yaml auth.json
chown -R 1000:1000 config.yaml auth.json certs backup logs
```

### Step 2: Generate a Session Secret

```bash
openssl rand -hex 32
```

### Step 3: Create `docker-compose.yml`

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
      # Optional: mount SSH private keys read-only if using SSH key auth
      # - ./ssh_keys:/keys:ro
    environment:
      - FLASK_SECRET=paste-your-64-char-hex-secret-here
      - TZ=America/Los_Angeles
      # Enable when served behind HTTPS (reverse proxy / TLS terminator):
      # - USE_HTTPS=true
      # Optional: unattended auto-unlock on reboot (choose ONE):
      # - RECOVERY_KEY=your-32-char-emergency-recovery-key
      # - MASTER_PASSWORD=your-master-password
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5050/api/health"]
      interval: 1m
      timeout: 10s
      retries: 3
    network_mode: bridge
```

> [!TIP]
> You do **not** need to set `CERT_DIR` or `BACKUP_DIR` when mounting `/certs` and `/backup` — CertAutomator automatically detects those writable Docker mount points. See [Environment Variables](Environment-Variables) for full path resolution rules.

### Step 4: Launch

```bash
docker compose up -d
docker compose logs -f
```

---

## 2. Docker CLI

Available tags for the current release:

```bash
# Latest stable multi-arch release
docker pull lokeshsg/cert-automator:latest

# Minor/patch series tag
docker pull lokeshsg/cert-automator:v1.2.2

# Immutable build tag
docker pull lokeshsg/cert-automator:v1.2.2.20261220.03
```

Run directly:

```bash
docker run -d \
  --name cert-automator \
  --restart unless-stopped \
  -p 5050:5050 \
  -e FLASK_SECRET="$(openssl rand -hex 32)" \
  -e TZ=UTC \
  -v "$(pwd)/config.yaml:/app/config.yaml" \
  -v "$(pwd)/auth.json:/app/auth.json" \
  -v "$(pwd)/certs:/certs" \
  -v "$(pwd)/backup:/backup" \
  -v "$(pwd)/logs:/app/logs" \
  lokeshsg/cert-automator:latest
```

---

## 3. Initial Vault Setup (`/setup`)

1. Open `http://<server-ip>:5050` in your browser.
2. Fresh installs with missing or empty `auth.json` automatically redirect to `/setup`.
3. Choose an admin username and a **Master Password** (minimum **8 characters**).
4. Click to initialize the vault:
   - CertAutomator generates a random 256-bit **Master Vault Key (`MVK`)** and a **32-character Emergency Recovery Key**.
   - Both envelopes are written to `auth.json` with `0600` permissions.
   - Copy and store the **Emergency Recovery Key** in a password manager immediately (it is **never** written to logs).
5. Once configured, `POST /setup` is permanently locked (`HTTP 403`) to prevent unauthenticated re-initialization.

> [!NOTE]
> The container runs Gunicorn with **1 worker and 4 threads** (`gunicorn -w 1 --threads 4 -b 0.0.0.0:5050 app.server:app`). A single worker is intentional to guarantee that the background scheduler runs only once and that one-time ClearPass download tokens stay consistent in memory.

---

## 4. Running Behind a Reverse Proxy (HTTPS)

When exposing CertAutomator via Nginx Proxy Manager, Traefik, Caddy, or Cloudflare Tunnel over HTTPS:

- Set `USE_HTTPS=true` so Flask marks session cookies as `Secure`.
- Proxy Web/API traffic directly to `http://<container-host>:5050`.
- Remember: **Aruba ClearPass** requires direct HTTP reachability to `/api/download/<token>/clearpass.pfx` on port `5050` (configured via `callback_host`), so keep LAN access open if using ClearPass.

---

## 5. Health Check & Verification

- Endpoint: `GET /api/health` (unauthenticated, returns `{"status": "healthy"}`).
- Verify container startup logs show resolved paths and scheduler activation:
  ```text
  --- PATH CONFIGURATION ---
  CERT_DIR:   /certs
  BACKUP_DIR: /backup
  LOG_FILE:   /app/logs/cert_automate.log
  CONFIG:     /app/config.yaml
  --------------------------
  Scheduler: Background watchdog thread started. Waiting for vault unlock...
  ```

---

## 6. Local Development

Clone the repository and launch the dev server:

```bash
git clone https://github.com/lokesh-sg/cert-automator.git
cd cert-automator
./run_dev.sh
```

Build a production bundle and multi-arch image locally:

```bash
python3 build_scripts/build.py
docker buildx build --builder cert-builder \
  --platform linux/amd64,linux/arm64 \
  -t lokeshsg/cert-automator:v1.2.2 \
  -t lokeshsg/cert-automator:latest \
  -f dev/Dockerfile dev/ --push
```

---

## 7. CLI Batch Mode (`dev/app/main.py`)

In addition to the web server, CertAutomator includes a headless batch runner for pushing a single certificate pair to all enabled services in a YAML config:

```bash
python3 -m app.main --config /path/to/config.yaml --cert-dir /path/to/certs
```

| Argument | Default | Description |
| :--- | :--- | :--- |
| `--config` | `config.yaml` | Path to `config.yaml` |
| `--cert-dir` | `../input_certificates` | Directory containing `fullchain.pem` and `privkey.pem` |

> [!WARNING]
> **CLI Batch Mode Scope:**
> - Supports: `proxmox`, `truenas`, `opnsense`, `syncthing`, `wazuh`, `heimdall`, `clearpass`, `aruba_mm`, `aruba_md`, `aruba_cx`, and `aruba_aoss`.
> - Does **not** currently register `portainer`, `linux`, `webhook`, or `omv` — use the Web UI / API / scheduler for those handlers or custom service-type aliases.
> - Reads plain `privkey.pem` directly; if your vault uses encrypted `privkey.enc` packs, run renewals via the Web UI or REST API.
