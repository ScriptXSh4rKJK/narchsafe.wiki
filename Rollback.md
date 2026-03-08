# Rollback

## Automatic rollback

With `auto_rollback = yes` (default), narchsafe rolls back automatically when:

- `pacman -Syu` exits with a non-zero code
- `systemctl is-system-running` reports a critical state after the update
- The kernel was updated but `vmlinuz` was not refreshed (broken install)

Terminal output looks like this:
```
  Triggering auto-rollback: kernel install check failed
  [Rollback 1/4] Restoring /boot...
  [Rollback 2/4] Loading pre-update package list...
  [Rollback 3/4] Reading current package state...
  [Rollback 4/4] Applying package rollback...
    downgrade: linux                        6.12.2.arch1-1 -> 6.12.1.arch1-1
    downgrade: linux-headers                6.12.2.arch1-1 -> 6.12.1.arch1-1

  System rolled back to pre-update state.
```

---

## Manual rollback — from a working shell
```bash
# Roll back to the latest backup
sudo narch-rollback --last

# Roll back from a specific backup
sudo narchsafe rollback /var/lib/narchsafe/backups/2025-03-08_14-22-07
```

---

## Manual rollback — from a live USB

If the system won't boot, every backup directory contains `recovery.txt` with
full step-by-step instructions. It covers:

- Restoring `/boot` (both tar.gz and directory formats)
- Restoring `/etc`
- Restoring the pacman database
- Manual `pacman -U` downgrade from cache
- Btrfs and ZFS snapshot rollback

### Quick steps from a live USB
```bash
# 1. Mount the system
mount /dev/sdXY /mnt
mount /dev/sdXZ /mnt/boot   # only if /boot is a separate partition

# 2. Restore /boot (if boot_compress = yes was used)
tar -xpzf /mnt/var/lib/narchsafe/backups/DATE/boot_backup.tar.gz -C /mnt

# 3. chroot and run auto-rollback
arch-chroot /mnt
narch-rollback --last
```

---

## If a package is missing from cache

If the old version of a package isn't in `/var/cache/pacman/pkg`, narchsafe skips it and warns you:
```
  skip (not in cache): somepackage 1.2.3-1
  Warning: 2 package(s) were not in cache.
```

Download the package manually from the Arch archive:
```bash
# Find the package at https://archive.archlinux.org/packages/
sudo pacman -U https://archive.archlinux.org/packages/s/somepackage/somepackage-1.2.3-1-x86_64.pkg.tar.zst
```
