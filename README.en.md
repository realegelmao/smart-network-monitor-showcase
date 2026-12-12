# Smart Network Monitor

### Network monitoring · IT automation · Anomaly detection

A software project for monitoring network devices and services, detecting outages,
backing up configurations and tracking changes.

[Deutsch](README.md) · [Request a demo or deployment](https://github.com/realegelmao/smart-network-monitor-showcase/issues/new)

**Public project showcase. Source code is maintained privately and is not included here.**

![Device status and monitoring dashboard](screenshots/uebersicht.png)

## Features

| Area | Capabilities |
| --- | --- |
| Monitoring | HTTP, TCP and SNMP checks; device status and measurement history |
| Fault detection | Outage and recovery events, statistical and ML-based latency anomaly detection |
| Automation | Ansible configuration backups, version history and change comparison |
| Inventory and topology | Device management and interactive network connections |
| Reporting | Availability, SLA summaries and CSV export |
| Access protection | HTTPS, authentication, rate limiting, CSRF protection and non-root containers |

## Product views

All screenshots show **simulated devices and demo data**. The user interface is in German.

### Network topology
![Interactive network topology](screenshots/topologie.png)

### Availability and SLA
![Availability and SLA reporting](screenshots/sla.png)

### Configuration backups
![Backup history and configuration differences](screenshots/backups.png)

### Device management
![Monitored device management](screenshots/geraete.png)

### Visible error states
![Dashboard displaying an API error](screenshots/api-fehler.png)

## Technology

Python · FastAPI · Ansible · Docker Compose · Caddy · SQLite · scikit-learn · JavaScript · Chart.js · Cytoscape.js · GitHub Actions

## Verified status

As of **12 December 2026**, the private source repository completed **183 tests successfully** on Linux
(59 unit, 100 integration and 24 end-to-end tests; none failed or skipped).
The Docker Compose build and system smoke test also passed, covering HTTPS, authentication,
outage/recovery detection, Ansible backups and configuration change detection.

Tests use simulated devices and local software services. Real switches/routers, SSH backups,
large installations and long-term operation have not yet been verified.
The current application has one user without roles and uses SQLite on a single server.
It is suitable for demonstrations and as a starting point for a supervised pilot installation;
these results are not a general approval for critical production networks.

## Demos and commercial use

Interested in a demo, pilot deployment or adaptation to a specific environment?
[Submit an inquiry](https://github.com/realegelmao/smart-network-monitor-showcase/issues/new).
Scope, delivery, usage rights, pricing and support are agreed individually.
This repository contains only project information and screenshots, not an installable application.
