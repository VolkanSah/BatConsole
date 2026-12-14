# Chapter 4: Security audit checklist
> Learn the basics checks of your system!

Optional. An audit raises questions, it does not prove a system is secure or anonymous. Use it only on systems you own or are authorised to assess. All commands here are read only. Review output for private data before sharing it. If a check leads to a change, record the original state and a recovery path first.

## Contents

* [Updates and services](#updates-and-services)
* [Kernel and boot](#kernel-and-boot)
* [Network exposure](#network-exposure)
* [Accounts, sudo, SSH](#accounts-sudo-ssh)
* [Files and permissions](#files-and-permissions)
* [Processes and memory](#processes-and-memory)
* [Logs and traces](#logs-and-traces)
* [Time, DNS, browser traces](#time-dns-browser-traces)
* [Optional: Tor review](#optional-tor-review)
* [Backups](#backups)
* [Lockdown readiness](#lockdown-readiness)
* [Quick check](#quick-check)

## Updates and services

```bash
apt list --upgradable
systemctl --failed
systemctl list-unit-files --type=service --state=enabled
systemctl --type=service --state=running
sudo aa-status
```

Do not disable AppArmor to make the checklist look clean.

## Kernel and boot

```bash
cat /proc/sys/kernel/randomize_va_space   # 2 expected
cat /proc/sys/kernel/kptr_restrict        # 1 or 2
cat /proc/sys/kernel/dmesg_restrict       # 1
cat /proc/sys/fs/suid_dumpable
cat /proc/sys/kernel/modules_disabled
mokutil --sb-state
cat /proc/cmdline
lsmod | head -30
```

`mokutil` may be missing (`sudo apt install mokutil`). Look in `/proc/cmdline` for `init=/bin/sh`, `single`, `emergency`, `rescue`. Compare values with the defaults before changing them ([Chapter 5](cap-5.md)).

## Network exposure

```bash
ip -br address
ip route show table all
ip -6 addr show | grep -v ' ::1'
sudo ss -tulpn
sudo ss -tn state established
sudo ufw status verbose
sudo iptables -L -n -v
sudo nft list ruleset
sudo lsof -i -n | grep -v -E '127.0.0.1|::1'
```

For each listening service ask: who needs it, which address is it bound to, is access controlled? Check IPv4 and IPv6. An inactive UFW can simply mean another firewall is used, inspect the real ruleset instead of assigning a score. Some commands may not be installed.

## Accounts, sudo, SSH

```bash
awk -F: '$3==0 {print $1}' /etc/passwd          # only root
sudo awk -F: '$2=="" {print $1}' /etc/shadow    # empty passwords
grep -E '/bin/(bash|sh|zsh|fish)$' /etc/passwd
getent group sudo
sudo visudo -c
sudo grep -r NOPASSWD /etc/sudoers /etc/sudoers.d/
getcap -r /usr 2>/dev/null | head
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication) '
```

`sshd -T` shows the effective configuration for a default context; `Match` blocks can change it per connection. Key login only helps if you tested a second login before disabling passwords.

## Files and permissions

```bash
ls -la /etc/passwd /etc/shadow /etc/group
find ~/.ssh /etc/ssh -type f -exec ls -la {} \; 2>/dev/null
find /etc /usr/bin /usr/sbin -perm -002 -type f 2>/dev/null
sudo find / -xdev \( -perm -4000 -o -perm -2000 \) -type f 2>/dev/null | head -30
findmnt -o TARGET,FSTYPE,OPTIONS | grep -E 'nodev|nosuid|noexec'
ls -lad /tmp /var/tmp
sudo find /home /root \( -name '*password*' -o -name '*passwd*' -o -name 'wallet.dat' \) 2>/dev/null
sudo find / -xdev \( -name '*.bak' -o -name '*~' -o -name '*.old' \) 2>/dev/null | head -20
```

Private keys should be mode 600, `~/.ssh` 700. Never post the output of the last two commands.

## Processes and memory

```bash
ps aux --sort=-%mem | head -15
ps -eo user,pid,comm | awk '$1=="root"' | grep -v '\['
swapon --show
cat /proc/sys/vm/overcommit_memory
find /var/crash /tmp /var/tmp \( -name 'core*' -o -name '*.core' \) 2>/dev/null
```

## Logs and traces

```bash
last | head -15
last | grep -E ' (0[0-5]|2[2-3]):'
sudo journalctl -u ssh --since "7 days ago" | grep -i 'failed' | tail -10
sudo grep 'Failed password' /var/log/auth.log | tail -10
echo "HISTSIZE=$HISTSIZE HISTFILESIZE=$HISTFILESIZE"
grep -E '(wget|curl|ssh|scp|rsync)' ~/.bash_history | tail -5
sudo find /var/log -name '*.log' -newermt '1971-01-01' ! -newermt '1971-01-02' 2>/dev/null
```

Which of the two failed login commands works depends on whether `/var/log/auth.log` exists on your system. A 1970 or 1971 timestamp on a log file is worth a look. Shell history can contain secrets, do not share it.

## Time, DNS, browser traces

```bash
timedatectl status
timedatectl show-timesync
cat /etc/resolv.conf
resolvectl status
dig AAAA ubuntu.com
find /home -maxdepth 3 \( -name '.mozilla' -o -name '.config' -path '*chrom*' \) 2>/dev/null
which java javac
```

Time zone and NTP settings can reveal your region, only act on that if your threat model includes it. A grep of config files cannot prove the absence of DNS or WebRTC leaks.

## Optional: Tor review

Only if you run Tor ([chapter 2](cap-2.md#8-optional-tor-hidden-service)).

```bash
ps aux | grep '[t]or'
sudo grep -E '^(Log|DataDirectory|HiddenServiceDir|DNSPort|ControlPort)' /etc/tor/torrc
sudo find /var/lib/tor -maxdepth 2 -exec ls -ld {} \;
sudo ss -tlnp | grep -E ':(9050|9051)'
sudo find /var/log -name '*tor*' -exec ls -la {} \;
```

Hidden service key files should be mode 600 and readable only by the tor user. Look for backup files (`*~`, `*.bak`) in the hidden service directory and never print `hostname` files into shared logs. Do not expose a database as a hidden service without a specific design and an independent review.

## Backups

Confirm that backups contain repositories, database dumps, configuration and attachments. Test a restore in an isolated location. Encrypt backup media when needed and keep one copy away from the laptop. A Git mirror alone does not capture all Forgejo data.

## Lockdown readiness

```bash
lsblk -f | grep -i crypt
which shred wipe srm
ip -br link
```

Is the disk encrypted? Do you have a plan to cut the network quickly (`sudo ip link set wlp3s0 down`)? Secure deletion on SSDs is unreliable, encryption is the real protection.

## Quick check

```bash
echo "ASLR:        $(cat /proc/sys/kernel/randomize_va_space)"
echo "Swap lines:  $(swapon --show | wc -l)"
echo "IPv6 addrs:  $(ip -6 addr show | grep -c -v ' ::1')"
echo "Listeners:   $(ss -tuln | grep -vc -E '127.0.0.1|::1')"
echo "Root procs:  $(ps -eo user | grep -c '^root')"
echo "SUID files:  $(sudo find / -xdev -perm -4000 2>/dev/null | wc -l)"
echo "Failed svcs: $(systemctl --failed --no-legend | wc -l)"
```

Numbers without context mean little, compare them with your own baseline.

[Back to README](README.md) | [Chapter 3](cap-3.md) | [Chapter 5](cap-5.md)
