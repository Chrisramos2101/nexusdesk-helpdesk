# NexusDesk · IT service desk

[**Launch the live demo**](https://nexusdesk.cristiananthonyramos.com/) · [Download the 60-second walkthrough](./NexusDesk-Walkthrough.mp4?raw=true) · [Portfolio](https://cristiananthonyramos.com/) · [Acceptance checks](#public-acceptance)

When I submitted IT requests at work, I wanted to know who owned my ticket and whether I needed to respond. I built NexusDesk to show that handoff from both sides. Employees can see the next step. Administrators can see which requests need attention and how closing a ticket changes service reports.

[![Administrator dashboard with 18 active tickets, four unassigned requests and seven-day SLA compliance of 90.3%](./NexusDesk-Dashboard.png)](https://nexusdesk.cristiananthonyramos.com/)

## Follow one VPN request

Start a fresh workspace and use instant sign-in. You can also try guided verification through a simulated inbox. All 30 accounts and 1,000 scenario tickets are fictional.

1. **Maya Patel · Administrator** — Open **ND-000842** in Ticket management. Select **Request information**, then **Send request**.
2. **Olivia Carter · Employee** — Use **Switch account** in the same workspace. Open the VPN ticket and send the sample reply.
3. **Maya Patel · Administrator** — Switch back, review the response and choose **Resolve and close**. Confirm the resolution.
4. Open **Reports** for the last seven days. Compare the results below, then use **Demo workspace → Reset workspace** to start over.

## What changed in the report?

| Measure | Before | After | After reset |
| --- | ---: | ---: | ---: |
| Active tickets | 18 | 17 | 18 |
| Closed within target / closed in seven days | 28/31 | 29/32 | 28/31 |
| SLA compliance | 90.3% | 90.6% | 90.3% |
| Missed targets | 3 | 3 | 3 |

The backlog counts requests still open. The service-level agreement (SLA) report counts requests closed during the selected period. One on-time resolution reduces the backlog and adds one to both parts of the SLA calculation. The three earlier misses remain in the report.

These figures come from a simulated workflow. They describe the demo and do not measure results at an employer.

## Hosted architecture

- **Browser** — HTML, CSS and JavaScript render the employee and administrator views. Switching accounts keeps the visitor’s workspace. Other visitors have separate state.
- **Application** — Caddy serves HTTPS on AWS Lightsail. Docker runs the Flask application with Gunicorn behind the public endpoint.
- **Data** — PostgreSQL stores temporary workspace changes. The scenario provides the 1,000-ticket baseline. Reset restores the scenario.
- **Reporting** — CSV exports separate the current backlog from requests created or closed within a period.

> **Source scope** — The live demo uses a newer build. The code, setup instructions, CI workflow and architecture documents on this branch describe the earlier implementation.

## Public acceptance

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
