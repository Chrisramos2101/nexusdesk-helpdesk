# NexusDesk

[Launch the live demo](https://nexusdesk.cristiananthonyramos.com/) · [Cristian Ramos | Portfolio](https://cristiananthonyramos.com/)

I built NexusDesk to answer two questions I had after submitting IT requests at work. Who owns my ticket? Does the support team need anything from me?

Employees can follow a request from submission to resolution. Administrators can assign work, check service deadlines and see how their decisions affect the backlog.

## Try both sides of one ticket

1. Choose **Olivia Carter** under Employees. Use instant sign-in or try guided verification with the simulated inbox.
2. Open **Submit ticket**, enter a fictional issue and note the ticket number.
3. Switch to **Maya Patel** in the same workspace. Find the number in **Ticket management**, assign the ticket and resolve it.
4. Review the service-level agreement (SLA) results in **Reports**. Switch back to Olivia and check **Notifications**.
5. Reset the workspace to restore the sample data, or end the demo.

Each visitor gets an isolated workspace with 30 fictional profiles and 1,000 sample tickets. Use fictional information only. You don’t need a personal account or access to a real inbox.

## How the hosted demo works

Caddy handles public HTTPS on AWS Lightsail. The application runs in Docker with Python, Flask, Gunicorn and PostgreSQL. The web service listens locally and the database stays inside the container network. A daily job checks the private certificates.

The hosted demo runs a newer build than the source on this branch. The setup instructions and linked implementation documents below describe the earlier public code. The live demo is the best place to try the current workflows.

## Public acceptance · December 30, 2026

- Followed a ticket through submission, assignment, resolution and employee notification. Checked the resulting change in SLA totals and restored the baseline.
- Visited seven employee pages and twelve administrator pages on desktop and at simulated widths of 320, 390 and 768 pixels. All 57 narrow-screen checks fit the viewport without page-wide horizontal scrolling.
- Exercised guided verification, simulated recovery, sign-out, resume and end. Checked the active backlog, SLA results and demand CSV exports for consistent columns.
- The deployment checks also verified HTTPS and isolation between two demo sessions.

## Explore the source

[Architecture](docs/ARCHITECTURE.md) · [Security](SECURITY.md) · [Case study](docs/PORTFOLIO_CASE_STUDY.md) · [Earlier release notes and screenshots](https://github.com/Chrisramos2101/nexusdesk-helpdesk/blob/803ead2e0f048d4e577b9d289b7bbc6c844c5412/README.md)

## Local Development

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

## Environment Configuration

NexusDesk uses environment variables to manage application configuration, database connectivity, and external service credentials.

The repository includes `.env.production.example` as a reference for supported configuration settings.

Configuration values include:

- `SECRET_KEY` — Flask session security
- `DATABASE_URL` — PostgreSQL database connection
- Brevo API credentials — Transactional email integration
- Bootstrap credentials — Initial account configuration

**Security:** Real passwords, API keys, database credentials, and other secrets must never be committed to GitHub. Sensitive configuration values should be provided through local environment variables or the deployment platform's secure environment settings.

## Test the public source

Run `python -m pytest -q` in the configured development environment with a separate test database. The [GitHub Actions workflows](.github/workflows) include PostgreSQL integration and Docker build checks.
