# BatConsole

A practical guide to giving old computers a useful second life. Start with Ubuntu Server, add a desktop only when you want one, and choose the services that fit your work.

The reference machine is a ThinkPad X201 with 8 GB RAM and an SSD. Other computers can follow the same guide, but firmware, network devices, graphics and performance vary. Ubuntu Server 26.04 LTS amd64 is the target. Check whether your processor supports 64 bit before installing.

This is a guide, not an automatic installer. Read each command and replace example values before running it. Sections labelled optional are not required for the base system. A rollback is included wherever we change persistent configuration.

**Status:** This edition is being prepared for hands on testing. Commands and packages must be verified on the target installation before the guide is advertised as tested. A successful result on one machine does not guarantee the same result on another.

If this project helps you, a GitHub star is appreciated. ⭐

## Contents

1. [Prepare the machine](#1-prepare-the-machine)
2. [Install Ubuntu Server](#2-install-ubuntu-server)
3. [Connect to WiFi](#3-connect-to-wifi)
4. [Update and install basic tools](#4-update-and-install-basic-tools)
5. [Basic security](#5-basic-security)
6. [Optional desktop](#6-optional-desktop)
7. [Next chapters](#7-next-chapters)

## 1. Prepare the machine

Back up anything you want to keep before partitioning. Test that the backup can be read on another device. Installation can erase the selected disk.

Download the Ubuntu Server 26.04 LTS amd64 image from [Ubuntu](https://ubuntu.com/download/server). Verify the download using Ubuntu's published checksums and signature, then write it to a USB drive with your preferred imaging tool. Boot the target device from USB, commonly using F12 on a ThinkPad.

A wired connection makes installation easier but is not mandatory. You can install from the USB image without internet if the installer accepts your hardware. Updates and extra packages require a working network and a reachable Ubuntu package mirror. Firmware missing from the image may prevent WiFi from working until you obtain it separately.

## 2. Install Ubuntu Server

1. Choose language and keyboard layout.
2. Configure networking if the installer detects an interface. If WiFi is available, select your home network or your phone hotspot. Otherwise continue without networking if the installer allows it and use the next section afterward.
3. Choose storage carefully. Review the disk and partition summary before confirming destructive changes.
4. For a portable device containing private or customer data, consider disk encryption in the storage setup. Record the recovery information safely and test your unlock procedure. Encryption does not replace backups and does not protect an already unlocked system.
5. Create your normal user. Install OpenSSH Server when offered if you intend to connect remotely. It may require a network connection depending on the installation media and available packages.
6. Finish installation, remove the USB drive when asked and reboot.

If OpenSSH was not installed, install it after networking works:

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl status ssh
```

To remove it later, first ensure you have local console access:

```bash
sudo apt remove openssh-server
```

## 3. Connect to WiFi

A home router and a phone hotspot are both WiFi access points. Use either network's name and password in one of the methods below. On a phone, enable the hotspot first. Older WiFi cards may only support 2.4 GHz and may not support WPA3. If necessary, select 2.4 GHz and a compatible security mode on the phone, if available. Change the phone back afterward if you adjusted it.

Find the interface and check what manages it:

```bash
ip -br link
command -v nmcli || true
sudo netplan status
```

Your interface might be named `wlp3s0`, not the name in the examples. Do not paste WiFi passwords or secret configuration into public issues.

### Method A: NetworkManager, if already installed

Use this method if `nmcli` is present and NetworkManager manages your WiFi interface. A fresh server installation may not have it, so use Method B or temporary Ethernet if necessary.

```bash
nmcli device status
nmcli device wifi list
nmcli --ask device wifi connect 'YOUR_NETWORK_NAME' ifname YOUR_WIFI_INTERFACE
```

The interactive prompt avoids placing the password in your shell history. Verify:

```bash
nmcli device status
ip route
ping -c 3 1.1.1.1
getent hosts ubuntu.com
```

To disconnect or remove a saved connection later, inspect the actual connection name first:

```bash
nmcli connection show
nmcli connection down 'YOUR_CONNECTION_NAME'
# To forget the saved connection as well:
nmcli connection delete 'YOUR_CONNECTION_NAME'
```

### Method B: Netplan on a server without NetworkManager

Use this when the server already has Netplan and `systemd-networkd`, and the WiFi device and its firmware are available. Check existing files before changing anything:

```bash
ls -l /etc/netplan/
sudo netplan get
systemctl status systemd-networkd --no-pager
```

Do not publish the output of `netplan get`: it can contain passwords. Netplan combines its YAML files. Check for existing definitions of the same interface and avoid conflicting configurations. Back up any existing file before modifying it. If a file is generated by cloud init, understand its owner before changing it.

If no existing file configures your WiFi interface, create a separate file:

```bash
sudo nano /etc/netplan/90-batconsole-wifi.yaml
```

Replace the interface, network name and password. Keep the indentation. This example assumes the values do not contain characters needing extra YAML escaping:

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

Protect the file and test the change:

```bash
sudo chmod 600 /etc/netplan/90-batconsole-wifi.yaml
sudo netplan try
```

Confirm within the displayed timeout only after checking connectivity. The password is stored on disk in this root readable file. `netplan try` attempts rollback if not confirmed, but is not a substitute for console access or a backup. Test with `ip route`, `ping -c 3 1.1.1.1` and `getent hosts ubuntu.com`.

To undo this new file, preferably at the local console:

```bash
sudo rm /etc/netplan/90-batconsole-wifi.yaml
sudo netplan try
```

If you modified an existing file instead, restore your backup and run `sudo netplan try`. Do not remove files that were already present. If WiFi firmware or a required backend package is missing and there is no internet, use Ethernet, phone USB tethering if supported, or download the needed packages and dependencies on another computer. Do not assume every phone or adapter works offline.

## 4. Update and install basic tools

Once connected:

```bash
sudo apt update
sudo apt upgrade
sudo apt install git openssh-client rsync htop ncdu curl wget unzip
```

`htop` shows processes, `ncdu` helps inspect disk usage, and `rsync` copies files. Review package prompts. After a kernel or security update, reboot when appropriate:

```bash
sudo reboot
```

To remove optional tools later, use `sudo apt remove` followed by the exact package names. Review any proposed removals; do not blindly run `autoremove` on a system you rely on. Removing `openssh-client` removes the SSH client, not the server.

## 5. Basic security

Security depends on how the machine is used. Start with updates, good passwords, backups, encrypted storage where needed, and services that listen only where intended. Keep AppArmor enabled. Optional scanners are not a substitute for patching and backups.

Inspect the system:

```bash
sudo aa-status
sudo ss -tulpn
systemctl --failed
sudo ufw status verbose
```

Do not post the full output publicly without reviewing it for sensitive information. A listening service is not automatically exposed to the internet; its bind address, firewall and network all matter.

### Optional: UFW firewall

⚠️ Firewall changes can disconnect SSH. Keep local console access and an existing SSH session open. First identify the actual SSH port with `sudo ss -tlnp`. The following example assumes TCP port 22.

```bash
sudo apt install ufw
sudo ufw status verbose
sudo ufw allow 22/tcp comment 'SSH'
sudo ufw enable
sudo ufw status numbered
```

Open a **second** SSH session and confirm it works before closing the first. This example permits SSH from any network that can reach the machine; later restrict access to trusted sources where practical. Do not open database or web administration ports by default.

To disable the firewall if necessary, use the local console or a still working SSH session:

```bash
sudo ufw disable
```

This leaves the rules stored but stops UFW filtering. To remove the example rule, inspect `sudo ufw status numbered`, then use the corresponding `sudo ufw delete NUMBER`. Recheck the list before each deletion because rule numbers change. See [firewall and environment management](cap-5.md) before adding more rules.

### Optional: SSH keys

On the **client computer**, create a key if you do not already have one, then copy the public key to the ThinkPad:

```bash
ssh-keygen -t ed25519
ssh-copy-id USER@THINKPAD_IP
```

Use the real username and IP. Protect the private key with a passphrase. Test a new connection in a second terminal. This does not disable password login. If you later disable password authentication, validate the effective SSH configuration and test access before closing your working session. Keep local recovery access.

To revoke the key later, remove its matching public key line from `~/.ssh/authorized_keys` on the ThinkPad. Keep another working authentication method available.

## 6. Optional desktop

This is the setup chosen for our test machine: XFCE starts manually, without a display manager. Install it after networking and updates work:

```bash
sudo apt install --no-install-recommends \
  xorg xinit xfce4 xfce4-terminal thunar mousepad \
  network-manager network-manager-gnome policykit-1-gnome
```

NetworkManager installation does not automatically transfer existing Netplan interfaces to its control. Do not switch network backends blindly over SSH. The graphical applet manages only interfaces NetworkManager controls. Verify WiFi and Ethernet separately before documenting this as working on your machine.

As your normal user, check whether an X session file already exists:

```bash
ls -la ~/.xinitrc
```

If it does not exist, create it:

```bash
printf '%s\n' 'exec startxfce4' > ~/.xinitrc
```

If it already exists, inspect and back it up before editing. Log in on the ThinkPad's local text console and run:

```bash
startx
```

Log out of XFCE to return to the console. If X cannot start, inspect the error and Xorg log rather than granting broad privileges blindly. Hardware, Xorg permissions and package availability need testing on the target system.

To undo the session file, remove it only if you created it for this guide: `rm ~/.xinitrc`. Otherwise restore your backup. To remove desktop packages, inspect the proposed removal first. Do not remove NetworkManager while it is your only working network backend.

## 7. Next chapters

* [Development stack, databases, Forgejo and Python environments](cap-2.md)
* [Hardware checks and practical benchmarks](cap-3.md)
* [Security audit checklist](cap-4.md)
* [Firewall, environment files and security management](cap-5.md)
* [Why Ubuntu?](why-ubuntu.md)
* [Why Apache?](why-apache.md)
* [Existing kernel settings for review](etc/sysctl.conf)

The existing sysctl file is a historical reference, not a recommended configuration to apply wholesale.

## License

See [LICENSE](LICENSE). The current custom license contains placeholders and references to files that need review before reuse. This guide is not a security guarantee.
