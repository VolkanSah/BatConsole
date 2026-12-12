# Archive

`2025/` is the original guide (Ubuntu 24.04, PHP 8.3, PostgreSQL 16). Kept for history only.

Do not copy from it blindly. Known problems:

- `etc/sysctl.conf` sets `icmp_echo_ignore_all=1` and `tcp_timestamps=0` and was never tested on a portable setup.
- Disables AppArmor and the default `/bin/sh`.
- Hard-coded PHP 8.3 / PostgreSQL 16 paths.
- iptables rules mixed with UFW.
- Tor sections were never verified.

Current docs are in [`../docs`](../docs).
