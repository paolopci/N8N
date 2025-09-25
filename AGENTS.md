# Repository Guidelines

## Project Structure & Module Organization
- Root: `docker-compose.yml` orchestrates services: `n8n`, `postgres`, `qdrant`, and a one-shot `n8n-import` job.
- Backups: `n8n/backup/credentials/` and `n8n/backup/workflows/` hold exportable JSON files for bootstrap/import.
- Shared data: `shared/` mounted into `n8n` at `/data/shared` for file-based nodes.
- Volumes: managed by Docker (`n8n_storage`, `postgres_storage`, `qdrant_storage`). No app code is committed here.

## Build, Test, and Development Commands
- Start stack: `docker compose up -d`
- Follow logs: `docker compose logs -f n8n` (or `postgres`, `qdrant`)
- Recreate import job: `docker compose run --rm n8n-import`
- Exec into n8n: `docker compose exec n8n sh`
- Stop/cleanup: `docker compose down` (add `-v` to remove volumes)
- Update images: `docker compose pull && docker compose up -d --remove-orphans`

## Coding Style & Naming Conventions
- This repo is infrastructure-first (Docker). If adding assets:
  - Workflow files: `n8n/backup/workflows/<feature>-<purpose>.json` (kebab-case).
  - Credential files: `n8n/backup/credentials/<service>-<scope>.json` (no secrets).
  - Scripts/configs: prefer `.sh` portable POSIX; document Windows equivalents when needed.

## Testing Guidelines
- No unit tests in-repo. Validate by importing backups:
  - Place JSON in `n8n/backup/...`, run `docker compose run --rm n8n-import`, then verify in UI at `http://localhost:5678`.
  - Use dummy values; never commit real secrets. Consider test workflows with mock endpoints.

## Commit & Pull Request Guidelines
- Use Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `ci:`, `refactor:`.
- PRs should include: purpose, linked issues, run/verify steps, and any screenshots of n8n workflows if relevant. Mention changes to env/volumes.

## Security & Configuration Tips
- Required env (see `docker-compose.yml`): `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `N8N_ENCRYPTION_KEY`, `N8N_USER_MANAGEMENT_JWT_SECRET`, `N8N_SECURE_COOKIE`.
- Create `.env` locally and never commit secrets. Provide `.env.example` if adding variables.
- For production: set `N8N_SECURE_COOKIE=true`, externalize DB backups, and restrict network access to services.

## Architecture Overview
- `n8n-import` bootstraps credentials/workflows into persistent volume, then `n8n` starts.
- `postgres` stores n8n state; `qdrant` supports vector features. All services share `n8nnet`.
