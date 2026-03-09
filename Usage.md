# Usage

## Normal update
```bash
sudo narchsafe
```

---

## All flags

| Flag | Description |
|------|-------------|
| (no flags) | Full update with backup and auto-rollback |
| `--dry-run` | Simulate everything. No changes, no root needed. |
| `--show-config` | Print active configuration and exit. |
| `--no-rollback` | Disable automatic rollback for this run. |
| `--no-snapshot` | Skip Btrfs/ZFS snapshot for this run. |
| `--config FILE` | Use a custom config file. |
| `-v`, `--version` | Print version and exit. |
| `-h`, `--help` | Show help and exit. |
```bash
narchsafe --dry-run
sudo narchsafe --no-snapshot
sudo narchsafe --no-rollback
narchsafe --dry-run --config ~/test.conf
narchsafe --show-config
```

---

## Rollback commands
```bash
sudo narch-rollback --last
sudo narchsafe rollback --last
sudo narchsafe rollback /var/lib/narchsafe/backups/2025-03-08_14-22-07

# List available backups
ls -lt /var/lib/narchsafe/backups/

# Check which are complete
for d in /var/lib/narchsafe/backups/*/; do
  [ -f "$d/.complete" ] && echo "OK  $d" || echo "BAD $d"
done
```

---

## narch-rollback

`narch-rollback` is a symlink to `narchsafe`. When called by that name it enters rollback mode directly:
```bash
sudo narch-rollback --last
sudo narch-rollback /var/lib/narchsafe/backups/2025-03-08_14-22-07
```

---

## Automatic updates with systemd (recommended)

**`/etc/systemd/system/narchsafe.service`**
```ini
[Unit]
Description=narchsafe - safe Arch system update
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/narchsafe
```

**`/etc/systemd/system/narchsafe.timer`**
```ini
[Unit]
Description=Run narchsafe weekly

[Timer]
OnCalendar=weekly
Persistent=true
RandomizedDelaySec=1h

[Install]
WantedBy=timers.target
```
```bash
sudo systemctl enable --now narchsafe.timer
systemctl status narchsafe.timer           # next run time
sudo systemctl start narchsafe.service     # run immediately
journalctl -u narchsafe.service -n 50      # view logs
```

---

## Automatic updates with cron
```bash
0 3 * * 0  root  /usr/local/bin/narchsafe >> /var/log/narchsafe-cron.log 2>&1
```

> `notify_libnotify` does not work from cron (no D-Bus session). Use Telegram instead.

---

## Exit codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | Generic error |
| `2` | Not root (and not dry-run) |
| `3` | Lock error - another instance is running |
| `4` | Backup error |
| `5` | Update failed, rollback disabled or also failed |
| `6` | Interrupted by signal (Ctrl-C, SIGTERM, SIGHUP) |
| `7` | Update failed but rollback succeeded |
