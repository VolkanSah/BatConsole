# Chapter 2: Development stack

Optional. Install only what you need. Package names and versions below are checked against Ubuntu 26.04 where possible, everything else needs testing on your machine. Keep a local console or a working SSH connection.

Ubuntu 26.04 ships PHP 8.5 and Python 3.14. Check real versions with `php -v`, `python3 --version` and `apt policy PACKAGE`. Below, `PHPVER` stands for your PHP major.minor version:

```bash
PHPVER=$(php -r 'echo PHP_MAJOR_VERSION.".".PHP_MINOR_VERSION;')
```

## Contents

1. [Git](#1-git)
2. [Apache and PHP](#2-apache-and-php)
3. [Databases](#3-databases)
4. [Web management tools](#4-web-management-tools)
5. [Python: uv, venv, AI](#5-python-uv-venv-ai)
6. [Selenium and WebDriver](#6-selenium-and-webdriver)
7. [Apache performance](#7-apache-performance)
8. [Optional: Tor hidden service](#8-optional-tor-hidden-service)
9. [More packages](#9-more-packages)
10. [Environment files](#10-environment-files)
11. [Useful links](#11-useful-links)

## 1. Git

```bash
sudo apt install git openssh-client rsync
git config --global user.name 'YOUR NAME'
git config --global user.email 'YOUR EMAIL'
```

Undo a value with `git config --global --unset user.name`. Never paste keys or tokens into documentation or issues. Optional history viewer: `sudo apt install gitk`.

A local Git server (GitHub alternative) is in [forgejo.md](forgejo.md).

## 2. Apache and PHP

```bash
sudo apt install apache2 php libapache2-mod-php
sudo apache2ctl configtest
systemctl status apache2 --no-pager
```

Apache listens on your network right after installation. Check `sudo ss -tulpn` and the firewall before you put project files in the document root.

Choose **one** PHP method, not both.

**A: Apache module (simple).** Installed by the commands above. Needs the prefork MPM, so no HTTP/2.

**B: PHP-FPM (needed for HTTP/2).**

```bash
sudo apt install php-fpm
sudo a2dismod "php$PHPVER" mpm_prefork
sudo a2enmod mpm_event proxy_fcgi setenvif
sudo a2enconf "php$PHPVER-fpm"
sudo apache2ctl configtest && sudo systemctl restart apache2
```

### PHP extensions

Add them when a project needs them:

```bash
sudo apt install php-mysql php-pgsql php-sqlite3 php-gd php-curl php-zip \
  php-xml php-mbstring php-intl php-bcmath php-bz2 php-xsl php-soap php-ldap \
  php-imagick php-apcu
```

Some old extensions (`imap`, `xmlrpc`) were removed from PHP core. If a package is missing, check `apt search php-NAME` before looking for a PPA. OPcache is part of PHP itself, no extra package needed.

Stop Apache when unused: `sudo systemctl disable --now apache2`. Restore with `sudo systemctl enable --now apache2`. Removing packages keeps config and project files, back up before deleting anything.

## 3. Databases

```bash
sudo apt install mariadb-server postgresql postgresql-contrib
systemctl status mariadb postgresql --no-pager
sudo ss -tulpn
```

Keep both on localhost. Create one database and one least privilege user per application.

### MariaDB

```bash
sudo mysql_secure_installation
```

### PostgreSQL

Local `postgres` login uses `peer` authentication by default and is fine as is. If you want a password for the admin role anyway:

```bash
sudo -u postgres psql
ALTER USER postgres PASSWORD 'your_strong_password';
\q
```

Config lives in `/etc/postgresql/<version>/main/`. Check with `ls /etc/postgresql/`. Recommended settings in `postgresql.conf`:

```conf
listen_addresses = 'localhost'
ssl = on
log_connections = on
log_disconnections = on
```

For password logins over TCP use `scram-sha-256` in `pg_hba.conf` (not `md5`). Do not change the administrator authentication just to make an application work. Reload with `sudo systemctl reload postgresql`; if the wrapper service is unclear, `pg_lsclusters` shows the real state.

Do not stop PostgreSQL while Forgejo uses it. Stop unused databases with `sudo systemctl disable --now mariadb` or `postgresql`. Removing a package is not deleting data, back up and verify before any purge.

## 4. Web management tools

| Tool | Install | Port |
|------|---------|------|
| Adminer | `sudo apt install adminer` | 80 via Apache |
| Jupyter | `uv add jupyter` in a project (see section 5) | 8888, localhost |

Adminer supports PostgreSQL and MariaDB. Do not drop `adminer.php` into the public web root. Restrict it to localhost or an SSH tunnel before putting real credentials in it. phpMyAdmin focuses on MariaDB/MySQL and needs the same care.

## 5. Python: uv, venv, AI

### uv

`uv` is a Python project manager (not UFW). Install it with an official method from the [uv documentation](https://docs.astral.sh/uv/getting-started/installation/) after reviewing it. This guide does not pipe an unreviewed script into a shell.

```bash
mkdir myproject && cd myproject
uv init
uv add requests
uv run python -c 'import requests; print(requests.__version__)'
```

`uv init` creates project metadata, `uv add` changes dependencies and the lockfile. Check with `git status`. Remove a dependency with `uv remove requests`, the environment by deleting the project's `.venv` after confirming the path.

### Plain venv

```bash
sudo apt install python3-venv python3-pip
python3 -m venv ~/ai-env
source ~/ai-env/bin/activate
```

### AI libraries

```bash
pip install numpy pandas scikit-learn matplotlib jupyter
pip install torch torchvision transformers datasets
```

Large downloads, check free disk space first. The X201 CPU has **no AVX**. Some prebuilt ML wheels assume newer instructions and crash with "illegal instruction". Check with `grep -c avx /proc/cpuinfo` (0 means none) and test small before building anything on top.

## 6. Selenium and WebDriver

Browser automation for tests and scraping, headless on a server or on the XFCE desktop. You need a browser ([README, section 5](README.md#5-install-a-browser)) and a driver (geckodriver for Firefox, chromedriver for Chromium).

```bash
mkdir selenium-test && cd selenium-test
uv init
uv add selenium
```

Selenium 4.6 and newer includes Selenium Manager. It downloads a matching driver when none is found and caches it in `~/.cache/selenium`. It needs internet access.

### Firefox, headless

```python
from selenium import webdriver
from selenium.webdriver.firefox.options import Options

options = Options()
options.add_argument("-headless")
driver = webdriver.Firefox(options=options)
try:
    driver.get("http://127.0.0.1")
    print(driver.title)
finally:
    driver.quit()
```

⚠️ **Snap Firefox pitfall.** The snap sees a different filesystem than a geckodriver from outside, so startup can hang or fail with a profile or marionette error. Pick one fix:

1. Use the driver that ships with the snap: `Service(executable_path="/snap/bin/geckodriver")` from `selenium.webdriver.firefox.service`.
2. Use Firefox from Mozilla's apt repository ([README, section 5](README.md#5-install-a-browser)) with a normal geckodriver.
3. Give geckodriver a profile directory both sides can reach, for example a non-hidden folder in `$HOME` via `--profile-root`.

Details: [geckodriver usage](https://firefox-source-docs.mozilla.org/testing/geckodriver/Usage.html).

### Chromium, headless

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument("--headless=new")
driver = webdriver.Chrome(options=options)
try:
    driver.get("http://127.0.0.1")
    print(driver.title)
finally:
    driver.quit()
```

With the Chromium snap, the matching driver is part of the snap. Look for it with `ls /snap/bin | grep -i driver` and pass its path via `Service(executable_path=...)` if Selenium Manager picks a mismatching one. Low `/dev/shm`: add `--disable-dev-shm-usage`.

### Without a headless flag

Run a normal browser window without a screen:

```bash
sudo apt install xvfb
xvfb-run -a uv run python test.py
```

### Selenium Grid

A standalone Selenium server needs Java (`sudo apt install default-jre-headless`) and the server jar from [selenium.dev](https://www.selenium.dev/downloads/). Bind it to localhost or a trusted network only, it executes browser commands for whoever can reach it.

### Local test targets

Point scripts at your own services: `http://127.0.0.1` (Apache) or `http://127.0.0.1:3000` (Forgejo). Test only systems you own or are allowed to test.

## 7. Apache performance

```bash
sudo a2enmod headers expires deflate http2 rewrite ssl
sudo apache2ctl configtest && sudo systemctl restart apache2
```

`http2` needs PHP-FPM with the event MPM (section 2, option B). Local PHP settings, for FPM in `/etc/php/PHPVER/fpm/conf.d/99-local.ini`, for the Apache module in `/etc/php/PHPVER/apache2/conf.d/99-local.ini`:

```ini
opcache.memory_consumption=128
opcache.max_accelerated_files=4000
```

Restart PHP-FPM (`sudo systemctl restart "php$PHPVER-fpm"`) or Apache afterwards. Measure before and after, see [Chapter 3](cap-3.md) and [why-apache.md](why-apache.md).

## 8. Optional: Tor hidden service

Think about your threat model first. A configuration check cannot prove the absence of leaks.

```bash
sudo apt install tor
sudo nano /etc/tor/torrc
```

```conf
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:80
```

```bash
sudo systemctl restart tor
sudo cat /var/lib/tor/hidden_service/hostname
```

⚠️ Never link a database to a hidden service without a specific design, strong authentication, encrypted transport and independent review. Remove: delete the two lines, restart tor, delete the directory only after backing up the key if you want to keep the address.

## 9. More packages

```bash
sudo apt install imagemagick ffmpeg ghostscript webp certbot \
  redis-server memcached php-redis php-memcached
```

Check with `sudo ss -tulpn` that Redis and memcached listen on localhost only.

## 10. Environment files

A `.env` file is a convention, not magic: the application must load it. Keep secrets out of Git and out of web served directories. Use a nonsecret `.env.example` for the names:

```text
DATABASE_HOST=127.0.0.1
DATABASE_NAME=example
```

Add `.env` to `.gitignore` before creating secrets. That does not remove files already tracked. If a secret was committed, rotate it and review the history and copies. Restrict permissions to the owning user. Back up a `.env` before changing it.

## 11. Useful links

* [Apache performance tuning](https://httpd.apache.org/docs/2.4/misc/perf-tuning.html)
* [PostgreSQL security](https://www.postgresql.org/docs/current/security.html)
* [Selenium documentation](https://www.selenium.dev/documentation/)
* [Tor Project support](https://support.torproject.org/)

[Back to README](README.md) | [Forgejo](forgejo.md) | [Chapter 3](cap-3.md)
