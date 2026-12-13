# Chapter 5: Server hardening

Optional. This is damage reduction, not a security guarantee. Several settings below can lock you out or break services. Keep local console access, back up each file before editing, test one change at a time and know the rollback. You are responsible for your own system.

## Contents

* [SSH](#ssh)
* [Firewall](#firewall)
* [Kernel settings (sysctl)](#kernel-settings-sysctl)
* [Shared memory](#shared-memory)
* [Users and sudo](#users-and-sudo)
* [Apache](#apache)
* [Logging and fail2ban](#logging-and-fail2ban)
* [File permissions](#file-permissions)
* [Packages and services](#packages-and-services)
* [Manual verification](#manual-verification)
* [Backups and recovery](#backups-and-recovery)

## SSH

Before disabling password login or changing the port:

1. Confirm physical console access.
2. Install and test a public key in a second session.
3. Back up the file you will change.
4. Check the effective configuration, including drop-ins and `Match` blocks.
5. If you change the port, allow the new port in the firewall first.
6. Validate with `sudo sshd -t`, reload, test a new session, then close the old one.

Ubuntu reads `/etc/ssh/sshd_config.d/*.conf`. Use a drop-in instead of editing the main file:

```bash
sudo nano /etc/ssh/sshd_config.d/10-batconsole.conf
```

```conf
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
MaxAuthTries 3
ClientAliveInterval 300
ClientAliveCountMax 2
AllowUsers yourusername
```

Disabling passwords is stressful on a dev box. Three options, pick one:

**A: Keys with little pain (recommended).** Two commands from your client, then it just works:

```bash
ssh-keygen -t ed25519
ssh-copy-id YOURUSER@SERVER_IP
```

Test the key login in a second session, then set `PasswordAuthentication no`.

**B: Passwords only from your LAN.** Keys everywhere else. Put the `Match` block at the end of the drop-in and use your own subnet:

```conf
PasswordAuthentication no
Match Address 192.168.1.0/24
    PasswordAuthentication yes
```

**C: Passwords on, risk reduced.** Only for a box that is never reachable from the internet: keep `AllowUsers` and `MaxAuthTries 3`, add `sudo ufw limit 22/tcp` and fail2ban ([README, section 8](README.md#8-optional-security-tools)), use a long passphrase.

Optional: `Port 2222`. A different port is not a replacement for authentication. `Protocol 2` is obsolete, do not add it.

```bash
sudo sshd -t
sudo systemctl reload ssh
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|allowusers) '
```

Ubuntu may use socket activation for SSH. If a port change does not take effect, check `systemctl status ssh.socket`. Undo: remove the drop-in, validate, reload.

## Firewall

UFW is a frontend, Ubuntu may use an iptables compatibility layer on top of nftables. Pick one management approach, do not mix raw `iptables` rules with UFW.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp comment 'SSH from LAN'
sudo ufw limit 22/tcp comment 'SSH rate limit'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw enable
sudo ufw status numbered
```

Replace the subnet and ports with your own and use either the LAN rule or the `limit` rule for SSH, not necessarily both. Web rules allow every reachable network, restrict them on a portable server. Never open database ports, and do not expose database tools just because Apache is reachable.

Undo only rules you added: `sudo ufw delete NUMBER` (numbers shift after each deletion). `sudo ufw disable` stops filtering and keeps rules. Avoid `ufw reset` unless you have a recovery plan.

If you route a database through Tor, reconsider ([chapter 2](cap-2.md#8-optional-tor-hidden-service)).

## Kernel settings (sysctl)

The reviewed file is [`etc/sysctl.conf`](etc/README.md), untested on 26.04 and not meant to be applied wholesale. Newer Ubuntu releases often ship no `/etc/sysctl.conf`, that is fine, drop-ins in `/etc/sysctl.d/` always work. Run the commands from the repository folder (`cd BatConsole`), otherwise `etc/sysctl.conf` does not exist. Install as a drop-in, apply, validate:

```bash
ls etc/sysctl.conf
sudo install -m 0644 etc/sysctl.conf /etc/sysctl.d/99-batconsole.conf
sudo sysctl --system
sudo sysctl -a 2>/dev/null | grep -E 'rp_filter|accept_redirects|send_redirects|accept_source_route|log_martians|icmp_echo_ignore|tcp_syncookies'
```

Record the old runtime value of each key before you change it. Undo: delete the drop-in and reboot.

## Shared memory

Optional. In `/etc/fstab`:

```text
tmpfs /dev/shm tmpfs defaults,noexec,nosuid,nodev 0 0
```

Prevents running code from shared memory. `noexec` on `/dev/shm` can break some programs (browsers, Selenium, JIT based software), test with your real workload. Apply with `sudo mount -o remount /dev/shm`, undo by removing the line and remounting.

## Users and sudo

```bash
sudo visudo -c
sudo -l
getent group sudo
```

Give sudo only to people who need it. Remove a user from the group with `sudo deluser USERNAME sudo`. Edit sudoers only with `sudo visudo`.

Lock accounts you do not need:

```bash
grep -E 'nobody|daemon|bin|sys|sync|games|man|lp|mail|news|uucp|proxy|www-data|backup|list|irc' /etc/passwd
sudo usermod -L -s /usr/sbin/nologin games
sudo usermod -L -s /usr/sbin/nologin news
sudo usermod -L -s /usr/sbin/nologin uucp
sudo usermod -L -s /usr/sbin/nologin irc
```

Do not touch `www-data` while Apache runs, and be careful with `mail`, `proxy`, `backup`, `nobody` and `daemon`, services may use them.

## Apache

```bash
sudo a2enmod headers
sudo nano /etc/apache2/conf-available/security.conf
```

```apache
ServerTokens Prod
ServerSignature Off
Header always set X-Content-Type-Options nosniff
Header always set X-Frame-Options DENY
```

Add `Strict-Transport-Security` only when the site really runs on HTTPS, otherwise browsers lock you out of plain HTTP. `X-XSS-Protection` is obsolete. Hide dotfiles and sensitive extensions (allow `/.well-known/` if you use certbot):

```apache
<FilesMatch "^\.">
    Require all denied
</FilesMatch>
<FilesMatch "\.(bak|config|sql|log)$">
    Require all denied
</FilesMatch>
```

```bash
sudo a2enconf security
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -I http://127.0.0.1 | grep -E 'Server:|X-'
```

Keep `/server-status` closed or restricted to localhost. More: [ModSecurity guide](https://github.com/VolkanSah/ModSecurity-Webserver-Protection-Guide), [Security headers](https://github.com/VolkanSah/Security-Headers). Be careful, a WAF needs tuning.

## Logging and fail2ban

Ubuntu logs to the journal, and often to `/var/log` through rsyslog.

```bash
sudo journalctl -u ssh --since today
systemctl status rsyslog --no-pager
cat /etc/logrotate.d/rsyslog
```

Ubuntu rotates its own logs by default. For fail2ban see [README, section 8](README.md#8-optional-security-tools). A jail for Apache login failures:

```bash
sudo nano /etc/fail2ban/jail.d/apache-auth.local
```

```ini
[apache-auth]
enabled = true
logpath = /var/log/apache2/error.log
maxretry = 3
bantime = 3600
```

If you moved SSH to another port, set `port` in the `[sshd]` jail as well. Validate with `sudo fail2ban-client -t`, restart, check `sudo fail2ban-client status`. Undo: delete the file, restart.

## File permissions

```bash
ls -la /etc/passwd /etc/shadow
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
sudo chown -R www-data:www-data /var/www/html
sudo find /var/www/html -type d -exec chmod 755 {} +
sudo find /var/www/html -type f -exec chmod 644 {} +
```

Ubuntu already sets `/etc/passwd` to 644 and `/etc/shadow` to 640, do not tighten further without a reason. Do not put `.env` files or other secrets inside the web root.

## Packages and services

```bash
sudo apt autoremove
sudo apt purge telnet ftp rsh-client
sudo systemctl disable --now cups avahi-daemon bluetooth
sudo ss -tulpn
systemctl --type=service --state=running
```

Snap: see [README, section 5](README.md#5-install-a-browser) for removing and blocking snapd.

The `disable` line reports errors for services that are not installed, that is fine. Check afterwards that nothing you need is gone.

## Manual verification

* `PermitRootLogin yes` in the effective SSH config, or password login you did not intend: fix it.
* `Status: inactive` for UFW with no other firewall: fix it.
* Full version strings in the Apache `Server:` header: fix it.
* Daemon accounts with login shells: lock them.
* IP forwarding enabled without purpose: check `sysctl net.ipv4.ip_forward`.
* Logs that never rotate: check logrotate.

Final check:

```bash
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication) '
sudo ufw status
sudo ss -tulpn
sudo journalctl -u ssh --since "7 days ago" | grep -i failed | tail -5
apt list --upgradable
```

## Backups and recovery

Before configuration changes save the original file with restricted permissions, note what you changed and know how to restore it. Test backups by restoring to a safe location. For PostgreSQL and Forgejo use a consistent, documented backup method, do not copy live database files at random.

[Back to README](README.md) | [Chapter 4](cap-4.md) | [Why Ubuntu](why-ubuntu.md)
