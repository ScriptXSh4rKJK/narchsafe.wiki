# Troubleshooting

## Stale pacman lock
```
ERROR: Stale pacman lock detected: /var/lib/pacman/db.lck
```
```bash
ps aux | grep pacman
sudo rm /var/lib/pacman/db.lck
```

---

## Another instance is already running
```
ERROR: Another instance is already running (PID 12345)
```
```bash
ps aux | grep narchsafe
sudo rm /run/narchsafe.lock   # only if the process is gone
```

---

## Not enough disk space
```
ERROR: Insufficient disk space: 312.4 MB available, 512.0 MB required
```
```ini
min_free_mb = 256
```
```bash
ls -lt /var/lib/narchsafe/backups/
sudo rm -rf /var/lib/narchsafe/backups/2025-01-15_10-00-00
```

Or point backups to a bigger disk:
```ini
backup_base = /mnt/external/narchsafe-backups
```

---

## pacman fails with keyring errors
```bash
sudo pacman -Sy archlinux-keyring
sudo pacman-key --populate archlinux
sudo narchsafe
```

---

## Rollback says no backup found
```bash
# Check which backups are complete
for d in /var/lib/narchsafe/backups/*/; do
  [ -f "$d/.complete" ] && echo "OK  $d" || echo "BAD $d"
done

# Check the configured path
narchsafe --show-config | grep backup_base
```

---

## Packages missing from cache during rollback
```bash
# Download from Arch Linux Archive
sudo pacman -U "https://archive.archlinux.org/packages/l/linux/linux-6.12.1.arch1-1-x86_64.pkg.tar.zst"

# Prevention: keep more versions in cache
sudo paccache -rk3
```

---

## Telegram notifications not working
```bash
which curl
sudo curl -s https://api.telegram.org

TOKEN="123456789:AAxxxxxxxxxxxxxxxx"
CHAT="123456789"
curl -s "https://api.telegram.org/bot${TOKEN}/sendMessage" \
  --data-urlencode "chat_id=${CHAT}" \
  --data-urlencode "text=test from narchsafe"
```

Also: send `/start` to your bot in Telegram first.

---

## Desktop notifications not appearing
```bash
sudo pacman -S libnotify
```

If installed but not working: you are outside a desktop session. Use Telegram.

---

## Kernel check triggers unexpected rollback
```ini
kernel_fresh_secs = 600
```
```bash
journalctl -b | grep -i "mkinitcpio\|vmlinuz\|kernel"
```

---

## System degraded after update
```bash
systemctl --failed
journalctl -u failed-unit-name -n 100
sudo systemctl restart failed-unit-name
```

Note: `degraded` is a warning and does not trigger rollback. Only `critical`/`maintenance` states do.

---

## Where to find logs
```bash
tail -f /var/log/narchsafe.log
journalctl -t narchsafe -n 50
journalctl -u narchsafe.service -n 50
cat /var/lib/narchsafe/backups/DATE/update.log
cat /var/lib/narchsafe/backups/DATE/rollback.log
```
