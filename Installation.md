# Installation

## Requirements

### Build dependencies

| Package | Notes |
|---------|-------|
| `gcc` >= 8  or  `clang` >= 7 | C11 compiler |
| `make` | GNU Make |

### Runtime dependencies

| Package | Required | Install |
|---------|----------|---------|
| `pacman` | Yes | Pre-installed on Arch |
| `tar` | Yes | Pre-installed |
| `systemd` | Yes | Pre-installed |
| `btrfs-progs` | Optional | `pacman -S btrfs-progs` |
| `zfs-utils` | Optional | AUR / archzfs repo |
| `libnotify` | Optional | `pacman -S libnotify` |
| `curl` | Optional | usually pre-installed |

---

## Installing from source
```bash
git clone https://github.com/ScriptXSh4rKJK/narchsafe.git
cd narchsafe
make
sudo make install
```

### What gets installed

| Path | Description |
|------|-------------|
| `/usr/local/bin/narchsafe` | Main binary |
| `/usr/local/bin/narch-rollback` | Symlink for rollback-only use |
| `/etc/narchsafe.conf` | Config file (only created if missing) |
| `/var/lib/narchsafe/backups/` | Backup directory, mode 0700 |

---

## Custom install prefix
```bash
sudo make install PREFIX=/usr
make install DESTDIR=/tmp/pkg PREFIX=/usr
```

---

## Verify the installation
```bash
narchsafe --version
narchsafe --show-config
narchsafe --dry-run
```

---

## Building with clang
```bash
make CC=clang
```

Both gcc and clang are tested in CI. Hardening flags used:
```
-fstack-protector-strong -fPIE -pie
-Wl,-z,relro,-z,now,-z,noexecstack
```

---

## Uninstall
```bash
sudo make uninstall
sudo rm -rf /var/lib/narchsafe /var/log/narchsafe.log /etc/narchsafe.conf
```
