# GEMINI Project Analysis

## Project Overview

This project provides a Docker-based environment for running and managing [n8n](https://n8n.io/), an extendable workflow automation tool. The setup is orchestrated using `docker-compose.yml` and includes services for n8n itself, a PostgreSQL database for data persistence, and a Qdrant vector database for AI-related features.

The architecture is designed for easy bootstrapping and configuration. An `n8n-import` service automatically imports credentials and workflows from `n8n/backup/` into the n8n instance on startup. The `shared/` directory is mounted into the n8n container to allow file-based data exchange with workflows.

**Key Technologies:**

*   **Orchestration:** Docker Compose
*   **Application:** n8n (`n8nio/n8n`)
*   **Database:** PostgreSQL (`postgres:16-alpine`)
*   **Vector Store:** Qdrant (`qdrant/qdrant`)

## Building and Running

This project is managed entirely through Docker Compose.

**Prerequisites:**

1.  Install Docker and Docker Compose.
2.  Create a `.env` file in the root directory by copying `.env.example`.
3.  Populate the `.env` file with the required secrets and configuration values:
    *   `POSTGRES_USER`
    *   `POSTGRES_PASSWORD`
    *   `POSTGRES_DB`
    *   `N8N_ENCRYPTION_KEY`
    *   `N8N_USER_MANAGEMENT_JWT_SECRET`
    *   `N8N_SECURE_COOKIE` (set to `true` for production)

**Core Commands:**

*   **Start the full stack (in detached mode):**
    ```bash
    docker compose up -d
    ```
*   **Stop the stack and remove containers:**
    ```bash
    docker compose down
    ```
*   **Stop the stack and remove containers and volumes (deletes all data):**
    ```bash
    docker compose down -v
    ```
*   **View logs for a specific service:**
    ```bash
    docker compose logs -f n8n
    ```
*   **Manually trigger the import process:**
    ```bash
    docker compose run --rm n8n-import
    ```
*   **Access the n8n container shell:**
    ```bash
    docker compose exec n8n sh
    ```

The n8n UI will be available at `http://localhost:5678`.

## Development Conventions

*   **Infrastructure-First:** Changes primarily involve `docker-compose.yml` and environment configuration.
*   **Workflow Management:**
    *   Workflows are stored as JSON files in `n8n/backup/workflows/`.
    *   Naming convention: `<feature>-<purpose>.json` (e.g., `customer-onboarding.json`).
*   **Credential Management:**
    *   Credential templates are stored in `n8n/backup/credentials/`.
    *   Naming convention: `<service>-<scope>.json`.
    *   **Important:** Never commit real secrets to the repository. Use the import mechanism with placeholder values.
*   **Commits:** Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification (e.g., `feat:`, `fix:`, `docs:`).
*   **Testing:** Validation is done by importing the backup files into a running n8n instance and verifying functionality through the UI. There are no automated unit or integration tests in this repository.