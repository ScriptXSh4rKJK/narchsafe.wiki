# Notifications

Two notification channels available: **Desktop** (notify-send) and **Telegram**.
Both are disabled by default.

---

## Events

| Event | When |
|-------|------|
| Backup created | Full backup completed |
| Update started | pacman -Syu is about to run |
| Update succeeded | All checks passed |
| Update failed | pacman failed or a check failed |
| Rollback succeeded | Rollback completed |
| Rollback failed | Rollback encountered errors |
| Dry-run completed | --dry-run simulation finished |

---

## Desktop notifications (notify-send)
```bash
sudo pacman -S libnotify
```
```ini
notify_libnotify = yes
```

Works only inside a running desktop session (GNOME, KDE, etc.).
Does **not** work from TTY, SSH, cron, or systemd service.
For headless use, Telegram is better.

---

## Telegram notifications

### Step 1 - Create a bot

1. Open Telegram, find **@BotFather**
2. Send `/newbot` and follow the prompts
3. Copy the token: `123456789:AAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

### Step 2 - Get your chat ID

Send any message to your bot, then open:
```
https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates
```

Find `"chat":{"id": 123456789}` — that is your chat ID.

For a **group**: add bot to group, send a message, open the same URL.
Group IDs start with `-100`.

### Step 3 - Add to config
```ini
notify_telegram   = yes
telegram_token    = 123456789:AAxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
telegram_chat_id  = 123456789
```

### Step 4 - Test
```bash
narchsafe --dry-run
```

### Using a proxy
```ini
telegram_api_url = https://your-proxy.example.com
```

### Security note

The token lives in `/etc/narchsafe.conf` (root-readable only).
It is never passed as a command-line argument and does not appear in `ps`.
```bash
sudo chmod 600 /etc/narchsafe.conf
```
