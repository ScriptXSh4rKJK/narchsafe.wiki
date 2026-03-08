# Troubleshooting

## Stale pacman lock
```
ERROR: Stale pacman lock detected: /var/lib/pacman/db.lck
```

A previous pacman session ended abnormally. Make sure pacman is not running, then:
```bash
sudo rm /var/lib/pacman/db.lck
```

---

## Not enough disk space
```
ERROR: Insufficient disk space: 312.4 MB available, 512.0 MB required
```

Either free up space or lower the threshold in the config:
```ini
min_free_mb = 256
```

You can also clean up old backups manually:
```bash
ls /var/lib/narchsafe/backups/
sudo rm -rf /var/lib/narchsafe/backups/2025-01-15_10-00-00
```

---

## Telegram notifications not working

Check in order:

1. Token and `chat_id` are correct in `/etc/narchsafe.conf`
2. `curl` is installed: `which curl`
3. Root has internet access: `sudo curl https://api.telegram.org`
4. Test manually:
```bash
curl -s "https://api.telegram.org/bot<TOKEN>/sendMessage" \
  --data-urlencode "chat_id=<CHAT_ID>" \
  --data-urlencode "text=test"
```

---

## Rollback says no backup found
```
ERROR: No complete backups found in /var/lib/narchsafe/backups
```

Possible causes:
- The backup didn't finish — the `.complete` sentinel file is missing inside the backup directory
- Wrong backup directory — check with: `narchsafe --show-config`

---

## System still won't boot after rollback

Use a live USB and open `recovery.txt` from inside the backup directory — it has a full manual recovery guide for your specific situation (Btrfs, ZFS, or plain partition).

See also: [[Rollback#manual-rollback--from-a-live-usb]]

---

## Degraded systemctl status warning
```
  System is degraded — some units have failed.
  Run 'systemctl --failed' for details.
```

This is a **warning**, not a critical failure — the update still completes. To inspect which units failed:
```bash
systemctl --failed
journalctl -u unit-name -n 50
```
