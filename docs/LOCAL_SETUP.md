# Local setup

[Open the hosted demo](https://nexusdesk.cristiananthonyramos.com/preview/) to try the ticket workflow without installing anything.

## Interactive preview

Use the [preview source package](NexusDesk-Preview-1.1.zip?raw=true) for the fictional account picker, workspace isolation and SLA scenario. The steps below use Windows PowerShell, Python 3.12 and Docker Desktop running Linux containers. Open PowerShell in the extracted folder containing `review_demo.py`.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pytest -q
docker pull postgres:16
.\.venv\Scripts\python.exe -I -B review_demo.py --check
.\.venv\Scripts\python.exe -I -B review_demo.py --preview
```

Open the printed loopback URL. The preview starts a disposable database, runs for up to 45 minutes and removes the container on normal shutdown. Press Ctrl+C to finish early. Use fictional data only.

## Earlier application at the repository root

NexusDesk supports local development using Docker Compose to run the Flask application alongside PostgreSQL.

### Requirements

- Docker Desktop with Docker Compose
- Git
- A local environment configuration file

### 1. Clone the Repository

```bash
git clone https://github.com/Chrisramos2101/nexusdesk-helpdesk.git
cd nexusdesk-helpdesk
```

### 2. Configure Local Environment Variables

Create a `.env` file in the project root using `.env.production.example` as a reference.
The application requires configuration for session security, database connectivity, and optional email integration.

For local development, set `FLASK_ENV=development` and provide a unique `SECRET_KEY`.

Docker Compose automatically configures the application to connect to the PostgreSQL container using the `DATABASE_URL` value defined in `docker-compose.yml`.

Transactional email functionality requires separately configured email-provider credentials. Never use real production secrets in public examples or commits.

**Important:** The `.env` file is local configuration and must not be committed to GitHub.

### 3. Build and Start the Application

```bash
docker compose up --build
```

Docker Compose starts PostgreSQL, waits for its health check, and then starts the NexusDesk application.

### 4. Open NexusDesk

Once both containers are running, open the local site.

http://localhost:5000

### 5. Stop the Application

```bash
docker compose down
```

This stops the containers while preserving the local PostgreSQL data volume.

**Data Safety:** Avoid `docker compose down -v` unless you intentionally want to delete the associated PostgreSQL volume and its stored data.

### Additional Configuration

Refer to `.env.production.example`, `docker-compose.yml`, and `docs/ARCHITECTURE.md` for further configuration and architecture information.

Administrator bootstrap settings and optional demonstration-data generation should be configured only in controlled local environments.

### Environment configuration

NexusDesk uses environment variables to manage application configuration, database connectivity, and external service credentials.

The repository includes `.env.production.example` as a reference for supported configuration settings.

Configuration values

- `SECRET_KEY` — Flask session security
- `DATABASE_URL` — PostgreSQL database connection
- Brevo API credentials — Transactional email integration
- Bootstrap credentials — Initial account configuration

**Security:** Real passwords, API keys, database credentials, and other secrets must never be committed to GitHub. Sensitive configuration values should be provided through local environment variables or the deployment platform's secure environment settings.

### Test the earlier application

Run `python -m pytest -q` in the configured development environment with a separate test database. The [GitHub Actions workflows](../.github/workflows) include PostgreSQL integration and Docker build checks.
