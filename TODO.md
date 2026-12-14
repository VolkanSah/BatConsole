# TODO and ideas

Open items, not promises.

## To test (or - [x] checked/tested)

- [x] * Chapter 2: LAMP and the Python environment on a fresh install. 
- [x] * Graphics memory on the X201: the system shows about 7 GB RAM plus about 1.5 GB for the Intel HD graphics, factory default is 128 MB. Measure again.
* Which other sections of chapter 1 are verified on 26.04, then replace the warnings with a tested note.

## Desktop (GUI, audio, dev)

- [x] * Audio: driver check and a small audio UI, to be chosen.
* A small, stable graphical installer for `.deb` packages and programs, to be chosen.
* XFCE prints `error opening dir /usr/share/xfce4/backdrops`. Find out which package provides the folder (installed with `--no-install-recommends`).
* Trash is missing in the GUI session. Likely cause: `gvfs` is not installed. Test `sudo apt install gvfs`.
* opencode: CLI or full app. Test the CLI first.

## Security

* `etc/sysctl.conf`: keep checking entries for VPN and Tor use, see `etc/README.md`.
* SSH without keys on a dev server: options A, B and C are in chapter 5. Decide which one becomes the default advice.

## New features

* `check.sh`: read only report of version, RAM, boot time, services and open ports, to fill the status table from real runs.
* Backup chapter: config, `packages.txt`, databases, Forgejo, restore test.
* Autoinstall: unattended Ubuntu Server install from a YAML file on the USB stick.
* Disposable Linux container per click with a chosen stack (LAMP, Python, ...). Podman is available in apt without snap.
