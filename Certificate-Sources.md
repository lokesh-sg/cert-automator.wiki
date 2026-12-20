# Certificate Sources (ACME & NPM)

CertAutomator follows a **Source → Storage → Sink** pipeline. Instead of manually uploading certificates every 60–90 days, configure automated sources that fetch certificates, store them encrypted as `src-<id>` packs, deduplicate via SHA-256, and automatically push changes to every linked service.

---

## 1. Native ACME (`acme`)

Implemented in `dev/app/acme_source.py` and `dev/app/dns_providers.py`, the ACME source issues and renews certificates directly using **ACME v2** and the **DNS-01** challenge.

### Supported Providers
- **ACME CAs**:
  - `letsencrypt` — `https://acme-v02.api.letsencrypt.org/directory` *(default)*
  - `zerossl` — `https://acme.zerossl.com/v2/DV90` *(note: ZeroSSL accounts commonly require EAB credentials, which are not yet configurable in the UI)*
- **DNS-01 Providers**:
  - `cloudflare` — Cloudflare REST API v4 (`https://api.cloudflare.com/client/v4`)

### Prerequisites
- A domain managed on **Cloudflare**.
- A Cloudflare **API Token** with:
  - `Zone : DNS : Edit`
  - `Zone : Zone : Read`

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `id` | Yes | — | Unique identifier; creates pack `src-<id>` (if not already prefixed with `src-`) |
| `name` | Yes | — | Friendly display name |
| `type` | Yes | `acme` | Source handler type |
| `acme_provider` | No | `letsencrypt` | `letsencrypt` or `zerossl` |
| `domain` | Yes | — | Domain name for the CSR CN (e.g., `app.example.com` or `*.example.com`) |
| `email` | No | `admin@example.com` | Registration email for ACME account notifications |
| `dns_provider` | No | `cloudflare` | DNS-01 provider |
| `dns_token` | Yes | — | Cloudflare API token (encrypted at rest; masked as `"********"` in API responses) |

### Execution Flow
1. Generates a 2048-bit RSA account key and registers with the ACME v2 directory.
2. Generates a 2048-bit RSA certificate key and SHA-256 CSR for `domain`.
3. Requests a new order and locates the **DNS-01** challenge.
4. Resolves the Cloudflare Zone ID by walking parent domain labels and creates `_acme-challenge.<domain>` TXT (`TTL 120`, unproxied).
5. Waits **30 seconds** for DNS propagation.
6. Answers the challenge and calls `poll_and_finalize()` to download `fullchain_pem`.
7. **Always deletes created TXT records in a `finally` block**, even if verification fails or times out.
8. Saves the new chain and private key into `src-<id>` (with `privkey.enc` MVK encryption) if the SHA-256 hash differs from the existing pack.

> [!NOTE]
> The current ACME source generates a single-CN CSR matching the `domain` field. If you need multi-SAN certificates across unrelated domains, create one ACME source per domain or pull them from Nginx Proxy Manager.

---

## 2. Nginx Proxy Manager (`npm`)

Implemented in `dev/app/npm_source.py`, the NPM source connects to your Nginx Proxy Manager host over **SSH** and pulls renewed certificates directly from `/etc/letsencrypt/live/npm-*/`.

> [!IMPORTANT]
> **Code-Verified Behavior:** CertAutomator does **not** require a local SQLite database path. It connects via SSH, optionally uses `docker exec` (with `sudo docker exec` fallback), and inspects live certificate SANs using `openssl x509`.

### Prerequisites
- SSH access to the host running Nginx Proxy Manager (user with Docker access or `sudo` privileges).
- `openssl` available inside the NPM container (included in official NPM images) or on the host OS.

### Configuration Fields

| Field | Required | Default | Description |
| :--- | :---: | :--- | :--- |
| `id` | Yes | — | Unique identifier; creates pack `src-<id>` |
| `name` | Yes | — | Friendly display name |
| `type` | Yes | `npm` | Source handler type |
| `host` | Yes | — | IP or hostname of the NPM server |
| `user` | Yes | — | SSH username |
| `password` | No | — | SSH password (also piped to `sudo -S` when elevated access is needed; masked in API) |
| `domain` | Yes | — | Domain to match in certificate `subjectAltName` (`[A-Za-z0-9*.-]+`) |
| `is_docker` | No | `false` | Set `true` if NPM runs inside a Docker container |
| `container_name` | No | `nginx-proxy-manager` | Docker container name when `is_docker` is `true` (`[A-Za-z0-9][A-Za-z0-9_.-]*`) |

### Execution Flow & Security Controls
1. Validates `domain` and `container_name` with strict allowlist regexes and quotes all remote arguments with `shlex.quote`.
2. Connects via `SSHHelper` and runs a discovery loop over `/etc/letsencrypt/live/npm-*/` (newest first):
   - Runs `openssl x509 -in "${d}fullchain.pem" -noout -ext subjectAltName | grep -Fq -- <domain>`.
   - If `is_docker` is `true`, tries `docker exec` first and silently falls back to `sudo docker exec`.
3. Validates the matched directory strictly matches `^/etc/letsencrypt/live/npm-[0-9]+/?$`.
4. Reads `fullchain.pem` and `privkey.pem`.
5. Returns the pair to `CertManager` for SHA-256 diffing against the local `src-<id>` pack.

---

## 3. Manual Certificate Upload

For internal CAs, commercial certificates, or custom scripts, you can upload PEM files directly through the Web UI:

- **Default Pack (`POST /api/upload`)**: Upload `cert`, `key`, and optional `chain` (or separate `inter` and `root` files).
- **Named Pack (`POST /api/certificates/upload`)**: Upload `cert_file`, `key_file`, and optional `inter_file` / `root_file` under any pack name (`[A-Za-z0-9_-]+`).

CertAutomator validates PEM syntax and verifies private key matching before encrypting `privkey.enc` at rest.

---

## 4. Linking Sources to Services & Auto-Sync

1. Once a source runs successfully, its pack appears as `src-<source-id>` in **Manage Packs** and service dropdowns.
2. Edit any service (or use **Manage Packs → Assign** for bulk assignment) and pick `src-<source-id>`.
3. Whenever a scheduled pull or manual **Pull Now** detects a **SHA-256 change** on `fullchain.pem`:
   - **Changed**: Saves the updated pack and **immediately renews every enabled service** referencing it.
   - **Unchanged**: Logs `"Skipping auto-sync downstream"` and avoids unnecessary service restarts.
