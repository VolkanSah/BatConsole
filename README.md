# BatConsole

Old laptop as a small Ubuntu Server box: terminal-first, optional light desktop, local Git server.

![X201](assets/x201-cover.jpg)

**Reference machine:** ThinkPad X201, 8 GB RAM, SATA SSD.
**Reference OS:** Ubuntu Server 26.04 LTS (supported until April 2031), 64-bit.

## Why Server, not Desktop

The Ubuntu 26.04 desktop asks for 6 GB RAM and 25 GB disk; Server starts at 1.5 GB RAM / 4 GB disk. Add XFCE only when needed, started by hand, no display manager.

## Guide

| # | Doc | Status |
|---|-----|--------|
| 1 | [Install, WiFi, updates](docs/01-install.md) | ⚠️ untested on 26.04 |
| 2 | [Optional desktop, keyboard, Firefox](docs/02-desktop.md) | tested on X201 (XFCE, keyboard) |
| 3 | [Dev stack: Git, Apache/PHP, DBs, uv](docs/03-dev-stack.md) | ⚠️ untested |
| 4 | [Forgejo (local GitHub alternative)](docs/04-forgejo.md) | ⚠️ untested |
| 5 | [Security basics and audit](docs/05-security.md) | ⚠️ untested |
| 6 | [Hardware checks](docs/06-hardware.md) | ⚠️ untested |
| | [Why Ubuntu, why Apache](docs/why.md) | |

Everything beyond step 1 is optional. Install only what you use.

## Rules

- Read a command before running it. Replace `YOUR_*` values.
- Keep local console access when touching network, SSH or firewall.
- Nothing here is a security guarantee.

## Layout

```
docs/      current guide
archive/   2025 version, historical, do not apply
assets/    images
```

## License

See [LICENSE](LICENSE). Contains placeholders that still need review.
