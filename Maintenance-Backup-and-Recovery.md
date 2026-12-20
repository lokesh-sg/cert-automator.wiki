# Maintenance, Backup & Recovery

Operational guide covering Docker upgrades, persistent data layout, rolling backups, zero-data-loss password recovery, recovery key rotation, factory resets, and host migrations.

---

## 1. Persistent Data Structure

| Component | Default Docker Path | Host Ownership | Permissions | Purpose |
| :--- | :--- | :---: | :---: | :--- |
| **Authentication** | `/app/auth.json` | `1000:1000` | `0600` | Username, `password_envelope`, and `recovery_envelope` |
| **Vault Config** | `/app/config.yaml` | `1000:1000` | `0600` | Fernet AES-256 encrypted services, sources, and aliases |
| **Certificates** | `/certs/` | `1000:1000` | dir | `fullchain.pem` and encrypted `privkey.enc` packs |
| **Backups** | `/backup/` | `1000:1000` | `0600` files | Last **20** rolling `config.YYYYMMDD-HHMMSS.yaml.bak` backups |
| **Logs** | `/app/logs/cert_automate.log` | `1000:1000` | file | Rotating log (10 MB max, 5 backups) |

---

## 2. Automatic Rolling Backups

Every time CertAutomator saves `config.yaml` while unlocked:

1. Copies the previous `config.yaml` to `<BACKUP_DIR>/config.YYYYMMDD-HHMMSS.yaml.bak`.
2. Restricts the backup file permissions to **`0600`**.
3. Prunes older backups automatically, keeping the **last 20** timestamped copies.

> [!TIP]
> Periodically back up `auth.json`, `config.yaml`, and `certs/` to off-host encrypted storage, and keep your **32-character Emergency Recovery Key** in a password manager (e.g., Bitwarden, 1Password).

---

## 3. Recovery Scenarios

### Scenario 1: Forgot Master Password (Zero Data Loss)
1. Open `http://<server>:5050/login`.
2. Click **Recover Password With Key**.
3. Paste your **32-character Emergency Recovery Key** and enter a **new Master Password** (min 8 chars).
4. Submit — CertAutomator unwraps `MVK` from `recovery_envelope`, re-wraps `password_envelope`, and unlocks the vault. **Zero configurations or SSL keys are lost.**

### Scenario 2: Regenerate a Compromised Emergency Recovery Key
1. Open **Settings** in the dashboard (requires authenticated session).
2. Enter your current Master Password and click **Regenerate Recovery Key** (`POST /api/recovery-key`).
3. Copy and store the new 32-character key immediately — the previous key is invalidated on save.

### Scenario 3: Automatic Legacy Vault Upgrade
If upgrading from an older single-password vault:
1. Log in normally on `/login` with your existing password.
2. CertAutomator generates a 256-bit `MVK` and 32-char Emergency Recovery Key, re-encrypts `config.yaml` and all `privkey.enc` packs to `MVK`, and displays the recovery key **once** in the dashboard UI (never logged).

### Scenario 4: Restore `config.yaml` from a Rolling Backup
```bash
docker compose down
ls -lh backup/
cp backup/config.YYYYMMDD-HHMMSS.yaml.bak config.yaml
chown 1000:1000 config.yaml && chmod 600 config.yaml
docker compose up -d
```

### Scenario 5: Factory Reset (`POST /api/reset`)
If you intentionally want to re-initialize the instance:
- Requires `confirm_reset: true` plus either your **Master Password** or **Emergency Recovery Key** (rate-limited).
- Before deleting active files, CertAutomator automatically preserves backups as:
  - `config.yaml.reset_backup_<YYYYMMDD_HHMMSS>`
  - `auth.json.reset_backup_<YYYYMMDD_HHMMSS>`
- Clears your session and redirects to `/setup`.

### Scenario 6: Migrate to a New Host (or Dev → Prod)
1. Stop the source container (`docker compose down`).
2. Copy `auth.json`, `config.yaml`, and `certs/` to the new host.
3. Restore permissions:
   ```bash
   chown -R 1000:1000 config.yaml auth.json certs backup logs
   chmod 600 config.yaml auth.json
   ```
4. Start the container (`docker compose up -d`).

> [!WARNING]
> If **both** the Master Password **and** the Emergency Recovery Key are lost, encrypted vault data (`config.yaml` and `privkey.enc`) cannot be decrypted without an unencrypted backup.

---

## 4. Updating CertAutomator (Docker)

```bash
docker compose down
docker compose pull
docker compose up -d
```

Or build from source:

```bash
docker compose up -d --build
```

---

## 5. Portable Deployment (Air-Gapped / Offline)

To export and transport an image bundle to another server:

```bash
# On source machine
./build_scripts/package_for_sharing.sh

# On target machine
docker load < cert-automator-v1.tar
docker compose up -d
```

---

## 6. Log Maintenance

- Stream live logs: `docker compose logs -f`
- Truncate in place without restarting:
  ```bash
  truncate -s 0 ./logs/cert_automate.log
  ```
- Logs automatically rotate at **10 MB** with up to **5 rotated archives**.
