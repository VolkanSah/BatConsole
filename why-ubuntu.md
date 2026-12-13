# Why Ubuntu Server?

Ubuntu Server 26.04 LTS is the reference system for BatConsole because we can install, test and document one concrete platform. Standard support runs until April 2031. The server installer works without the full desktop, a small desktop can be added later ([README, section 4](README.md#4-install-the-optional-desktop)). The Ubuntu desktop is the wrong tool for old hardware: 6 GB RAM and 25 GB disk recommended, Server starts at 1.5 GB RAM and 4 GB disk.

Debian is a valid alternative. Since Debian 12 the official installation media include distributable nonfree firmware. Package versions, defaults, paths and service behavior differ, so do not assume every Ubuntu command works unchanged on Debian.

## What matters on an old laptop

| Topic | Ubuntu Server | Note |
|-------|---------------|------|
| WiFi firmware | `linux-firmware` included | Check your card, support varies |
| Security | AppArmor enabled by default | Keep it on, see [Chapter 5](cap-5.md) |
| SSD trim | `fstrim.timer` | Check `systemctl status fstrim.timer` |
| Power | TLP and thermald are optional | Check before installing, one manager only |
| Snap | Default for Firefox and Chromium | Not recommended on old hardware: slow start, extra RAM and disk. Remove it, see [README, section 5](README.md#5-install-a-browser) |
| Suspend | Depends on kernel and firmware | Test on your machine |

Check what actually runs on yours:

```bash
systemctl status fstrim.timer --no-pager
sudo aa-status
systemctl status thermald --no-pager
sudo tlp-stat -s
```

The last two commands only work if those packages are installed.

## Mesa PPAs

Third party graphics repositories are not needed for the base setup, and a server without a desktop has no use for them. If you really need one, treat it as an extra risk and note it in your setup log.

## Results

Our documented results apply to the tested hardware and installation, not every ThinkPad or Linux distribution. Versions and test results are recorded as the project develops.

Further reading: [TLP](https://linrunner.de/tlp/), [ThinkWiki X201](https://www.thinkwiki.org/wiki/Category:X201), [Ubuntu certified hardware](https://ubuntu.com/certified).

[Back to README](README.md) | [Why Apache](why-apache.md)
