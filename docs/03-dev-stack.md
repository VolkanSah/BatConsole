# 3. Dev stack (optional)

Check real versions on your machine: `apt policy PACKAGE`, `php -v`, `python3 --version`. Ubuntu 26.04 ships PHP 8.5 and Python 3.14.

## Git

```bash
git config --global user.name 'YOUR NAME'
git config --global user.email 'YOUR EMAIL'
```

Never paste keys or tokens into docs or issues.

## Apache + PHP

```bash
sudo apt install apache2 php libapache2-mod-php
sudo apache2ctl configtest
sudo ss -tulpn
```

Apache listens on the LAN right after install. Add extensions (`php-mysql`, `php-pgsql`, ...) only when a project needs them. Module **or** PHP-FPM, not both.

Stop when unused:

```bash
sudo systemctl disable --now apache2
```

## Databases

```bash
sudo apt install mariadb-server postgresql
sudo ss -tulpn
```

- Keep them on localhost.
- One database and one least-privilege user per app.
- Don't change PostgreSQL admin auth to "make an app work".
- Don't stop PostgreSQL if Forgejo uses it.

Stop unused ones: `sudo systemctl disable --now mariadb` / `postgresql`.

## Adminer

`sudo apt install adminer` exists. Restrict it to localhost or an SSH tunnel before putting real credentials into it. No tested recipe yet.

## Python with uv

Install `uv` from the [official docs](https://docs.astral.sh/uv/getting-started/installation/) (read before running; no unreviewed `curl | sh`).

```bash
mkdir myproject && cd myproject
uv init
uv add requests
uv run python -c 'import requests; print(requests.__version__)'
```

Remove a dependency: `uv remove requests`. Remove the env: delete the project's `.venv`.

## .env files

Not magic, the app must load them. Keep out of Git and out of the web root. Commit only `.env.example`. A committed secret stays in history: rotate it.

Next: [Forgejo](04-forgejo.md)
