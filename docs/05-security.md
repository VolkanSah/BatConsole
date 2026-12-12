# 5. Security basics and audit

Damage reduction, not a guarantee. Keep local console access. Don't share command output without checking for IPs, hostnames, keys.

## Baseline

```bash
sudo apt update && sudo apt upgrade
sudo ss -tulpn
systemctl --failed
sudo ufw status verbose
```

Per listening service: who needs it, which address, is access controlled?

Leave AppArmor on (`sudo aa-status`). Don't change `/bin/sh`.

## Firewall (UFW)

```bash
sudo apt install ufw
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw enable
sudo ufw status numbered
```

- Open a **second** SSH session to test before closing the first.
- Check the real SSH port: `sudo ss -tlnp | grep ssh`.
- Restrict sources where possible, e.g. `sudo ufw allow from 192.168.1.0/24 to any port 22` (use your subnet).
- Open 80/443 only for services you run. Never open DB ports.
- Don't mix raw `iptables` rules with UFW.
- Remove a rule: `sudo ufw delete NUMBER` (numbers shift after each delete). Stop filtering: `sudo ufw disable`.

## SSH

Before disabling passwords or changing the port:

1. Console access available.
2. Key login tested in a second session.
3. Back up the file you edit. Prefer a drop-in in `/etc/ssh/sshd_config.d/`.
4. Check effective config: `sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication) '`
5. New port: allow it in the firewall first.
6. `sudo sshd -t`, reload, test a new session, then close the old one.

## fail2ban

```bash
sudo apt install fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

The package usually enables the `sshd` jail already. Verify with the commands above before writing your own. If you need one, create `/etc/fail2ban/jail.d/sshd.local`:

```ini
[sshd]
enabled = true
backend = systemd
maxretry = 5
bantime = 1h
```

```bash
sudo fail2ban-client -t
sudo systemctl restart fail2ban
```

With a non-default SSH port, add `port = YOURPORT`. Undo: delete the file, restart.

## ClamAV, chkrootkit, rkhunter

Optional, RAM-hungry (ClamAV), false positives are normal, a clean result proves nothing.

```bash
sudo apt install rkhunter chkrootkit
sudo rkhunter --update && sudo rkhunter --check
sudo chkrootkit
```

`rkhunter --propupd` only after you verified the system is clean, not to silence warnings. Don't run `freshclam` by hand while the `clamav-freshclam` service runs.

## Audit checklist

```bash
apt list --upgradable
ip -br address && ip route
sudo ss -tulpn
getent group sudo
sudo visudo -c
sudo sshd -t
```

Backups: do they contain repos, DB dumps, config, attachments? Restore tested? One copy off the laptop?

## Kernel settings

Ubuntu defaults cover most of it. The 2025 `sysctl.conf` is archived and **not** to be applied wholesale. Change one value at a time, record the old one, test rollback.

Next: [Hardware checks](06-hardware.md)
