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

> **Source guide** — The [interactive preview package](docs/NexusDesk-Preview-1.1.zip?raw=true) contains the local version of this workflow and its tests. The application at the repository root, its CI workflow and the architecture notes cover the earlier implementation.

## Public acceptance

- Followed a ticket through submission, assignment, resolution and employee notification. Checked the resulting change in SLA totals and restored the baseline.
- Visited seven employee pages and twelve administrator pages on desktop and at simulated widths of 320, 390 and 768 pixels. All 57 narrow-screen checks fit the viewport without page-wide horizontal scrolling.
- Exercised guided verification, simulated recovery, sign-out, resume and end. Checked the active backlog, SLA results and demand CSV exports for consistent columns.
- The deployment checks also verified HTTPS and isolation between two demo sessions.

## Explore the source

[Preview source (.zip)](docs/NexusDesk-Preview-1.1.zip?raw=true) · [Local setup and tests](docs/LOCAL_SETUP.md)

### Earlier implementation

[Architecture](docs/ARCHITECTURE.md) · [Security](SECURITY.md) · [Case study](docs/PORTFOLIO_CASE_STUDY.md) · [Earlier release notes and screenshots](https://github.com/Chrisramos2101/nexusdesk-helpdesk/blob/803ead2e0f048d4e577b9d289b7bbc6c844c5412/README.md)
