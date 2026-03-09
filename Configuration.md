# Configuration

Config file: `/etc/narchsafe.conf`
All keys are optional — missing keys use compiled-in defaults.
```bash
sudo nano /etc/narchsafe.conf
sudo narchsafe --config /other.conf   # alternate file for one run
narchsafe --show-config               # print active config
```

---

## Backup

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `backup_base` | path | `/var/lib/narchsafe/backups` | Root directory for all backups. Created automatically. |
| `keep_count` | int >= 1 | `5` | How many backups to keep. Older ones pruned after a successful update. |
| `min_free_mb` | int | `512` | Minimum free disk space in MB. Update aborts if not met. |
| `boot_compress` | bool | `no` | `no` = `cp -a` (faster). `yes` = `tar.gz` (smaller). |

## Pacman / Update

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `pacman_cache` | path | `/var/cache/pacman/pkg` | Used during rollback to find old package files. |
| `auto_rollback` | bool | `yes` | Roll back automatically if update or checks fail. |

## Snapshots

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `snapshot` | bool | `yes` | Create a read-only FS snapshot before updating. Skipped silently on non-Btrfs/ZFS. |

## Post-update checks

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `kernel_fresh_secs` | int | `300` | Max age (seconds) of `/boot/vmlinuz-linux` after a kernel update. Increase on slow machines. |

## Logging and locking

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `log_file` | path | `/var/log/narchsafe.log` | Created automatically, mode 0600. |
| `lock_file` | path | `/run/narchsafe.lock` | Prevents parallel runs. Lives on tmpfs. |

## Notifications - Desktop

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `notify_libnotify` | bool | `no` | Desktop popups via `notify-send`. Requires `libnotify` and a running desktop session. |

## Notifications - Telegram

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `notify_telegram` | bool | `no` | Send updates to a Telegram bot. |
| `telegram_token` | string | (empty) | Bot token from @BotFather. |
| `telegram_chat_id` | string | (empty) | Your personal or group chat ID. |
| `telegram_api_url` | URL | `https://api.telegram.org` | Override for proxies or self-hosted instances. |

---

## Boolean values

`yes`/`no`, `true`/`false`, `on`/`off`, `1`/`0` — case-insensitive.

Inline comments supported:
```ini
keep_count = 3   # only keep 3 backups
boot_compress = yes ; compress /boot
```

---

## Full example config
```ini
# Backup
backup_base    = /var/lib/narchsafe/backups
keep_count     = 5
min_free_mb    = 512
boot_compress  = no

# Update
auto_rollback  = yes

# Snapshot
snapshot       = yes

# Post-update checks
kernel_fresh_secs = 300

# Telegram
notify_telegram  = yes
telegram_token   = 123456789:AAxxxxxxxxxxxxxxxx
telegram_chat_id = 123456789
```

See [[Notifications]] for step-by-step Telegram setup.
