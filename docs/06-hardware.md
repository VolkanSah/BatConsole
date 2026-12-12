# 6. Hardware checks (optional)

Observe first, tune later. Note hardware, OS version and conditions with every result.

## Inventory

```bash
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ip -br link
systemd-analyze
```

## Temperatures, disk health

```bash
sudo apt install lm-sensors smartmontools
sensors
sudo smartctl -a /dev/sda
```

Check the disk name with `lsblk` first. `sensors-detect` is interactive; read its prompts.

## ThinkPad fan / thermal

```bash
cat /proc/acpi/ibm/fan
sudo dmesg | grep -i -E 'thermal|throttl'
```

## CPU governor and power

```bash
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

Check what is active before changing anything. No second power manager next to TLP. `sudo apt install tlp` is optional.

## Quick CPU load

```bash
openssl speed sha256
```

Generates heat; watch `sensors`. Not a full benchmark.

## Disk speed

`dd` from `/dev/zero` mostly measures RAM cache. Use a real tool (e.g. `fio`) on a temp file, never on a raw device with data. No tested recipe yet.

BIOS (X201): Hyper-Threading on; disable Turbo Boost only if it overheats.
