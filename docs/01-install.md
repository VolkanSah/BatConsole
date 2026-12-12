# 1. Install, WiFi, updates

## Install

1. Back up data. The installer can wipe the disk.
2. Download [Ubuntu Server 26.04 LTS](https://ubuntu.com/download/server), verify the checksum, write it to USB.
3. Boot USB (ThinkPad: **F12**). Use the text installer.
4. Pick the right disk, review the summary. Consider disk encryption for a portable box.
5. Create a user. Select OpenSSH server only if you want remote access.
6. Reboot, remove USB.

Missing WiFi firmware: use Ethernet, USB tethering, or transfer packages from another machine.

## WiFi

```bash
ip -br link
command -v nmcli || true
```

**NetworkManager** (if installed and managing the interface):

```bash
nmcli device wifi list
nmcli --ask device wifi connect 'SSID' ifname wlp3s0
```

**Netplan** (default on a fresh server). Check existing config first, it may contain passwords:

```bash
ls -l /etc/netplan/
sudo netplan get
```

New file `/etc/netplan/90-wifi.yaml` (don't redefine an interface configured elsewhere):

```yaml
network:
  version: 2
  wifis:
    wlp3s0:
      dhcp4: true
      access-points:
        "SSID":
          password: "PASSWORD"
```

```bash
sudo chmod 600 /etc/netplan/90-wifi.yaml
sudo netplan try
```

Undo: delete the file, `sudo netplan try`.

Test:

```bash
ip route
ping -c 3 1.1.1.1
getent hosts ubuntu.com
```

Old WiFi cards may need a 2.4 GHz hotspot.

## Updates and base tools

```bash
sudo apt update && sudo apt upgrade
sudo apt install git rsync htop ncdu curl wget unzip
```

Next: [Optional desktop](02-desktop.md)
