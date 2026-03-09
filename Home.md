# NarchSafe

> **A safe system updater for Arch Linux.**
> Creates a full backup before every update, then automatically rolls back if anything goes wrong.

[![CI](https://github.com/ScriptXSh4rKJK/narchsafe/actions/workflows/ci.yml/badge.svg)](https://github.com/ScriptXSh4rKJK/narchsafe/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/ScriptXSh4rKJK/narchsafe/blob/main/LICENSE)
[![Version](https://img.shields.io/badge/version-1.2.0-green.svg)](https://github.com/ScriptXSh4rKJK/narchsafe/blob/main/CHANGELOG.md)

---

## The problem

Arch Linux is a rolling release. Every `pacman -Syu` can break your system — a bad kernel update, a broken config in `/etc`, a package that removes a dependency something else needed. Without a safety net, the only way back is a live USB and a lot of manual work.

`narchsafe` is that safety net.

---

## What it does
```
sudo narchsafe
    |
    +-- 1. Check for a stale pacman lock
    +-- 2. Check for pending updates  (pacman -Qu)
    |      +-- nothing to update -> exit cleanly
    +-- 3. Create timestamped backup directory
    +-- 4. Btrfs / ZFS snapshot  (if enabled)
    +-- 5. Full backup
    |       +-- Package list           packages.txt
    |       +-- Package versions       versions_before.txt
    |       +-- /boot                  cp -a  or  tar.gz
    |       +-- /etc                   tar.gz
    |       +-- Pacman local DB        pacman_local_db/
    +-- 6. pacman -Syu --noconfirm     (output tee'd to update.log)
    +-- 7. Save versions_after.txt
    +-- 8. Post-update checks
    |       +-- systemctl is-system-running
    |       +-- kernel image freshness + module directory
    +-- 9. Auto-rollback on failure    (if auto_rollback = yes)
    |       +-- Restore /boot from backup
    |       +-- pacman -U  (downgrade changed packages from cache)
    |       +-- pacman -Rns  (remove packages added during update)
    +-- 10. Write recovery.txt with full manual recovery steps
```

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Installation]] | Build, install, uninstall |
| [[Configuration]] | Every config option with defaults and examples |
| [[Usage]] | All commands, flags, exit codes, systemd timer, cron |
| [[How-It-Works]] | Architecture, backup layout, security design |
| [[Rollback]] | Auto-rollback, manual rollback, live USB recovery |
| [[Snapshots]] | Btrfs and ZFS snapshot setup and usage |
| [[Notifications]] | Desktop (notify-send) and Telegram setup |
| [[Troubleshooting]] | Common errors and how to fix them |
| [[FAQ]] | Frequently asked questions |
| [[Contributing]] | Code style, build, testing, submitting PRs |

---

## Quick start
```bash
git clone https://github.com/ScriptXSh4rKJK/narchsafe.git
cd narchsafe && make && sudo make install
sudo narchsafe
narchsafe --dry-run   # preview without changes
```
