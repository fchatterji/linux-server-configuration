# Linux server configuration

Documentation-only repo (archived, 2016 Udacity project): a README describing how an Ubuntu VM
on AWS was hardened and set up to serve the item-catalog app with Apache, mod_wsgi and PostgreSQL.

## Commands

- Install: nothing to install.
- Run: nothing to run (the server no longer exists).
- Test: none (no code).
- Lint: `npx.cmd --yes markdownlint-cli2 "**/*.md"` (config: `.markdownlint-cli2.jsonc`, MD013 off).
- Link check: CI only (lychee via `.github/workflows/ci.yml`).

## Architecture

- `README.md` is the whole project: the original 2016 write-up, reorganised into the standard
  sections, with **Note (2026)** callouts giving modern equivalents for outdated steps.
- `.github/workflows/ci.yml` runs markdownlint and lychee on push and PR to `master`.

## Conventions

- Keep the original 2016 content; add modern guidance as `> **Note (2026):**` blockquotes
  instead of rewriting the old steps.
- Markdown must pass markdownlint; links must pass lychee. LF line endings (`.editorconfig`,
  `.gitattributes`).

## Rules

- Public repo. Never add IP addresses, hostnames, SSH keys, passwords or other secrets. The old
  server's IP and hostname are still in git history; don't rewrite history.
- Default branch is `master`. Commit on `master` and push; no force-push.
