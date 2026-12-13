# Chapter 3: Hardware checks and tests

Optional. Observe first, tune later. Write down hardware, software version and test conditions with every result. Most checks need no installation, a few need a package. Read only checks change nothing.

## Contents

* [Inventory](#inventory)
* [CPU](#cpu)
* [Power and frequency](#power-and-frequency)
* [Thermals and fan](#thermals-and-fan)
* [Memory](#memory)
* [Disk](#disk)
* [Network](#network)
* [Boot analysis](#boot-analysis)
* [Other hardware](#other-hardware)
* [Tor configuration check](#tor-configuration-check)

## Inventory

```bash
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ip -br link
systemctl --failed
```

Logical CPUs are not physical cores. Check disk identifiers and network addresses for sensitive data before sharing output.

## CPU

```bash
openssl speed sha256
time openssl dgst -sha256 /bin/bash
```

The first command generates heat and is not a complete benchmark. Watch the temperature (see below) and stop if cooling is inadequate. Reference value from our X201 (2025, Ubuntu 24.04, OpenSSL 3.0.13): about 214 MB/s for 16 KB blocks.

## Power and frequency

```bash
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_driver
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_available_governors
watch -n 1 "grep MHz /proc/cpuinfo"
```

Some files do not exist on every driver. `powersave` on Intel drivers is not a fixed low frequency. Measure idle, latency, thermals and the real workload before changing a governor, and avoid competing power managers (TLP, cpufrequtils). Record the old setting and its owner so you can restore it.

## Thermals and fan

```bash
sudo apt install lm-sensors
sensors
watch -n 2 cat /sys/class/thermal/thermal_zone*/temp
cat /proc/acpi/ibm/fan
sudo dmesg | grep -i -E 'thermal|throttl'
```

Thermal values are in millidegrees (60000 is 60 °C). `/proc/acpi/ibm/fan` exists on ThinkPads. `sudo sensors-detect` is interactive, read the prompts first.

Stress test (optional, watch temperatures):

```bash
sudo apt install stress s-tui
s-tui
```

## Memory

```bash
grep MemTotal /proc/meminfo
free -m
cat /proc/loadavg
sudo apt install stress-ng
stress-ng --vm 1 --vm-bytes 75% --timeout 30s
```

Keep an eye on swap and the OOM killer (`sudo dmesg | grep -i oom`) during the stress test.

## Disk

SSD health:

```bash
sudo apt install smartmontools
lsblk -d -o NAME,SIZE,MODEL
sudo smartctl -a /dev/sda
```

Use the right device name. Some USB adapters do not pass SMART data. Read vendor specific attributes carefully.

Speed: a plain `dd` from `/dev/zero` mostly measures RAM cache. If you use it anyway, force the data to disk and clean up:

```bash
dd if=/dev/zero of=~/testfile bs=1M count=512 conv=fdatasync status=progress
rm ~/testfile
```

Never benchmark a raw device that holds data. For serious numbers use a dedicated tool such as `fio` on a temporary file and document the settings.

Latency and filesystem:

```bash
dd if=/dev/urandom of=~/random_test bs=4K count=10000 oflag=direct
time sync
rm ~/random_test
df -i
findmnt -t ext4
systemctl status fstrim.timer --no-pager
```

## Network

```bash
ping -c 5 check.torproject.org
dig check.torproject.org @127.0.0.1
```

`dig` needs `sudo apt install dnsutils` and a local resolver, otherwise omit `@127.0.0.1`.

## Boot analysis

```bash
systemd-analyze
systemd-analyze blame
```

## Other hardware

```bash
lsusb -t
lspci | grep -i vga
cat /sys/class/backlight/*/max_brightness
cat /proc/asound/cards
amixer sget Master
grep -A5 -i -E 'keyboard|mouse|track' /proc/bus/input/devices
xinput list | grep -i track
```

`xinput` and `amixer` need the desktop session or extra packages (`xinput`, `alsa-utils`). The X201 TrackPoint shows up as "TPPS/2 IBM TrackPoint".

## Tor configuration check

Only if you run Tor ([chapter 2](cap-2.md#8-optional-tor-hidden-service)). Verifies the configuration without starting a new instance:

```bash
sudo -u debian-tor /usr/sbin/tor -f /etc/tor/torrc --verify-config
```

[Back to README](README.md) | [Chapter 2](cap-2.md) | [Chapter 4](cap-4.md)
