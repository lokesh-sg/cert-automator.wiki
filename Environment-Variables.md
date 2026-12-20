# Environment Variables

Complete reference for every environment variable read by CertAutomator (`dev/app/server.py`), including default behavior, security impact, and smart mount-point resolution.

---

## Quick Reference Table

| Variable | Default / Unset Behavior | Required? | Category | Description |
| :--- | :--- | :--- | :--- | :--- |
| `FLASK_SECRET` | Random ephemeral `secrets.token_hex(32)` *(refuses start if `NODE_ENV=production`)* | **Yes** (Prod) | Security | Signs Flask session cookies and CSRF tokens. |
| `NODE_ENV` | `None` | Optional | Runtime | Set to `production` to fail-fast if `FLASK_SECRET` is missing. |
| `USE_HTTPS` | `'false'` | Optional | Security | Set to `'true'` to add the `Secure` flag to session cookies. |
| `MASTER_PASSWORD` | `None` | Optional | Vault | Unattended vault auto-unlock using the password envelope. |
| `RECOVERY_KEY` | `None` | Optional | Vault | Unattended vault auto-unlock using the 32-char recovery envelope. |
| `CONFIG_PATH` | `config.yaml` (resolved via `os.path.abspath`) | Optional | Storage | Path to the encrypted service & source configuration file. |
| `AUTH_PATH` | `auth.json` (resolved via `os.path.abspath`) | Optional | Storage | Path to the auth database containing Dual-Envelope metadata. |
| `CERT_DIR` | `/certs` if writable, else `./certs` | Optional | Storage | Root directory containing certificate packs and `privkey.enc`. |
| `BACKUP_DIR` | `/backup` if writable, else `./backups` | Optional | Storage | Directory for rolling timestamped `config.yaml` backups (last 20). |
| `LOG_FILE` | `<LOG_DIR>/cert_automate.log` | Optional | Logging | Explicit path for the rotating application log file. |
| `LOG_DIR` | `logs` (resolved via `os.path.abspath`) | Optional | Logging | Directory where `cert_automate.log` is created if `LOG_FILE` is unset. |
| `TZ` | Container default (`UTC`) | Optional | System | Olson timezone controlling the **12:30 AM** nightly check schedule. |

---

## Detailed Specifications

### 1. Security & Web Session

#### `FLASK_SECRET`
- **Type:** High-entropy string (e.g., `openssl rand -hex 32`).
- **Behavior in `v1.2.2+`:**
  - When set: used directly as `app.secret_key` for persistent sessions across container restarts.
  - When **unset** (and `NODE_ENV != 'production'`): CertAutomator generates a **cryptographically random ephemeral secret** (`secrets.token_hex(32)`) on startup and logs a warning. Existing browser sessions invalidate on restart, but no hardcoded fallback secret is ever used.
  - When **unset** with `NODE_ENV=production`: startup raises a `RuntimeError` and refuses to boot.

> [!NOTE]
> Earlier versions used a static development fallback string. As of **`v1.2.2 (Build 20261220.02)`**, the static fallback has been removed completely.

#### `NODE_ENV`
- Set to `production` to enforce mandatory `FLASK_SECRET` configuration at startup.

#### `USE_HTTPS`
- Boolean string (`true` / `false`, case-insensitive).
- When `true`, enables `SESSION_COOKIE_SECURE = True` so session cookies are only transmitted over HTTPS.
- Session lifetime is fixed at **2 hours** (`permanent_session_lifetime`), with `HttpOnly=True` and `SameSite='Lax'` always enforced.

---

### 2. Vault Auto-Unlock (Unattended Reboots)

CertAutomator starts with its vault **locked in memory**. Without an auto-unlock variable, the background watchdog thread sleeps until an admin logs in through the Web UI.

To keep scheduled ACME/NPM pulls and renewals running immediately after container or host reboots, set **one** of:

#### `RECOVERY_KEY` *(Preferred)*
- Unwraps `recovery_envelope` in `auth.json` at startup using your 32-character Emergency Recovery Key.
- Avoids placing your personal Master Password in `.env` or Compose manifests.

#### `MASTER_PASSWORD`
- Unwraps `password_envelope` in `auth.json` at startup using your Master Password.

> [!IMPORTANT]
> **Web UI Login Is Always Required:** Even when `MASTER_PASSWORD` or `RECOVERY_KEY` unlocks the vault internally for the background scheduler, accessing the Web UI or REST API still requires full username + password authentication.

---

### 3. Storage Paths & Smart Fallback Resolution

For `CERT_DIR` and `BACKUP_DIR`, `resolve_path()` applies this priority order:

1. **Explicit environment variable** (`CERT_DIR` / `BACKUP_DIR`) if set.
2. **Standard Docker mount point** (`/certs`, `/backup`) if it exists, is a directory, **and is writable** by UID 1000.
3. **Local relative path** (`./certs`, `./backups`) resolved to an absolute path.

| Variable | Docker Compose Path | Local Dev Default | Notes |
| :--- | :--- | :--- | :--- |
| `CONFIG_PATH` | `/app/config.yaml` | `./config.yaml` | Saved with `0600` permissions |
| `AUTH_PATH` | `/app/auth.json` | `./auth.json` | Saved with `0600` permissions |
| `CERT_DIR` | `/certs` | `./certs` | Stores default pack at root + named packs in subdirs |
| `BACKUP_DIR` | `/backup` | `./backups` | Singular `/backup` matches Compose mount; keeps last 20 copies |

---

### 4. Logging & Timezone

#### `LOG_FILE` & `LOG_DIR`
- If `LOG_FILE` is set, logs rotate at that exact file path.
- Otherwise, CertAutomator creates `<LOG_DIR>/cert_automate.log` (default `./logs/cert_automate.log`, or `/app/logs/cert_automate.log` in Docker).
- Rotation policy: **10 MB per file**, **5 backups** (`RotatingFileHandler`), mirrored to `stdout` for `docker logs`.

#### `TZ`
- Standard Olson timezone name (e.g., `America/Los_Angeles`, `America/New_York`, `Europe/London`, `Asia/Kolkata`).
- Determines the local wall-clock time when the nightly **12:30 AM** health check, source pull, and expiry check run.

---

## Production `docker-compose.yml` Example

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
      - NODE_ENV=production
      - FLASK_SECRET=a8f9c2d1e4b70635198246dfac7819324e908b1a7c5d3f2e1b4c6a8d0f2e4b6a
      - USE_HTTPS=true
      - TZ=America/Los_Angeles
      # Optional unattended unlock (choose one):
      # - RECOVERY_KEY=a1b2c3d4e5f60718293a4b5c6d7e8f90
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5050/api/health"]
      interval: 1m
      timeout: 10s
      retries: 3
    network_mode: bridge
```
