# Development Environment Setup

## Docker Compose

Start the stack:

```bash
docker compose up --build
```

Verify:

- MailWizz app loads
- Database connection works
- Cron jobs execute correctly

## Logs

Map logs to host for easier debugging:

```bash
docker logs -f <container_name>
```

## Testing

Create a small test campaign to ensure:

- DB writes
- Cron execution
- Email sending (sandbox mode)

---

# Commit Guidelines

We use **Conventional Commits** for clean history.

## Format

```
<type>: <short summary>

(optional body)

(optional footer)
```

## Common Types

- `feat:` → New feature  
- `fix:` → Bug fix  
- `docs:` → Documentation only  
- `style:` → Formatting (no logic change)  
- `refactor:` → Code change without feature or fix  
- `test:` → Add/update tests  
- `chore:` → Maintenance, config, build tasks

## Branch Strategy

- `main` → stable / production-ready  
- `dev` → day-to-day changes  
- Feature branches → small tasks
