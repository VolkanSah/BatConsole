# etc/sysctl.conf

Kernel and network hardening from the 2025 guide, adjusted for 26.04 but **untested**. Do not apply it wholesale.

Install as a drop-in and apply:

Run from the repository folder (`cd BatConsole`), otherwise the file is not found. Newer Ubuntu releases often ship no `/etc/sysctl.conf`, drop-ins in `/etc/sysctl.d/` always work.

```bash
ls etc/sysctl.conf
sudo install -m 0644 etc/sysctl.conf /etc/sysctl.d/99-batconsole.conf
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

## VPN, Tor, routing

Comment out or change these lines if you use a VPN, Tor or route traffic:

| Setting | Problem |
|---------|---------|
| `rp_filter = 1` (strict, active in this file) | Drops packets on asymmetric routes: VPNs, WiFi and Ethernet at once. Use `2` (loose) or comment out |
| `accept_redirects`, `send_redirects` | Only relevant if you route; check with your VPN setup |
| `net.ipv4.ip_forward` | Not set here. A VPN server or a router needs it enabled, do not add it otherwise |
| `tcp_timestamps = 0` (disabled here) | Some Tor setups turn it off to reduce clock fingerprinting, enable it on purpose only |

Strict `rp_filter` can still break VPNs, Tor relays and setups with WiFi and Ethernet at once. Check current values first (`sysctl net.ipv4.conf.all.rp_filter`), set only what differs, record the old value.
