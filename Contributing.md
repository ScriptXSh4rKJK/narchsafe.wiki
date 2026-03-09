# Contributing

Bug reports, documentation fixes, and code improvements are all welcome.

---

## Getting started
```bash
git clone https://github.com/ScriptXSh4rKJK/narchsafe.git
cd narchsafe
make
git checkout -b feat/your-feature-name
```

---

## Code style (C11)

| Rule | Detail |
|------|--------|
| Indentation | 4 spaces, no tabs |
| Line length | 90 soft, 120 hard |
| Function names | `snake_case` |
| Macros | `UPPER_CASE` |
| Types | `PascalCase` |
| Error handling | Every syscall that can fail must check its return value |
| No `system()` | Use `execve()` via the `run*` helpers in `proc.c` |
| No `sprintf`/`strcpy` | Use `snprintf`/`memcpy` with explicit sizes |
| No `access()` | Use `open()+fstat()` to avoid TOCTOU races |
| Pipes | Always `pipe2(O_CLOEXEC)` instead of `pipe()` |
| FDs | Mark with `O_CLOEXEC` at creation |

---

## Building and testing
```bash
make              # build with gcc
make CC=clang     # build with clang
make clean        # remove artifacts
```

### Zero-warning policy
```
-std=c11 -Wall -Wextra -Wpedantic
-Wformat=2 -Wformat-security -Wshadow
-Wstrict-prototypes -Wdouble-promotion -Wnull-dereference
```

### Smoke tests (no root needed)
```bash
./narchsafe --version
./narchsafe --help
./narchsafe --show-config
./narchsafe --dry-run
./narchsafe --dry-run --no-snapshot
./narchsafe --dry-run rollback --last
```

---

## Pull request checklist

- [ ] One logical change per PR
- [ ] `CHANGELOG.md` updated under `[Unreleased]`
- [ ] `README.md` updated if user-facing behaviour changed
- [ ] Wiki updated if config options, commands, or behaviour changed
- [ ] CI passes (gcc + clang builds)
- [ ] PR description: what problem, how tested, known limitations

---

## Reporting bugs

Open a [GitHub Issue](https://github.com/ScriptXSh4rKJK/narchsafe/issues) with:

- `narchsafe --version`
- `uname -r`
- `systemctl --version | head -1`
- Full command and terminal output
- Relevant lines from `/var/log/narchsafe.log`
- Does it reproduce with `--dry-run`?

---

## Security vulnerabilities

**Do not open a public issue.**

Use [GitHub private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing/privately-reporting-a-security-vulnerability).

Include: description, reproduction steps, impact, suggested fix.
Response within 72 hours.
