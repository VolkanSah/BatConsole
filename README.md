# BatConsole - "Build your own Batcave"
> Perfect Server - Ubuntu 26.04 LTS

Give an old laptop or desktop a useful second life. Start with Ubuntu Server, add a small desktop that runs only when needed, and choose the services you want.

Our reference machine is a ThinkPad X201 with 8 GB RAM and an SSD. The guide targets Ubuntu Server 26.04 LTS on 64 bit hardware. Other devices may need different firmware or settings.


A real ⭐ is appreciated if this project helps you.

## Contents

1. [Install Ubuntu Server](#1-install-ubuntu-server)
2. [Connect to WiFi](#2-connect-to-wifi)
3. [Update and install tools](#3-update-and-install-tools)
4. [Install the optional desktop](#4-install-the-optional-desktop)
5. [Install a browser](#5-install-a-browser)
6. [Keyboard troubleshooting](#6-keyboard-troubleshooting)
7. [Basic security](#7-basic-security)
8. [Optional security tools](#8-optional-security-tools)
9. [Optional power and hardware tools](#9-optional-power-and-hardware-tools)
10. [Next chapters](#10-next-chapters)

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

### Optional: Stop waiting for the network at boot

Useful if the system waits a long time for a network connection at boot, for example when using WiFi. See what is slow first:

```bash
systemd-analyze blame | head
```

If `systemd-networkd-wait-online.service` is at the top:

```bash
sudo systemctl mask systemd-networkd-wait-online.service
```

Reboot to test the change.

⚠️ Networking still works, but services that need a connection immediately at boot may start before it is ready.

If NetworkManager manages your WiFi, the slow unit is `NetworkManager-wait-online.service` instead, mask that one the same way.

To undo:

```bash
sudo systemctl unmask systemd-networkd-wait-online.service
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

## 5. Install a browser

Optional. Needed for the desktop, for web UIs such as Forgejo and for [Selenium](cap-2.md#6-selenium-and-webdriver). On a headless server you can skip it and use headless mode.

| Goal | Choice |
|------|--------|
| Daily browsing in XFCE | Firefox from Mozilla's apt repository |
| Selenium and WebDriver | Chrome for Testing via Selenium Manager (nothing to install), or Firefox plus geckodriver |
| Snap is fine for you | `sudo snap install firefox` or `sudo snap install chromium` |

### Why not snap

Ubuntu ships Firefox and Chromium only as snaps. The `firefox` and `chromium-browser` deb packages are small wrappers that install the snap. On an old laptop that hurts:

* Snaps are compressed images mounted at runtime. Cold starts are slow on old CPUs and disks.
* They cost extra disk and RAM, add loop devices to `lsblk` and `df`, and refresh themselves in the background.
* Confinement hides parts of the filesystem from the app. Outside tools such as geckodriver can hang or fail, see [Selenium](cap-2.md#6-selenium-and-webdriver).
* A second package system next to apt to update, audit and back up.

Check what you have:

```bash
snap list
```

### Remove the Firefox snap

```bash
sudo snap remove --purge firefox
sudo apt remove firefox
snap list
```

The second line only matters if the wrapper package is installed. Your profile (bookmarks, passwords) lives in `~/snap/firefox`, copy it first if you need it. `--purge` skips the automatic snapshot that snap otherwise keeps. Existing snapshots stay: list them with `sudo snap saved`, delete one with `sudo snap forget SET_ID`.

### Firefox without snap

Mozilla runs its own apt repository, see [Install Firefox on Linux](https://support.mozilla.org/kb/install-firefox-linux). Untested on 26.04.

```bash
sudo install -d -m 0755 /etc/apt/keyrings
wget -q https://packages.mozilla.org/apt/repo-signing-key.gpg -O- | sudo tee /etc/apt/keyrings/packages.mozilla.org.asc > /dev/null
gpg -n -q --import --import-options import-show /etc/apt/keyrings/packages.mozilla.org.asc
```

Compare the fingerprint with the one on Mozilla's page. Stop if it differs. Then:

```bash
echo "deb [signed-by=/etc/apt/keyrings/packages.mozilla.org.asc] https://packages.mozilla.org/apt mozilla main" | sudo tee /etc/apt/sources.list.d/mozilla.list > /dev/null
printf 'Package: *\nPin: origin packages.mozilla.org\nPin-Priority: 1000\n' | sudo tee /etc/apt/preferences.d/mozilla > /dev/null
sudo apt update
apt policy firefox
sudo apt install firefox
```

`apt policy firefox` must show `packages.mozilla.org` as the candidate, not Ubuntu's wrapper. Without the pin, apt may install the snap wrapper again. Check afterwards with `snap list` and `firefox --version`.

Undo: `sudo apt remove firefox`, then delete `/etc/apt/sources.list.d/mozilla.list`, `/etc/apt/preferences.d/mozilla` and `/etc/apt/keyrings/packages.mozilla.org.asc`.

### Chromium and Chrome

Ubuntu has no deb Chromium. Two ways:

* **Selenium Manager (best for automation).** Nothing to install: on first run Selenium downloads Chrome for Testing and the matching chromedriver into `~/.cache/selenium`. It is not a system browser and has no menu entry. See [Selenium](cap-2.md#6-selenium-and-webdriver).
* **Snap.** `sudo snap install chromium`. Works, with the snap downsides above.

### Remove snapd completely (optional)

Only if you need no snap at all.

```bash
snap list
sudo snap remove --purge NAME
sudo apt purge snapd
rm -rf ~/snap
```

Repeat the second line for every snap except `snapd` first. Read apt's removal list before confirming: Firefox and Chromium wrappers may go, that is expected. Abort if it wants to remove more than that.

Block it from coming back:

```bash
printf 'Package: snapd\nPin: release a=*\nPin-Priority: -10\n' | sudo tee /etc/apt/preferences.d/nosnap.pref > /dev/null
sudo apt update
```

Afterwards `sudo apt install firefox` from Ubuntu's archive no longer works, use Mozilla's repository above. Undo: delete `nosnap.pref`, run `sudo apt update` and `sudo apt install snapd`.

## 6. Keyboard troubleshooting

The system language, console keymap and active XFCE layout can differ. On our X201, the system was configured for German but XFCE listed both `de` and `us`, and `Alt Gr` + `Q` did not produce `@`.

The tested fix was to open **Settings > Keyboard > Layout**, apply German, remove the English layout, then restart. Afterward `Alt Gr` + `Q` worked. If you need both layouts, keep them and check which is active and how they are switched.

To inspect the active X11 layout from an XFCE terminal:

```bash
setxkbmap -query
```

The system setting can be inspected from SSH with `localectl status` and `cat /etc/default/keyboard`. The active XFCE layout may differ.

## 7. Basic security

Keep the system updated, use strong credentials, back up your data and check which services listen on the network:

```bash
sudo ss -tulpn
systemctl --failed
sudo ufw status verbose
```

Keep AppArmor enabled unless you have a specific reason and understand the consequences. For Bash specific scripts, prefer a Bash shebang over changing `/bin/sh` globally. The 2025 guide disabled both; neither is required for the base setup. See [Chapter 5](cap-5.md) before making broader changes.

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

## 8. Optional security tools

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

Keep local console access and a working session. Test carefully from a separate client to avoid locking yourself out. To undo it, remove only the `sshd.local` file created above, restart fail2ban and inspect `sudo fail2ban-client status`. To stop fail2ban, use `sudo systemctl disable --now fail2ban`.

Remove any of these tools with `sudo apt remove` and the exact package names after reviewing the changes. Remove only configuration files you created and no longer need.

## 9. Optional power and hardware tools

```bash
sudo apt install lm-sensors
sensors
```

TLP can help with laptop power management. Check existing power management before installing it, and do not run two power managers:

```bash
sudo apt install tlp tlp-rdw
sudo systemctl enable --now tlp
```

CPU governor: check the active driver and governor before changing anything. The `conservative` governor may suit a mostly idle machine if the driver offers it.

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_available_governors
```

BIOS (X201): keep **Hyper-Threading** on, switch **Intel Turbo Boost** off if the machine overheats, set fan control to **Performance** if available.

Stress and fan tools (optional): `sudo apt install fancontrol stress s-tui`. Diagnostics, temperature checks and rollback guidance are in [Chapter 3](cap-3.md).

## 10. Next chapters

* [Chapter 2: development stack, databases, Python, Selenium](cap-2.md)
* [Forgejo: local Git server](forgejo.md)
* [Chapter 3: hardware checks and tests](cap-3.md)
* [Chapter 4: security audit](cap-4.md)
* [Chapter 5: server hardening](cap-5.md)
* [Why Ubuntu?](why-ubuntu.md)
* [Why Apache?](why-apache.md)
* [TODO and ideas](TODO.md)

The kernel settings in [`etc/`](etc/README.md) are untested. Do not apply them wholesale.

## License

See [LICENSE](LICENSE). The existing custom license and its placeholders still need review.

[Next: development stack](cap-2.md) | [Forgejo](forgejo.md) | [All chapters](#10-next-chapters)
