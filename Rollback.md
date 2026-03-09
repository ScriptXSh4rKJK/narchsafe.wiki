# Rollback

## Automatic rollback

With `auto_rollback = yes` (default), narchsafe rolls back automatically when:

| Trigger | Condition |
|---------|-----------|
| pacman failure | `pacman -Syu` exits non-zero |
| Critical state | `systemctl is-system-running` returns `maintenance`, `stopping`, etc. |
| Broken kernel | Kernel package updated but vmlinuz mtime older than `kernel_fresh_secs` |
```
  Triggering auto-rollback: kernel install check failed
  [Rollback 1/4] Restoring /boot...
  [Rollback 2/4] Loading pre-update package list...
  [Rollback 3/4] Reading current package state...
  [Rollback 4/4] Applying package rollback...
    downgrade: linux          6.12.2.arch1-1 -> 6.12.1.arch1-1
    downgrade: linux-headers  6.12.2.arch1-1 -> 6.12.1.arch1-1
  System rolled back to pre-update state.
```

Exit code: **7** (update failed, rollback succeeded).

---

## Manual rollback - from a working shell
```bash
sudo narch-rollback --last
sudo narchsafe rollback /var/lib/narchsafe/backups/2025-03-08_14-22-07
```

---

## Manual rollback - from a live USB

### Step 1 - Boot Arch Linux live USB

### Step 2 - Mount your system
```bash
lsblk
mount /dev/sdXY /mnt
mount /dev/sdXZ /mnt/boot        # if /boot is separate
mount /dev/sdXEFI /mnt/boot/efi  # if using EFI
```

### Step 3 - Restore /boot
```bash
# If boot_compress = yes:
tar -xpzf /mnt/var/lib/narchsafe/backups/DATE/boot_backup.tar.gz -C /mnt

# If boot_compress = no:
cp -a /mnt/var/lib/narchsafe/backups/DATE/boot/. /mnt/boot/
```

### Step 4 - chroot and run rollback
```bash
arch-chroot /mnt
narch-rollback --last
```

### Step 5 - Reboot
```bash
exit
umount -R /mnt
reboot
```

---

## Restoring /etc manually
```bash
# Full restore
tar -xpzf /var/lib/narchsafe/backups/DATE/etc_backup.tar.gz -C /

# Single file
tar -xpzf /var/lib/narchsafe/backups/DATE/etc_backup.tar.gz -C / etc/fstab

# List archive contents
tar -tzf /var/lib/narchsafe/backups/DATE/etc_backup.tar.gz | grep filename
```

---

## Restoring the pacman database
```bash
cp -a /var/lib/narchsafe/backups/DATE/pacman_local_db/. /var/lib/pacman/local/
```

---

## Comparing versions before and after
```bash
diff \
  /var/lib/narchsafe/backups/DATE/versions_before.txt \
  /var/lib/narchsafe/backups/DATE/versions_after.txt
```

---

## If a package is missing from cache
```bash
grep "^linux " /var/lib/narchsafe/backups/DATE/versions_before.txt
sudo pacman -U "https://archive.archlinux.org/packages/l/linux/linux-6.12.1.arch1-1-x86_64.pkg.tar.zst"
```

---

## The recovery.txt file

Every backup contains `recovery.txt` with exact commands for that specific backup.
```bash
cat /var/lib/narchsafe/backups/DATE/recovery.txt
```

---

## If rollback fails

1. Read `recovery.txt` in the backup directory
2. Check `rollback.log` for what failed
3. Download missing packages from https://archive.archlinux.org/packages/
4. Use the Btrfs/ZFS snapshot as last resort - see [[Snapshots]]
