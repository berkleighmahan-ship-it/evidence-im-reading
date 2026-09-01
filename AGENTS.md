# Base44 Dev Environment

This project is a single static `index.html` page (no backend, no build step, no dependencies).

## Running
- `docker compose -f docker-compose.base44.yml up -d` serves `index.html` via nginx:alpine on host port 3000.
- The repo root is bind-mounted read-only into nginx's html dir, so edits to `index.html` are reflected immediately (call `reload_preview` after edits since there is no live-reload dev server).

## Verifying
- `curl -sf http://localhost:3000/` returns the HTML page.
- No secrets, no database, no migrations required.
