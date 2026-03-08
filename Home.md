# NarchSafe

> **A safe system updater for Arch Linux.**
> Backup → optional Btrfs/ZFS snapshot → `pacman -Syu` → post-update checks → auto-rollback if anything goes wrong.

[![CI](https://github.com/ScriptXSh4rKJK/narchsafe/actions/workflows/ci.yml/badge.svg)](https://github.com/ScriptXSh4rKJK/narchsafe/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/ScriptXSh4rKJK/narchsafe/blob/main/LICENSE)
[![Version](https://img.shields.io/badge/version-1.2.0-green.svg)](https://github.com/ScriptXSh4rKJK/narchsafe/blob/main/CHANGELOG.md)

---

## What is this?

Arch Linux is a rolling release. Every `pacman -Syu` can break your system — a bad kernel update, a broken config in `/etc`, a removed dependency. Without a safety net, the only way back is a live USB and a lot of manual work.

`narchsafe` is that safety net. It creates a full backup before every update and automatically rolls back the system if something goes wrong.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Installation]] | Build and install |
| [[Configuration]] | All config options explained |
| [[Usage]] | Commands and examples |
| [[How-It-Works]] | What happens under the hood |
| [[Rollback]] | Auto-rollback and manual rollback |
| [[Troubleshooting]] | Common errors and fixes |

---

## Quick Start
```bash
git clone https://github.com/ScriptXSh4rKJK/narchsafe.git
cd narchsafe && make && sudo make install
sudo narchsafe
```

For more details → [[Installation]]
