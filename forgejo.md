# Forgejo: local Git server

Self hosted GitHub alternative. Runs headless, no desktop needed. Mirrors to GitHub or GitLab are optional.

Source of truth is the official [binary installation guide](https://forgejo.org/docs/latest/admin/installation/binary/). Pin a release and verify its GPG signature as described on the [download page](https://forgejo.org/download/). Not yet tested on the BatConsole.

## Install (summary of the official steps)

```bash
sudo apt install git git-lfs
sudo adduser --system --shell /bin/bash --gecos 'Git Version Control' \
  --group --disabled-password --home /home/git git

sudo cp forgejo-x.y.z-linux-amd64 /usr/local/bin/forgejo
sudo chmod 755 /usr/local/bin/forgejo

sudo mkdir /var/lib/forgejo
sudo chown git:git /var/lib/forgejo && sudo chmod 750 /var/lib/forgejo
sudo mkdir /etc/forgejo
sudo chown root:git /etc/forgejo && sudo chmod 770 /etc/forgejo

sudo wget -O /etc/systemd/system/forgejo.service \
  https://codeberg.org/forgejo/forgejo/raw/branch/forgejo/contrib/systemd/forgejo.service
sudo systemctl daemon-reload
sudo systemctl enable --now forgejo.service
```

Open `http://localhost:3000/` and finish the setup page. SQLite is enough for a small setup. For PostgreSQL create a dedicated database and user ([chapter 2](cap-2.md#3-databases)) and uncomment the matching `Wants=` and `After=` lines in the unit file. Create the admin account, then lock the config:

```bash
sudo chmod 750 /etc/forgejo && sudo chmod 640 /etc/forgejo/app.ini
```

Debug: `sudo journalctl -n 100 --unit forgejo.service`

## Portable server

* Port 3000 listens on all interfaces by default. `HTTP_ADDR = 127.0.0.1` in the `[server]` section of `app.ini` keeps it local.
* Git over SSH uses the `git` user and needs an SSH server.
* Check `sudo ss -tulpn` and the firewall afterwards.
* Decide which interfaces expose Forgejo and SSH before you join a customer network or the internet.

## Backup

A Git mirror is not a backup: database, configuration, attachments and LFS data matter too. Use `forgejo dump` (see the official docs), encrypt backups that contain customer data and test a restore.

## Mirroring

Push mirrors to GitHub or GitLab are set per repository in Forgejo. A push can trigger their CI workflows.

[Back to README](README.md) | [Chapter 2](cap-2.md) | [Chapter 5](cap-5.md)
