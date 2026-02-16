# Infrastructure Setup

This page outlines the infrastructure decisions, services, and environment configuration.

## Services

- `app` – MailWizz PHP/NGINX application
- `db` – MySQL/MariaDB database
- `cron` – Cron jobs for MailWizz
- Optional: `phpmyadmin` / `adminer` – DB management

## Environment Files

- `.env.dev` – development environment variables
- `.env.prod` – production environment variables
- `.env.example` – template for reference

## Volume Mapping

- `web/` – MailWizz source files
- `db-data/` – database persistence

## Future Decisions

- Mail delivery provider (SMTP, Brevo, etc.)
- DNS / subdomains for campaigns
- Backup strategy
