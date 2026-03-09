# Snapshots

narchsafe creates a read-only filesystem snapshot **before** the update starts.
Automatic when `snapshot = yes` (default) and root is Btrfs or ZFS.
Silently skipped on all other filesystems.

---

## Btrfs

### Requirements
```bash
sudo pacman -S btrfs-progs
```

Root (`/`) must be on a Btrfs subvolume (standard Arch layout uses `@`).

### What narchsafe creates
```bash
btrfs subvolume snapshot -r / /@narchsafe-2025-03-08_14-22-07
```

### Roll back via Btrfs snapshot (live USB)
```bash
mount -o subvolid=5 /dev/sdXY /mnt
mv /mnt/@ /mnt/@broken
btrfs subvolume snapshot /mnt/@narchsafe-2025-03-08_14-22-07 /mnt/@
umount /mnt && reboot
```

### List narchsafe snapshots
```bash
btrfs subvolume list / | grep narchsafe
```

### Delete old snapshots
```bash
sudo btrfs subvolume delete /@narchsafe-2025-01-01_10-00-00
```

---

## ZFS

### Requirements

Install `zfs-utils` from the `archzfs` repository or AUR.

### What narchsafe creates
```bash
zfs snapshot poolname/ROOT/arch@narchsafe-2025-03-08_14-22-07
```

### Roll back via ZFS snapshot
```bash
sudo zfs rollback -r poolname/ROOT/arch@narchsafe-2025-03-08_14-22-07
reboot
```

### List narchsafe snapshots
```bash
zfs list -t snapshot | grep narchsafe
```

### Delete old snapshots
```bash
sudo zfs destroy poolname/ROOT/arch@narchsafe-2025-01-01_10-00-00
```

---

## Disabling snapshots
```bash
snapshot = no           # permanently in config
sudo narchsafe --no-snapshot   # for one run only
```
