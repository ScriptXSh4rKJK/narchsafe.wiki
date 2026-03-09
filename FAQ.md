# FAQ

## Does narchsafe replace pacman?

No. It wraps `pacman -Syu` and adds backup and rollback. You can still use pacman directly for individual packages.

---

## Can I use it with yay / paru / AUR helpers?

Not directly — narchsafe only runs `pacman -Syu`. Run your AUR helper separately. The backup still protects `/boot`, `/etc`, and the package database.

---

## Does it back up my home directory?

No. It backs up `/boot`, `/etc`, the pacman database, and package version lists.
For home backups use `restic`, `borgbackup`, or `rsync`.

---

## How much disk space do backups use?

| Component | Approximate size |
|-----------|-----------------|
| `/boot` copy | 100-500 MB |
| `/etc` archive | 5-30 MB |
| Pacman DB | 10-50 MB |
| Package lists | < 1 MB |

With `keep_count = 5` and 200 MB `/boot`: roughly **1-2 GB** total.
With `boot_compress = yes`: `/boot` is typically 2-5x smaller.
```bash
du -sh /var/lib/narchsafe/backups/
du -sh /var/lib/narchsafe/backups/*/
```

---

## Is it safe to run unattended?

Yes. With `auto_rollback = yes` and Telegram notifications you can schedule it
via systemd timer and be notified without being at the machine.
See [[Usage#automatic-updates-with-systemd-recommended]].

---

## What happens if I interrupt with Ctrl-C?

- **Before the update:** partial backup is cleaned up automatically
- **During the update:** pacman may be inconsistent. Run `sudo pacman -Syu` to finish, or `sudo narch-rollback --last` to roll back. Exit code: `6`.

---

## Does it work with encrypted disks (LUKS)?

Yes. The filesystem is already mounted when narchsafe runs. The `/proc/mounts` parser handles long LVM-on-LUKS device paths correctly.

---

## Does it support partial upgrades?

No. narchsafe always runs `pacman -Syu`. Partial upgrades are unsupported on Arch Linux.

---

## Can I roll back more than once?

Yes. Each backup is independent:
```bash
sudo narchsafe rollback /var/lib/narchsafe/backups/2025-02-01_10-00-00
```

---

## Will rollback rebuild initramfs?

narchsafe uses `pacman -U` which triggers pacman hooks including `mkinitcpio`.
If hooks succeed, initramfs is rebuilt automatically. If not:
```bash
sudo mkinitcpio -P
```

---

## Does rollback affect my home directory?

No. Only `/boot` and packages are touched.

---

## Can I have different configs for manual and scheduled runs?
```bash
sudo narchsafe --config /etc/narchsafe-manual.conf
```

---

## Btrfs is my root but no snapshots are created
```bash
pacman -Q btrfs-progs
ls -la /usr/bin/btrfs
narchsafe --show-config | grep snapshot
```

narchsafe warns and continues without the snapshot if btrfs is not found.

---

## How do I keep the pacman cache from growing too large?
```bash
sudo paccache -rk3    # keep 3 versions per package
du -sh /var/cache/pacman/pkg/
```
