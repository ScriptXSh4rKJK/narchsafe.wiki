# How It Works

## Full flow diagram
```mermaid
flowchart TD
    A([sudo narchsafe]) --> B[Acquire lock]
    B --> C[Check stale pacman lock]
    C --> D[Check free disk space]
    D --> E[pacman -Qu: any updates?]
    E -->|nothing| Z([Exit 0 - up to date])
    E -->|updates| F[Create backup dir YYYY-MM-DD_HH-MM-SS]
    F --> G{snapshot = yes?}
    G -->|Btrfs| H[btrfs subvolume snapshot -r /]
    G -->|ZFS| I[zfs snapshot dataset@narchsafe-...]
    G -->|other FS| J
    H --> J[Full backup]
    I --> J
    J --> K[Write .complete sentinel]
    K --> L[Write recovery.txt]
    L --> M[pacman -Syu --noconfirm]
    M -->|exit != 0| RB
    M -->|exit 0| N[Save versions_after.txt]
    N --> O[systemctl is-system-running]
    O -->|critical/maintenance| RB[Auto-rollback]
    O -->|running/degraded| P{kernel updated?}
    P -->|no| OK([Exit 0 - done])
    P -->|yes| Q[Check vmlinuz mtime + modules]
    Q -->|ok| OK
    Q -->|stale/missing| RB
    RB --> R[Restore /boot]
    R --> S[pacman -U old packages]
    S --> T[pacman -Rns new packages]
    T --> U{rollback ok?}
    U -->|yes| V([Exit 7 - rolled back])
    U -->|no| W([Exit 5 - manual recovery needed])
```

---

## Module map

| Module | File | Responsibility |
|--------|------|----------------|
| Entry point | `main.c` | Argument parsing, signal setup, mode dispatch |
| Config | `cfg.c` | Parse `/etc/narchsafe.conf`, apply defaults |
| Logging | `log.c` | syslog + file + stderr/stdout |
| Locking | `lock.c` | flock-based single-instance lock |
| Process | `proc.c` | Safe fork/execve helpers with SAFE_ENV |
| Backup | `backup.c` | /boot, /etc, pacman DB, package lists |
| Checks | `checks.c` | pacman lock, systemctl health, kernel freshness |
| Snapshot | `snapshot.c` | Detect Btrfs/ZFS, create snapshots |
| Update | `update.c` | Run pacman -Syu, orchestrate post-checks |
| Rollback | `rollback.c` | Restore /boot, downgrade/remove packages |
| Notify | `notify.c` | notify-send and Telegram |
| Utilities | `utils.c` | Free space, timestamps, backup pruning |

---

## Backup directory layout
```
/var/lib/narchsafe/backups/
+-- 2025-03-08_14-22-07/
    +-- .complete              <- sentinel: absent = backup incomplete
    +-- packages.txt           <- pacman -Qqe
    +-- versions_before.txt    <- all versions BEFORE update
    +-- versions_after.txt     <- all versions AFTER update
    +-- boot/                  <- /boot copy        (boot_compress = no)
    +-- boot_backup.tar.gz     <- /boot archive      (boot_compress = yes)
    +-- etc_backup.tar.gz      <- /etc archive
    +-- pacman_local_db/       <- /var/lib/pacman/local copy
    +-- update.log             <- raw pacman -Syu output
    +-- rollback.log           <- written if rollback triggered
    +-- recovery.txt           <- manual recovery guide
```

---

## Security design

| Mechanism | Detail |
|-----------|--------|
| No shell | All children use `execve()` - never `system()` or `popen()` |
| Minimal environment | Children receive only PATH, HOME, LANG via SAFE_ENV[] |
| No PATH search | All binary paths hardcoded at compile time |
| O_CLOEXEC everywhere | FDs do not leak across fork+exec |
| pipe2(O_CLOEXEC) | Atomic pipe creation - no race with fcntl() |
| No TOCTOU | Existence checks use open()+fstat() instead of access() |
| 0600/0700 permissions | Backup dirs and logs are not world-readable |
| Hardened binary | -fstack-protector-strong -fPIE -pie -Wl,-z,relro,-z,now,-z,noexecstack |
