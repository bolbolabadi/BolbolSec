# Scoring Engine: Open-Source Platform for Automating Red/White/Blue Team Competitions

![Scoring Engine: Open-Source Platform for Automating Red/White/Blue Team Competitions](http://vulners.com/static/img/kitploit.png)

## What Scoring Engine Is

Scoring Engine is an open-source platform designed to run Red/White/Blue team cybersecurity competitions. Its core job is automation: every round, the platform executes a defined set of service checks, determines whether each service is behaving as expected, and converts the outcome into a score that the competition dashboard reflects immediately.

The project ships with a web-based scoreboard and configuration interface, plus a JSON API that exposes scores and configuration programmatically. For organizers, this removes the manual bookkeeping that usually consumes hours of a competition weekend — checks run on a schedule, results accumulate automatically, and both teams and administrators see the same state.

The project is published on GitHub as `scoringengine/scoringengine`, with its documentation hosted on Read the Docs (badge shown as version `latest` in the project documentation).

## Why It Matters for Tooling

In a live cyber range, a scoring platform occupies a sensitive position. It holds the service credentials used to test targets, the definitions of what each check does, and the authoritative record of results. That makes it useful in exactly the way the sources describe and worth hardening operationally, which the deployment guidance below addresses.

## Architecture at a Glance

Scoring Engine is built as a distributed stack rather than a single monolithic application:

| Component | Technology | Purpose |
|---|---|---|
| Web UI | Flask | Scoreboard, team management, administration |
| Task Queue | Celery | Distributed job scheduling and execution |
| Message Broker | Redis | Task queue backend and caching |
| Database | MySQL/MariaDB | Persistent storage for teams, services, and results |
| Reverse Proxy | Nginx | HTTP server and load balancing |

The practical consequence of this design is parallelism: checks execute across Celery workers, with Redis acting as both broker and cache, so a competition with many services and many rounds does not have to run checks serially in the request path.

## Built-in Service Checks

The documentation states that 28 built-in checks are included. They cover the service families that commonly appear in cyber competitions:

| Category | Services |
|---|---|
| Network | ICMP, DNS, NFS |
| Web | HTTP, HTTPS, Elasticsearch, WordPress |
| Authentication | SSH, Telnet, LDAP, WinRM |
| File Transfer | FTP, SMB |
| Email | SMTP, SMTPS, IMAP, IMAPS, POP3, POP3S |
| Database | MySQL, PostgreSQL, MSSQL |
| Remote Desktop | RDP, VNC |
| VPN | OpenVPN |

Checks that are not built in can be added by creating a Python class under `scoringengine/checks/`. That extension point is the main customization route for organizers running a scenario with proprietary or unusual services.

## Installation

### Docker (recommended)\n
Prerequisites:

- Docker
- Docker Compose (bundled with Docker Desktop; installed separately on Linux)
- On Windows, Docker Desktop must be configured to use Linux containers

Build and start everything:

```bash
docker compose build
docker compose up
```

Or use the Makefile wrappers:

```bash
make build
make run
```

Once running, the application is reachable at `http://localhost`.

### Source installation

For a source-based install without Docker, the documentation lists **Python 3.10 or higher**, a MariaDB/MySQL server, and a Redis server. The package is installed with pip:

```bash
pip install -e .
```

To include test dependencies:

```bash
pip install -e .
pip install -r tests/requirements.txt
```

## Demo Mode and Database Reset

Two environment variables control the state of a fresh deployment:

Reset the database before starting:

```bash
SCORINGENGINE_OVERWRITE_DB=true docker compose up
```

Run with pre-populated sample data:

```bash
SCORINGENGINE_EXAMPLE=true docker compose up
```

Combined into a fresh demo environment via the Makefile:

```bash
make run-demo
```

### Documented demo accounts

| Username | Password | Role |
|---|---|---|
| `whiteteamuser` | `testpass` | White Team (Admin) |
| `team1user1` | `testpass` | Blue Team 1 |
| `team2user1` | `testpass` | Blue Team 2 |
| `team2user2` | `testpass` | Blue Team 2 |
| `redteamuser` | `testpass` | Red Team |

These accounts exist for demonstration purposes. They should not survive into a real competition environment.

## Pre-built Container Images

Images are published to two registries:

- GitHub Container Registry: `ghcr.io/scoringengine/scoringengine/<image>:<tag>`
- Docker Hub: `scoringengine/<image>:<tag>`

Available image names are `base`, `bootstrap`, `engine`, `web` and `worker`, with tags covering `latest`, `develop` and version tags such as `v1.1.0`.

## Airgapped / Offline Deployments

For competitions conducted without internet access, the repository ships a packaging script:

```bash
# Create a complete deployment package
./bin/create-airgapped-package.sh
```

Transfer the resulting `scoringengine-airgapped.tar.gz` to the isolated system, then:

```bash
tar -xzf scoringengine-airgapped.tar.gz
cd scoringengine-airgapped
./deploy.sh
```

The documentation points to a dedicated Airgapped Deployment Guide for the remaining details.

## Operating Notes for Competition Environments

Because the check engine needs to reach the services under test, and because administrative accounts can alter teams, service definitions and results, deployment hygiene matters more than usual here:

- Do not enable example mode in a live deployment, and remove the demo accounts and the shared `testpass` secret before opening the environment to competitors.
- Replace every default credential, including service-check credentials, with unique secrets per check.
- Restrict access to the Flask web interface and the JSON API at the network layer, and require strong authentication for administrative routes.
- Terminate TLS at Nginx where the competition network allows it.
- Segment the Web UI, MySQL/MariaDB, Redis and Celery workers onto internal networks that competitors cannot route to.
- Constrain the platform's network reach so checks can only target the intended competition services.
- Review who may add Python classes under `scoringengine/checks/`, since custom checks run with the engine's privileges.
- Pin images to an immutable version tag or digest instead of `latest` or `develop`.
- Monitor administrative changes, API usage and score modifications for activity that no operator performed.

## Comparison Notes

The sources describe Scoring Engine's own architecture and feature set but do not provide a direct side-by-side against competing platforms. The meaningful differentiators visible in the documentation are architectural rather than feature-checklist items: the platform is built on Flask, Celery, Redis, MySQL/MariaDB and Nginx, supports airgapped packaging, ships 28 built-in checks with a Python extension point, and provides a JSON API in addition to its web scoreboard. Teams comparing it with other competition scorers should weigh those points — especially offline operation and API-driven result consumption — against the operational cost of running the distributed stack themselves.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=scoring-engine-open-source-platform-for-automating-red-white-blu-8fd699)

#ScoringEngine #CyberRange #RedTeamBlueTeam #CybersecurityTooling #DockerSecurity #SecurityAutomation