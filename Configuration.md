# Configuration

The config file lives at `/etc/narchsafe.conf`.
All keys are optional — missing keys fall back to their defaults.

## Options

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `backup_base` | path | `/var/lib/narchsafe/backups` | Directory where backups are stored |
| `pacman_cache` | path | `/var/cache/pacman/pkg` | Pacman package cache (needed for rollback) |
| `log_file` | path | `/var/log/narchsafe.log` | Log file path |
| `keep_count` | int | `5` | Number of backups to keep (older ones are pruned) |
| `boot_compress` | bool | `no` | `yes` = archive `/boot` as tar.gz, `no` = `cp -a` |
| `min_free_mb` | int | `512` | Minimum free disk space in MB before aborting |
| `auto_rollback` | bool | `yes` | Automatically roll back if update or post-update checks fail |
| `snapshot` | bool | `yes` | Create a Btrfs/ZFS snapshot before updating |
| `notify_libnotify` | bool | `no` | Desktop notifications via `notify-send` |
| `notify_telegram` | bool | `no` | Telegram bot notifications |

Valid boolean values: `yes`/`no`, `true`/`false`, `on`/`off`, `1`/`0`.

---

## Telegram notifications

### 1. Create a bot

Open [@BotFather](https://t.me/BotFather) in Telegram and run:
```
/newbot
```

Save the token it gives you — it looks like `123456789:AAxxxxxxxxxxxxxxxx`.

### 2. Get your chat_id

Send any message to your new bot, then open this URL in a browser:
```
https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
```

Find `"chat":{"id":XXXXXXXX}` in the response — that number is your `chat_id`.

### 3. Add to config
```ini
notify_telegram   = yes
telegram_token    = 123456789:AAxxxxxxxxxxxxxxxx
telegram_chat_id  = 123456789
```

---

## Example config
```ini
backup_base       = /var/lib/narchsafe/backups
keep_count        = 5
boot_compress     = no
auto_rollback     = yes
snapshot          = yes

notify_telegram   = yes
telegram_token    = 123456789:AAxxxxxxxxxxxxxxxx
telegram_chat_id  = 123456789
```
