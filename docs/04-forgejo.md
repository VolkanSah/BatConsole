# 4. Forgejo: local Git server

Self-hosted GitHub alternative. Runs headless, no desktop needed. Mirror to GitHub/GitLab optional.

Source of truth: the official [binary install guide](https://forgejo.org/docs/latest/admin/installation/binary/). Pin a release, verify its GPG signature (see the [download page](https://forgejo.org/download/)). Not yet tested on the BatConsole.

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

Open `http://localhost:3000/`, finish the setup page (SQLite is fine for a small setup; PostgreSQL optional, uncomment its `Wants=`/`After=` in the unit file), create the admin account. Then lock the config:

```bash
sudo chmod 750 /etc/forgejo && sudo chmod 640 /etc/forgejo/app.ini
```

Debug: `sudo journalctl -n 100 --unit forgejo.service`

## Portable box

- Default port is 3000 on all interfaces. Decide which networks may reach it; `HTTP_ADDR = 127.0.0.1` in `[server]` of `app.ini` keeps it local.
- Git over SSH uses the `git` user and needs an SSH server.
- Check `sudo ss -tulpn` and the firewall after install.

## Backup

A Git mirror is not a backup: database, config, attachments and LFS data matter too. Use `forgejo dump` (see the official docs), store backups encrypted, test a restore.

## Mirroring

Push mirrors to GitHub/GitLab are set per repository in Forgejo. A push can trigger their CI.

Next: [Security](05-security.md)
