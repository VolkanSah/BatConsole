# etc/sysctl.conf

Kernel and network hardening from the 2025 guide, adjusted for 26.04 but **not full tested**. Do not apply it wholesale.

Install as a drop-in and apply:

```bash
sudo cp etc/sysctl.conf /etc/sysctl.d/99-batconsole.conf
sudo sysctl --system
```

Undo: delete the file, reboot (or set the old runtime values back).

Disabled by default in this file, enable only on purpose:

| Setting | Why it is off |
|---------|---------------|
| `icmp_echo_ignore_all` | Blocks ping, breaks diagnostics and monitoring |
| `tcp_timestamps = 0` | Little gain, can hurt TCP behaviour |
| `accept_ra = 0` (IPv6) | Breaks IPv6 autoconfiguration, WiFi hotspots included |
| `conf.*.rp_filter` | Redundant with `all` and `default` |

Strict `rp_filter` can still break VPNs, Tor relays and setups with WiFi and Ethernet at once. Check current values first (`sysctl net.ipv4.conf.all.rp_filter`), set only what differs, record the old value.
