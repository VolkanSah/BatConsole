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
| Jupyter | `uv add jupyter` in a project, run `uv run jupyter lab` (section 5) | 8888, localhost |

Adminer supports PostgreSQL and MariaDB. Do not drop `adminer.php` into the public web root. Restrict it to localhost or an SSH tunnel before putting real credentials in it. phpMyAdmin focuses on MariaDB/MySQL and needs the same care.

## 5. Python: uv, venv, AI

Ubuntu 26.04 provides Python 3.14 as `python3`. `pip install` into the system Python is blocked on purpose ("externally managed environment") so apt and pip do not fight. Work in a project environment instead. `uv` makes that fast and simple.

### 5.1 What uv does

One tool for most of what you did with pip, venv, pipx and pyenv:

* creates a `.venv` per project and installs packages into it (fast, with a shared cache)
* records dependencies in `pyproject.toml` and exact versions in `uv.lock`
* downloads and switches Python versions
* installs command line tools in isolated environments

### 5.2 Install uv

`uv` is not in Ubuntu's apt repositories (24.04, 25.10, 26.04). Choose one method.

**A: pipx (recommended)**

```bash
sudo apt install pipx
pipx ensurepath
pipx install uv
```

Open a new shell, then check `uv --version`. Update with `pipx upgrade uv`, remove with `pipx uninstall uv`.

**B: Astral's standalone installer.** Download it, read it, then run it. No blind pipe into a shell.

```bash
curl -LsSf https://astral.sh/uv/install.sh -o uv-install.sh
less uv-install.sh
sh uv-install.sh
```

Update with `uv self update` (standalone installs only). Remove by deleting the `uv` and `uvx` binaries the installer reported.

Not recommended here: the `astral-uv` snap, see [README, section 5](README.md#5-install-a-browser).

Free disk space: `uv cache clean` empties uv's cache.

### 5.3 Daily use

| Command | What it does |
|---------|--------------|
| `uv init NAME` | New project with `pyproject.toml` and a starter script |
| `uv add PKG` | Add a dependency, update `uv.lock`, install into `.venv` |
| `uv add --dev PKG` | Add a dev only dependency (tests, linters) |
| `uv remove PKG` | Remove a dependency |
| `uv sync` | Make `.venv` match the lockfile (after a clone) |
| `uv run CMD` | Run in the project environment, no `activate` needed |
| `uv lock` | Refresh the lockfile |
| `uv pip install PKG` | pip compatible install into the active venv |
| `uv tool install ruff` | Install a CLI tool in its own environment |
| `uvx ruff check .` | Run a tool once without installing it |

```bash
uv init myproject
cd myproject
uv add requests
uv run python -c 'import requests; print(requests.__version__)'
```

Commit `pyproject.toml`, `uv.lock` and `.python-version`. Never commit `.venv`. Work on someone else's project:

```bash
git clone YOUR_REPOSITORY_URL
cd PROJECT
uv sync
uv run pytest
```

`uv init` and `uv add` change files, check with `git status`. Do not run them in an existing project before reading its configuration. Remove the environment by deleting the project's `.venv` after confirming the path.

### 5.4 Python versions

Python 3.14 is new, and a few libraries may lack prebuilt wheels for it. Pin an older version per project instead of changing the system:

```bash
uv python install 3.13
uv python pin 3.13
uv sync
```

`pin` writes `.python-version`. uv downloads prebuilt Python builds from the internet, so you need a connection.

### 5.5 Libraries for a dev server

Runtime libraries:

| Job | Packages |
|-----|----------|
| HTTP clients | `requests`, `httpx` |
| HTML and XML parsing | `beautifulsoup4`, `lxml` |
| Documents | `pypdf` (PDF), `python-docx` (Word), `openpyxl` (Excel) |
| Config and data files | `pyyaml`, `python-dotenv` (`json`, `csv`, `tomllib` are built in) |
| Validation | `pydantic` |
| Numbers and tables | `numpy`, `pandas`, `matplotlib` |
| PostgreSQL | `psycopg[binary]` |
| MariaDB | `pymysql` |
| Web apps | `fastapi` with `uvicorn`, or `flask` |
| Terminal output and CLIs | `rich`, `typer` |

Dev tools:

| Job | Packages |
|-----|----------|
| Tests | `pytest`, `pytest-cov` |
| Lint and format | `ruff` |
| Browser automation | `selenium`, see [section 6](#6-selenium-and-webdriver) |

Starter set:

```bash
uv add requests httpx beautifulsoup4 lxml pypdf python-docx openpyxl pyyaml python-dotenv pydantic numpy pandas
uv add --dev pytest pytest-cov ruff
```

Install only what the project uses. `psycopg[binary]` and the other wheels need no compiler. If something has to build from source, install `build-essential python3-dev` and the library's headers (for PostgreSQL `libpq-dev`).

Check the tools:

```bash
uv run pytest
uv run ruff check .
uv run ruff format .
```

A first test in `tests/test_basic.py`:

```python
def test_addition():
    assert 1 + 1 == 2
```

Parse a page from your own Apache:

```python
import requests
from bs4 import BeautifulSoup

html = requests.get("http://127.0.0.1", timeout=5).text
print(BeautifulSoup(html, "lxml").title.string)
```

Read a PDF:

```python
from pypdf import PdfReader

print(PdfReader("file.pdf").pages[0].extract_text())
```

### 5.6 Plain venv and AI libraries

Without uv:

```bash
sudo apt install python3-venv python3-pip
python3 -m venv ~/ai-env
source ~/ai-env/bin/activate
pip install numpy pandas scikit-learn matplotlib jupyter
pip install torch torchvision transformers datasets
```

With uv in a project: `uv add numpy pandas scikit-learn matplotlib jupyter`. Run Jupyter with `uv run jupyter lab`, it listens on localhost by default.

Large downloads, check free disk space first. The X201 CPU has **no AVX**. Some prebuilt ML wheels assume newer instructions and crash with "illegal instruction". Check with `grep -c avx /proc/cpuinfo` (0 means none) and test small before building anything on top.

## 6. Selenium and WebDriver

Browser automation for tests and scraping, headless on a server or on the XFCE desktop.

How it fits together: your script speaks the W3C WebDriver protocol to a driver (chromedriver for Chrome and Chromium, geckodriver for Firefox). The driver starts and steers the browser. Browser and driver versions must match.

Selenium 4.6 and newer includes Selenium Manager. When no matching driver is found, it downloads the driver, and when no browser is installed, it downloads one too (Chrome for Testing or Firefox). Everything is cached in `~/.cache/selenium`. It needs internet access. Delete the folder to reset it.

```bash
mkdir selenium-test && cd selenium-test
uv init
uv add selenium
uv add --dev pytest
```

### Chrome and Chromium, headless (recommended)

No browser install needed, Selenium Manager fetches Chrome for Testing and chromedriver. Save as `test_chrome.py`:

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

```bash
uv run python test_chrome.py
```

The first run is slow because of the download. If Chrome fails to start with a missing library message on a minimal server, install the library the message names. Low `/dev/shm`: add `--disable-dev-shm-usage`.

Using the Chromium snap instead: `sudo snap install chromium`. The matching driver is part of the snap, look for it with `ls /snap/bin | grep -i driver` and pass the path via `Service(executable_path=...)` from `selenium.webdriver.chrome.service` if Selenium Manager picks a mismatching one.

### pytest with Selenium

```python
import pytest
from selenium import webdriver
from selenium.webdriver.chrome.options import Options


@pytest.fixture
def driver():
    options = Options()
    options.add_argument("--headless=new")
    instance = webdriver.Chrome(options=options)
    yield instance
    instance.quit()


def test_title(driver):
    driver.get("http://127.0.0.1")
    assert driver.title
```

Run with `uv run pytest`.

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

1. Remove the snap and use Firefox from Mozilla's apt repository ([README, section 5](README.md#5-install-a-browser)) with a normal geckodriver. Cleanest.
2. Use the driver that ships with the snap: `Service(executable_path="/snap/bin/geckodriver")` from `selenium.webdriver.firefox.service`.
3. Give geckodriver a profile directory both sides can reach, for example a non-hidden folder in `$HOME` via `--profile-root`.

Details: [geckodriver usage](https://firefox-source-docs.mozilla.org/testing/geckodriver/Usage.html).

### Without a headless flag

Run a normal browser window without a screen:

```bash
sudo apt install xvfb
xvfb-run -a uv run python test_chrome.py
```

### Selenium Grid and remote driver

A standalone Selenium server needs Java (`sudo apt install default-jre-headless`) and the server jar from [selenium.dev](https://www.selenium.dev/downloads/). Scripts then connect with `webdriver.Remote(command_executor="http://127.0.0.1:4444", options=options)`. Bind the server to localhost or a trusted network only, it executes browser commands for whoever can reach it.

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
