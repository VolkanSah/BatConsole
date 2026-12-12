# BatConsole

Give an old laptop or desktop a useful second life. Start with Ubuntu Server, add a small desktop that runs only when needed, and choose the services you want.

Our reference machine is a ThinkPad X201 with 8 GB RAM and an SSD. The guide targets Ubuntu Server 26.04 LTS on 64 bit hardware. Other devices may need different firmware or settings.

A star is appreciated if this project helps you. ⭐

## Contents

1. [Install Ubuntu Server](#1-install-ubuntu-server)
2. [Connect to WiFi](#2-connect-to-wifi)
3. [Update and install tools](#3-update-and-install-tools)
4. [Install the optional desktop](#4-install-the-optional-desktop)
5. [Keyboard troubleshooting](#5-keyboard-troubleshooting)
6. [Basic security](#6-basic-security)
7. [Optional security tools](#7-optional-security-tools)
8. [Optional power and hardware tools](#8-optional-power-and-hardware-tools)
9. [Next chapters](#9-next-chapters)

⚠️ The desktop and keyboard fix were tested on our X201. The other commands need testing on the current installation. Read commands and replace example values before running them. Keep backups and local console access when changing networking, SSH or firewall settings.

## 1. Install Ubuntu Server

1. Back up existing data and verify the backup. Installation can erase the selected disk.
2. Download [Ubuntu Server 26.04 LTS](https://ubuntu.com/download/server), verify the image and write it to a USB drive.
3. Boot from USB. On many ThinkPads, use **F12** for the boot menu.
4. Follow the text based installer. Select your language, keyboard and network if available.
5. Select the correct disk and review the storage summary before confirming. For portable devices with sensitive data, consider disk encryption.
6. Create your user. Select OpenSSH Server if offered and you want remote access.
7. Complete installation, remove the USB drive and reboot.

No internet during installation? Continue offline if the installer allows it. You will need a connection to download updates and additional packages afterward. Missing WiFi firmware may require temporary Ethernet, USB tethering or packages transferred from another computer.

## 2. Connect to WiFi

A home router and a phone hotspot are both WiFi networks. Use the network name and password for whichever is available. Older WiFi cards may require a 2.4 GHz hotspot and a compatible security mode.

Find the interface name first:

```bash
ip -br link
command -v nmcli || true
```

### Option A: NetworkManager

Use this if NetworkManager is installed and manages your WiFi interface:

```bash
nmcli device status
nmcli device wifi list
nmcli --ask device wifi connect 'YOUR_NETWORK_NAME' ifname YOUR_WIFI_INTERFACE
```

The password is requested interactively. Replace the interface with the real name, for example `wlp3s0`.

To disconnect or forget it later:

```bash
nmcli connection show
nmcli connection down 'YOUR_CONNECTION_NAME'
nmcli connection delete 'YOUR_CONNECTION_NAME'
```

### Option B: Netplan

A fresh server may not have NetworkManager. Check existing configuration first:

```bash
ls -l /etc/netplan/
sudo netplan get
```

⚠️ The output may contain passwords. Do not publish it. Netplan combines files; do not create a conflicting definition for an interface already configured elsewhere. Back up any existing file before editing.

If the WiFi interface is not already configured, create a file:

```bash
sudo nano /etc/netplan/90-batconsole-wifi.yaml
```

Replace the interface, network name and password:

```yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlp3s0:
      dhcp4: true
      access-points:
        "YOUR_NETWORK_NAME":
          password: "YOUR_WIFI_PASSWORD"
```

Keep the indentation. Values containing special characters may need YAML escaping. The password is stored in the file.

```bash
sudo chmod 600 /etc/netplan/90-batconsole-wifi.yaml
sudo netplan try
```

Confirm only after testing connectivity. `netplan try` attempts to roll back an unconfirmed change, but keep local console access. To undo a new file you created for this guide, remove that file and run `sudo netplan try` again. Restore your backup if you edited an existing file.

### Test the connection

```bash
ip route
ping -c 3 1.1.1.1
getent hosts ubuntu.com
```

## 3. Update and install tools

```bash
sudo apt update
sudo apt upgrade
sudo apt install git openssh-client rsync htop ncdu curl wget unzip
```

Optional SSH server for remote access:

```bash
sudo apt install openssh-server
sudo systemctl status ssh --no-pager
```

To remove it later, ensure local access first, then run `sudo apt remove openssh-server`. Remove other optional packages by name after reviewing the proposed changes.

## 4. Install the optional desktop

This setup starts XFCE manually. No graphical login is required.

```bash
sudo apt install --no-install-recommends \
  xorg xinit xfce4 xfce4-terminal thunar mousepad \
  network-manager network-manager-gnome policykit-1-gnome
```

Installing NetworkManager does not automatically transfer every existing network interface to it. Check which backend manages an interface before changing networking over SSH.

As your normal user, check for an existing session file:

```bash
ls -la ~/.xinitrc
```

If it does not exist, create it:

```bash
printf '%s\n' 'exec startxfce4' > ~/.xinitrc
```

If it exists, inspect and back it up before editing. Log in on the ThinkPad's local console and run:

```bash
startx
```

Log out of XFCE to return to the console. To undo the session file, remove it only if you created it for this setup, or restore your previous version. Do not remove NetworkManager while it is your only working network backend.

## 5. Keyboard troubleshooting

The system language, console keymap and active XFCE layout can differ. On our X201, the system was configured for German but XFCE listed both `de` and `us`, and `Alt Gr` + `Q` did not produce `@`.

The tested fix was to open **Settings → Keyboard → Layout**, apply German, remove the English layout, then restart. Afterward `Alt Gr` + `Q` worked. If you need both layouts, keep them and check which is active and how they are switched.

To inspect the active X11 layout from an XFCE terminal:

```bash
setxkbmap -query
```

The system setting can be inspected from SSH with `localectl status` and `cat /etc/default/keyboard`. The active XFCE layout may differ.

## 6. Basic security

Keep the system updated, use strong credentials, back up your data and check which services listen on the network:

```bash
sudo ss -tulpn
systemctl --failed
sudo ufw status verbose
```

Keep AppArmor enabled unless you have a specific reason and understand the consequences. For Bash specific scripts, prefer a Bash shebang over changing `/bin/sh` globally. The original guide included both changes; neither is required for the base setup. See [security and configuration](cap-5.md) before making broader changes.

### Optional: firewall

⚠️ Firewall changes can disconnect SSH. Keep local console access and the current SSH session open. Check the actual SSH port with `sudo ss -tlnp`. This example assumes TCP port 22:

```bash
sudo apt install ufw
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw enable
sudo ufw status numbered
```

Test a **second** SSH login before closing the first. This rule allows SSH from any network that can reach the machine; restrict it where practical. Do not open database ports by default.

To stop UFW filtering, run `sudo ufw disable`. Rules remain saved. To remove an added rule, inspect `sudo ufw status numbered` and use `sudo ufw delete NUMBER`; numbers change after each deletion. UFW and direct iptables rules require care when combined: see [Chapter 5](cap-5.md).

## 7. Optional security tools

These tools are optional and their exact Ubuntu 26.04 setup still needs testing. They can produce false positives; a clean result is not proof that a system is uncompromised.

### ClamAV

```bash
sudo apt install clamav clamav-daemon
sudo systemctl status clamav-freshclam --no-pager
```

The freshclam service updates signatures. Do not run `sudo freshclam` simultaneously with a running freshclam service. Check update status before scanning. ClamAV consumes additional memory, particularly with the daemon.

### chkrootkit

```bash
sudo apt install chkrootkit
sudo chkrootkit
```

### rkhunter

```bash
sudo apt install rkhunter
sudo rkhunter --update
sudo rkhunter --check
```

Review update errors and scan warnings. `sudo rkhunter --propupd` updates the trusted file baseline; use it only after checking that the system state is trustworthy, not to silence warnings.

### fail2ban

```bash
sudo apt install fail2ban
sudo systemctl status fail2ban --no-pager
sudo fail2ban-client status
```

For SSH protection, check the actual SSH port and log source first:

```bash
sudo ss -tlnp | grep ssh
sudo ls -l /var/log/auth.log
```

If `/var/log/auth.log` exists and receives SSH authentication events, create a small local jail:

```bash
sudo nano /etc/fail2ban/jail.d/sshd.local
```

```ini
[sshd]
enabled = true
port = ssh
filter = sshd
logpath = /var/log/auth.log
maxretry = 3
bantime = 3600
findtime = 600
```

`port = ssh` refers to the standard SSH service port. If SSH uses a different port, replace it with the actual port. If the system uses the journal instead of `/var/log/auth.log`, use `backend = systemd` in the jail and omit `logpath`; check that the journal contains SSH authentication events first.

Validate and start the jail:

```bash
sudo fail2ban-client -t
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

Keep local console access and a working session. Test carefully from a separate client to avoid locking yourself out. This jail still needs testing on our Ubuntu 26.04 installation. To undo it, remove only the `sshd.local` file created above, restart fail2ban and inspect `sudo fail2ban-client status`. See [Chapter 5](cap-5.md#optional-fail2ban).

To stop fail2ban, use `sudo systemctl disable --now fail2ban`. Remove any of these tools with `sudo apt remove` and the exact package names after reviewing the changes. Remove only configuration files you created and no longer need.

## 8. Optional power and hardware tools

```bash
sudo apt install lm-sensors
sensors
```

TLP can help with laptop power management. Check existing power management before installing it. The `conservative` CPU governor may suit an idle heavy workload if supported; measure behavior and check the active driver before changing defaults. Diagnostics, temperature checks, optional stress testing and rollback guidance are in [Chapter 3](cap-3.md).

## 9. Next chapters

* [Chapter 2: development stack and Python environments](cap-2.md)
* [Forgejo and PostgreSQL](forgejo.md)
* [Hardware checks and tests](cap-3.md)
* [Security audit](cap-4.md)
* [Firewall and configuration](cap-5.md)
* [Why Ubuntu?](why-ubuntu.md)
* [Why Apache?](why-apache.md)

The files in `reference-2025` are historical reference material and may contain unsafe or outdated instructions. Do not apply the old sysctl file wholesale.

## License

See [LICENSE](LICENSE). The existing custom license and its placeholders still need review.

[Next: development stack](cap-2.md) | [Forgejo](forgejo.md) | [All chapters](#9-next-chapters)
