# Development, Git and services

This chapter is optional. Install only what you need. Verify package names and service behavior on Ubuntu 26.04 before treating the examples as tested. Keep a local console or a working SSH connection available.

## Git basics

```bash
sudo apt install git openssh-client rsync
 git --version
```

Set your own identity:

```bash
git config --global user.name 'YOUR NAME'
git config --global user.email 'YOUR EMAIL'
```

Undo a value with `git config --global --unset user.name` or the corresponding `user.email` key. Clone your repository with `git clone YOUR_REPOSITORY_URL`. Never paste private keys or tokens into documentation or issues.

Optional graphical history viewer:

```bash
sudo apt install gitk
```

Remove with `sudo apt remove gitk`.

## Apache and PHP

Install a small starting point. Add PHP extensions only when your projects need them:

```bash
sudo apt install apache2 php libapache2-mod-php php-mysql php-pgsql
sudo apache2ctl configtest
systemctl status apache2 --no-pager
```

This example uses the Apache PHP module, not PHP FPM. Choose one approach deliberately. PHP 8.5 is the Ubuntu 26.04 default; check `php -v` on the actual machine. Apache installation may start a server reachable on your local network. Check `sudo ss -tulpn` and your firewall before storing project files in its document root.

Stop and prevent automatic startup when the server is not needed:

```bash
sudo systemctl disable --now apache2
```

Restore with `sudo systemctl enable --now apache2`. To uninstall, use `sudo apt remove` with the packages you chose and inspect the proposed changes. Configuration and project files may remain. Do not delete them without a backup.

## MariaDB and PostgreSQL

```bash
sudo apt install mariadb-server postgresql postgresql-contrib
systemctl status mariadb postgresql --no-pager
sudo ss -tulpn
```

Ubuntu 26.04 ships PostgreSQL 18 and MariaDB 11.8. Check the installed versions and bind addresses instead of assuming them. Keep databases local by default. Create a separate database and a least privilege user for each application. Do not change the PostgreSQL administrator authentication merely to make an application work.

If the databases are not needed all the time, stop and disable the relevant service. Do not stop PostgreSQL while Forgejo depends on it.

```bash
sudo systemctl disable --now mariadb
sudo systemctl disable --now postgresql
```

Restore each with `sudo systemctl enable --now SERVICE`. For PostgreSQL, inspect the actual cluster state with `pg_lsclusters` if the wrapper service status is unclear. Removing packages is not the same as deleting database data; back up and verify before any purge.

## Adminer or phpMyAdmin

Adminer supports PostgreSQL and MariaDB. phpMyAdmin focuses on MySQL and MariaDB. Ubuntu 26.04 offers an `adminer` package. Before installation, decide how to restrict the web interface. A database bound to localhost is not enough if a publicly accessible web application can connect to it. Start with local only access or an authenticated, encrypted tunnel. Configure and test access restrictions before putting real credentials in the tool. This guide does not yet provide a tested deployment recipe.

## Forgejo: planned recipe

Forgejo is the primary Git service in this project. The intended setup is a dedicated service account, a dedicated PostgreSQL database and user, local backups, and optional mirrors to GitHub and GitLab. The web service can run while the desktop is closed.

Do not deploy a guessed recipe. We will pin an official Forgejo release, verify its download and compatibility, configure the service and test installation, updates, restoration and removal on the actual machine. Mirroring Git objects is not a complete Forgejo backup: the database, configuration, attachments, LFS objects and other data also matter. Pushing to GitHub or GitLab can trigger their CI workflows unless configured otherwise.

A portable server changes networks. Decide which interfaces expose Forgejo and SSH, and use appropriate authentication and encryption before exposing them to a customer network or the internet. Backups must also be encrypted when they contain customer data.

## Python environments with uv

`uv` is a Python package and project manager. It is not UFW. It can manage project environments without installing project libraries into the system Python. Install it using an official method from the [uv documentation](https://docs.astral.sh/uv/getting-started/installation/) after reviewing it; this guide does not pipe an unreviewed remote script into a shell. Check `uv --version` afterward.

Example in a new project directory:

```bash
mkdir myproject
cd myproject
uv init
uv add requests
uv run python -c 'import requests; print(requests.__version__)'
```

`uv init` creates project metadata. `uv add` modifies project dependencies and creates or updates a lockfile and environment. Inspect changes with `git status`. Do not run this in an existing project before reading its configuration.

To remove the example dependency:

```bash
uv remove requests
```

To remove the local environment, close programs using it and delete the project's `.venv` directory only after confirming the path. Back up or remove the project directory only when you no longer need it. Uninstall uv using the method corresponding to how it was installed. Do not delete an entire cache or project tree without reviewing it.

## Environment files

A `.env` file is a common convention, not magic: an application or library must explicitly load it. Keep secrets out of Git and out of web served directories. Use a nonsecret `.env.example` to document required names.

```text
# .env.example: no real passwords here
DATABASE_HOST=127.0.0.1
DATABASE_NAME=example
```

Add `.env` to the project's `.gitignore` before creating secrets. This does not remove files already tracked or secrets already committed. If a secret has been committed, rotate it and review the repository history and copies. Restrict file permissions and access to the owning user as appropriate. Removing a `.env` file can break the application, so back it up securely before changing it.
