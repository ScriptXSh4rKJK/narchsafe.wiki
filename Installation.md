# Installation

## Build dependencies

| Package | Purpose |
|---------|---------|
| `gcc` or `clang` | C11 compiler |
| `make` | Build system |

## Install
```bash
git clone https://github.com/ScriptXSh4rKJK/narchsafe.git
cd narchsafe
make
sudo make install
```

This creates:

- `/usr/local/bin/narchsafe` — main binary
- `/usr/local/bin/narch-rollback` — symlink for rollback-only use
- `/etc/narchsafe.conf` — config file (only created if it doesn't exist yet)
- `/var/lib/narchsafe/backups/` — backup directory (mode `0700`)

## Optional runtime dependencies
```bash
sudo pacman -S btrfs-progs   # Btrfs snapshots
sudo pacman -S libnotify     # desktop notifications via notify-send
# curl is usually pre-installed — needed for Telegram notifications
```

## Uninstall
```bash
sudo make uninstall

# Also remove data and config:
sudo rm -rf /var/lib/narchsafe /var/log/narchsafe.log /etc/narchsafe.conf
```
