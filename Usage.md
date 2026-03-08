# Usage

## Commands
```bash
# Update the system with backup and auto-rollback
sudo narchsafe

# Simulate everything without making any changes (no root needed)
narchsafe --dry-run

# Print the active configuration and exit
narchsafe --show-config

# Update without auto-rollback
sudo narchsafe --no-rollback

# Update without creating a Btrfs/ZFS snapshot
sudo narchsafe --no-snapshot

# Use a custom config file
sudo narchsafe --config /path/to/my.conf
```

## Rollback commands
```bash
# Roll back to the latest backup
sudo narch-rollback --last

# Same thing
sudo narchsafe rollback --last

# Roll back from a specific backup directory
sudo narchsafe rollback /var/lib/narchsafe/backups/2025-03-08_14-22-07
```

## Automatic updates with systemd

Create two files:

**`/etc/systemd/system/narchsafe.service`**
```ini
[Unit]
Description=narchsafe — safe Arch system update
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
```

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Generic error |
| 2 | Not root |
| 3 | Lock error |
| 4 | Backup error |
| 5 | Update failed (rollback disabled or also failed) |
| 6 | Cancelled by signal |
| 7 | Update failed but rollback succeeded |
