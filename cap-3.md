# Hardware checks and benchmarks

These checks are optional. Start with observation, not tuning. Record the hardware, software version and test conditions with every result. Some commands require packages or permissions not present on a minimal server.

## Inventory

```bash
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
ip -br link
systemd-analyze
systemctl --failed
```

Logical CPUs are not necessarily physical cores. Do not share disk identifiers or network addresses without checking whether they are sensitive.

## Temperatures and SSD health

```bash
sudo apt install lm-sensors smartmontools
sensors
lsblk -d -o NAME,SIZE,MODEL
```

After identifying the correct disk, inspect it with `sudo smartctl -a /dev/DEVICE`. Some USB adapters do not pass SMART data through. Interpret vendor specific attributes carefully. `sudo sensors-detect` is interactive and should be used only after reading its prompts. Remove packages you added with `sudo apt remove lm-sensors smartmontools`; inspect the removal list first.

## CPU and power

Check the available scaling information:

```bash
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_driver
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_available_governors
```

Some files may not exist on every driver. `conservative` may suit a mostly idle machine, but is not available or ideal everywhere. On Intel systems, `powersave` can have driver specific behavior and does not necessarily mean a fixed low frequency. Measure idle, latency, thermals and actual workload before changing a governor. Avoid competing power managers. This guide does not yet prescribe a persistent governor change.

A simple CPU workload is `openssl speed sha256`. It generates heat and is not a complete system benchmark. Watch temperatures and stop if cooling is inadequate.

## Storage measurement

A `dd` write followed by a read may measure RAM cache instead of SSD speed. Do not present cached results as disk throughput. Use a dedicated benchmarking tool and a temporary file on the target filesystem, document cache behavior, sync settings, free space and cleanup, and never benchmark a raw device containing data. We will add a tested recipe after measuring on the BatConsole.

## Reversal

Read only checks make no persistent system changes. Remove optional packages when no longer needed. If you change power settings manually, first record the existing settings and their owner so they can be restored; changes can otherwise conflict with TLP or another service.
