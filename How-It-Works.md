# How It Works

## Flow diagram
```mermaid
flowchart TD
    A([sudo narchsafe]) --> B[Check pacman lock]
    B --> C[Check for pending updates\npacman -Qu]
    C -->|nothing to update| Z([Exit: system is up to date])
    C -->|updates available| D[Create backup directory]
    D --> E[Btrfs / ZFS snapshot\nif enabled]
    E --> F[Full backup\n/boot · /etc · pacman DB · package versions]
    F --> G[pacman -Syu --noconfirm]
    G -->|failed| RB[Auto-rollback]
    G -->|success| H[Save versions_after.txt]
    H --> I{systemctl\nis-system-running}
    I -->|running| J{Was the kernel updated?}
    I -->|critical| RB
    J -->|no| OK([Done ✓])
    J -->|yes| K[Check vmlinuz freshness\nand module directory]
    K -->|ok| OK
    K -->|failed| RB
    RB --> L{Rollback successful?}
    L -->|yes| M([System rolled back ✓])
    L -->|no| N([Manual recovery needed\nsee recovery.txt])
```

## Backup layout

Every backup is a timestamped directory:
```
/var/lib/narchsafe/backups/2025-03-08_14-22-07/
├── .complete              ← sentinel file: absent means backup is incomplete
├── packages.txt           ← explicitly installed packages  (pacman -Qqe)
├── versions_before.txt    ← all package versions BEFORE the update
├── versions_after.txt     ← all package versions AFTER the update
├── boot/                  ← /boot copy          (boot_compress = no)
├── boot_backup.tar.gz     ← /boot archive        (boot_compress = yes)
├── etc_backup.tar.gz      ← /etc archive
├── pacman_local_db/       ← copy of /var/lib/pacman/local
├── update.log             ← raw pacman -Syu output
├── rollback.log           ← written if rollback was triggered
└── recovery.txt           ← step-by-step manual recovery guide
```

## How rollback works

1. Restores `/boot` from the backup archive or directory copy
2. Reads `versions_before.txt` (saved before the update)
3. Compares against the current package state (`pacman -Q`)
4. Finds old package files in `/var/cache/pacman/pkg`
5. Runs `pacman -U` to downgrade changed packages
6. Runs `pacman -Rns` to remove packages that were added during the update

## Security design

- All child processes use `execve()` with a minimal hardcoded environment — no shell, no PATH lookup
- All file descriptors opened with `O_CLOEXEC`; pipes created with `pipe2(O_CLOEXEC)`
- File existence checks use `open()+fstat()` instead of `access()` to prevent TOCTOU races
- Backup dirs and log files created with mode `0600`/`0700`
- Binary built with `-fstack-protector-strong -fPIE -pie -Wl,-z,relro,-z,now,-z,noexecstack`
