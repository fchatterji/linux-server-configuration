# Linux server configuration

Write-up of how a Linux virtual machine was updated, secured and set up to host the
backend of the [item-catalog](https://github.com/fchatterji/item-catalog) web application
(Udacity Full Stack Nanodegree project, 2016).

## Status

Archived / historical. The server was a temporary AWS instance that no longer exists, so there
is nothing to run. The steps below are kept as originally written; several are outdated (Python 2,
old Ubuntu and Django releases) and are marked with a **Note (2026)** giving the modern equivalent.

## Quick start

There is nothing to install or run: this repo is documentation only. To check the Markdown locally
(PowerShell, needs Node.js):

```powershell
npx.cmd --yes markdownlint-cli2 "**/*.md"
```

## Usage

Read the sections below as a record of the original setup, or as a checklist for hardening a small
web server today (follow the notes, not the 2016 package names).

### Description

This readme details the setup process for the webserver. The backend of the item_catalog web
application was served from a temporary AWS EC2 instance.

The webserver was installed on a Linux distribution (Ubuntu), on a virtual machine.

### Project access

| Item | Value |
| ---- | ----- |
| IP address | *Removed: the instance no longer exists.* |
| SSH port | `2200` |
| Web application URL | *Removed: the instance no longer exists.* |

### Installed packages

| Package name | Description |
| -----------: | :---------- |
| **apache2** | HTTP server |
| **libapache2-mod-wsgi** | Hosts Python applications on the Apache2 server |
| **finger** | Displays easy-to-read information about a user |
| **postgresql** | PostgreSQL database server |
| **git** | Version control system tools |
| **python-pip** | An easy-install package to facilitate installing Python packages |
| **python-psycopg2** | PostgreSQL adapter for Python |
| **unattended-upgrades** | Automatically updates installed packages to their stable versions |

> **Note (2026):** `libapache2-mod-wsgi`, `python-pip` and `python-psycopg2` are the Python 2
> packages and no longer exist on supported Ubuntu releases. Use `libapache2-mod-wsgi-py3`
> (or run the app with Gunicorn behind Nginx/Apache), and install Python dependencies such as
> `psycopg` inside a virtual environment (`python3 -m venv`) rather than with a system-wide
> `pip`, which Ubuntu 23.04+ blocks (PEP 668). `finger` is rarely installed today; `id`,
> `getent passwd` and `who` cover the same ground.

### Configuration summary

- Set up the virtual machine and SSH into the server.
- Created a new system user `grader` with permission to sudo.
- Updated and upgraded all currently installed packages.
- Added CRON tasks to `update` and `upgrade` installed packages.
  > **Note (2026):** `unattended-upgrades` (enabled by default on Ubuntu Server) and the
  > `apt-daily` systemd timers already do this; a separate cron job is unnecessary.
- Changed the SSH port from `22` to `2200` and configured SSH access.
  > **Note (2026):** also set `PermitRootLogin no` and `PasswordAuthentication no` (key-only
  > logins). On Ubuntu 22.10+ SSH is socket-activated, so a port change in `sshd_config` needs
  > `sudo systemctl daemon-reload` and `sudo systemctl restart ssh.socket` to take effect.
- Configured `UFW` to only allow incoming connections for `SSH (port 2200)`, `HTTP (port 80)`
  and `NTP (port 123)`.
  > **Note (2026):** allow `HTTPS (port 443)` too and get a certificate (e.g. Certbot / Let's
  > Encrypt). Time sync (`systemd-timesyncd`) only makes outbound requests, so the inbound NTP
  > rule is not needed.
- Configured the local time zone to `UTC`.
  > **Note (2026):** `sudo timedatectl set-timezone UTC`.
- Installed and configured `Apache` and `mod_wsgi`.
- Installed Git and cloned the item catalog application.
- Configured `Apache` and `mod_wsgi` to serve the item catalog application.
- Installed the necessary Python packages with pip and the `requirements.txt` file.
  > **Note (2026):** do this in a virtual environment with Python 3.12+ and point mod_wsgi at it
  > (`WSGIDaemonProcess ... python-home=/path/to/venv`).
- Installed and configured `PostgreSQL` with default settings to *not* allow remote connections.
- Created a new user `catalog` and added it to PostgreSQL with limited permissions on the
  catalog application database.

> **Note (2026):** the original setup ran on an Ubuntu release that is long past end of life.
> Use a currently supported Ubuntu LTS release and see the
> [Ubuntu Server documentation](https://ubuntu.com/server/docs).

### Third-party resources used to complete the project

- A big thanks to code reviewer Ellis Enobun, who made available a
  [detailed walkthrough](https://github.com/elnobun/Linux-Server-Configuration/blob/master/README.md)
  of the steps he took to finish this project, which helped me a lot.
- [Django documentation on how to deploy an app using WSGI](https://docs.djangoproject.com/en/1.10/howto/deployment/wsgi/)
  (Django 1.10; current version:
  [How to use Django with Apache and mod_wsgi](https://docs.djangoproject.com/en/stable/howto/deployment/wsgi/modwsgi/))
- [Django documentation on how to use PostgreSQL](https://docs.djangoproject.com/en/1.10/topics/install/#database-installation)
  (Django 1.10; current version:
  [PostgreSQL notes](https://docs.djangoproject.com/en/stable/ref/databases/#postgresql-notes))
- [DigitalOcean guide on how to use Django](https://www.digitalocean.com/community/tutorials/how-to-run-django-with-mod_wsgi-and-apache-with-a-virtualenv-python-environment-on-a-debian-vps)
  (Python 2 era)
- [DigitalOcean guide on how to install PostgreSQL](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-14-04)
  (Ubuntu 14.04; newer version:
  [Ubuntu 22.04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-22-04))

## Project structure

```text
README.md                    this write-up
CLAUDE.md                    instructions for Claude working in this repo
LICENSE                      MIT
.markdownlint-cli2.jsonc     markdownlint settings
.github/workflows/ci.yml     CI: markdownlint + link check
```

## Development

- Lint: `npx.cmd --yes markdownlint-cli2 "**/*.md"` (config in `.markdownlint-cli2.jsonc`).
- Link check: CI runs [lychee](https://github.com/lycheeverse/lychee) on all Markdown files.
- CI (`.github/workflows/ci.yml`) runs both on every push and pull request to `master`.

There is no code, so there are no tests.

## Notes

- The server's IP address and hostname were removed from this README in 2026 (the AWS instance
  expired years ago). They are still visible in older commits; no keys or passwords were ever
  committed.
- The default branch is `master`.
