# Recon-Scan Review: Passive Reconnaissance and Reporting for Web Security Teams

![Recon-Scan Review: Passive Reconnaissance and Reporting for Web Security Teams](recon-scan-review-passive-reconnaissance-and-reporting-for-web-s-0e7ebb.png)

## What Recon-Scan Is

Recon-Scan is an open-source passive reconnaissance scanner built around a `FastAPI` backend, an asynchronous worker pipeline, and a web frontend. Its purpose is to collect externally observable security and configuration signals, organize them by module, and present the results as a posture snapshot with an optional AI-generated summary and downloadable PDF report.

The project is explicitly limited to passive reconnaissance. According to the supplied documentation, it does not brute-force endpoints, perform fuzzing, or execute active exploit logic. That distinction makes it suitable for initial assessment and triage, but not as a replacement for a full penetration test.

The published demonstration is currently unavailable, although the application can be self-hosted.

## Reconnaissance Modules

Recon-Scan provides 13 passive modules covering:

- Security headers
- SSL/TLS configuration
- DNS and email authentication, including SPF, DMARC, and MX
- WHOIS information
- Robots and sitemap discovery
- Subdomain enumeration
- Technology fingerprinting
- WAF detection
- CORS configuration
- Cookie security
- JavaScript exposure
- Directory exposure
- Reputation checks

Together, these modules provide a broad initial view of an internet-facing application. The output is most useful for identifying areas that merit deeper testing, confirming configuration weaknesses, and producing a concise security posture report.

## Installation and Quick Start

### Local Development with the Startup Script

The project provides a one-command local startup path:

```bash
./start.sh
```

According to the documentation, this script creates `.env` from `.env.example` if necessary, creates `.venv`, installs dependencies from `requirements.txt`, and starts FastAPI with hot reload at `http://localhost:8000`. It also sets `USE_ARQ_QUEUE=false` so that a local instance can start without Redis.

Stop the development server with `Ctrl+C`.

### Docker Compose Startup

The Docker startup script launches the API, worker, and Redis services:

```bash
./start-docker.sh
```

The equivalent manual process begins by copying the environment template and starting the stack:

```bash
cp .env.example .env
docker compose up --build
```

### Manual Local Setup

For direct local development, install the dependencies and create the environment file:

```bash
pip install -r requirements.txt
cp .env.example .env
```

Start the API:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

A separate worker terminal is recommended:

```bash
arq app.worker.WorkerSettings
```

Then open `http://localhost:8000`.

The manual command binds the development server to `0.0.0.0`. On a shared or untrusted network, this may expose the local API beyond the host, so network controls or a loopback-only binding are advisable when appropriate.

## Running Tests

Install the development dependencies and execute the test suite with:

```bash
pip install -r requirements-dev.txt
pytest -q
```

## API Usage

The documented endpoints are:

- `GET /health`
- `POST /scans`
- `GET /scans/{scan_id}`
- `GET /scans/{scan_id}/report.pdf`

A minimal scan request can be submitted with:

```json
{
  "target": "example.com"
}
```

The API also supports a caller-supplied provider key and provider identifier:

```json
{
  "target": "example.com",
  "byoapi_key": "...",
  "byoapi_provider": "your_provider"
}
```

The `byoapi_key` field is rejected unless `ALLOW_BYO_API_KEY=true`. Private, loopback, and reserved targets are blocked, while `user_id` remains optional for compatibility.

These controls help constrain unsafe scanning and accidental API-key use. The supplied documentation does not explain how redirects, changing DNS answers, or alternate representations of private addresses are evaluated. A deployment that accepts untrusted users should therefore be tested for server-side request forgery resistance rather than relying only on the documented target categories.

## Configuration

The principal `.env` settings are:

| Setting | Documented default | Purpose |
|---|---:|---|
| `DATABASE_URL` | `sqlite:///./reconscan.db` | Application database connection |
| `REDIS_URL` | `redis://localhost:6379` | Queue service connection |
| `USE_ARQ_QUEUE` | `true` | Enables the Redis and `ARQ` worker path |
| `RATE_LIMIT_PER_MINUTE` | `10` | Per-minute request limit |
| `RATE_LIMIT_PER_DAY` | `200` | Per-day request limit |
| `ALLOWED_HOSTS` | `localhost,127.0.0.1` | Allowed application hosts |
| `CORS_ALLOWED_ORIGINS` | Local development origins | Browser origin policy |
| `ALLOW_BYO_API_KEY` | `false` | Permits caller-supplied API keys |

Optional provider variables include `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `VIRUSTOTAL_API_KEY`, and `GOOGLE_SAFE_BROWSING_API_KEY`.

Leaving `ALLOW_BYO_API_KEY=false` is the safer default for shared deployments. If the option is enabled, submitted keys should be excluded from application logs, reports, error messages, and other telemetry. Provider credentials stored in `.env` also require ordinary secret-management controls.

## Worker Architecture

The production-oriented architecture uses Redis with an `ARQ` worker. If enqueueing fails, the application can fall back to in-process background execution. This fallback improves local usability, but it changes the execution model and should not be assumed to provide the same isolation, retry behavior, or operational visibility as the queue-backed path.

The one-command development script deliberately disables the queue with `USE_ARQ_QUEUE=false`. Docker Compose is the more representative option when testing the complete API, worker, and Redis arrangement.

## Optional AI Summaries

Recon-Scan can generate an executive summary and narrative through `OpenRouter`, `Anthropic`, or `OpenAI`. The summary can then be included in the PDF report.

This feature improves communication and reporting, but it also introduces a data-governance decision. Findings can describe exposed infrastructure, application behavior, and security weaknesses. Teams should establish whether such information may be transmitted to an external model provider, and under which retention and access terms, before enabling the relevant integration.

## PDF Reports

After a scan completes, the interface offers a `Download PDF` action. The corresponding backend endpoint is:

```text
GET /scans/{scan_id}/report.pdf
```

The report contains:

- Target and scan metadata
- A short AI executive summary and a full narrative when available
- A severity snapshot
- Detailed findings for each reconnaissance module

Because the report may contain sensitive discovery results, access to scan identifiers and report endpoints should be protected with appropriate authentication and authorization. The supplied context does not describe the deployment's authentication model.

## Comparison with Focused Exposure Scanners

Recon-Scan offers broader coverage than a single-purpose scanner such as `git-scan`, which checks web servers for exposed `.git/HEAD` resources and classifies results by HTTP status. The two tools therefore have different operational roles:

- Recon-Scan provides a multi-module posture snapshot, asynchronous processing, AI-assisted reporting, and PDF output.
- `git-scan` focuses on a specific deployment error and can test large URL lists concurrently.
- Recon-Scan's directory exposure module provides broader context, while `git-scan` offers a targeted test for a recognizable Git metadata path.

Recon-Scan is not a direct replacement for dedicated vulnerability scanners. Its passive results can reveal useful attack surface, but they do not establish exploitability. Likewise, a focused scanner may confirm one misconfiguration without producing the broader reporting workflow.

## Practical Limitations

Passive reconnaissance has inherent boundaries:

- Results describe what can be observed externally, not whether a vulnerability is exploitable.
- WAF, CDN, caching, and inconsistent responses may influence module output.
- Technology fingerprinting and reputation checks can produce false positives or false negatives.
- AI summaries may overstate certainty if the underlying finding is not checked.
- Blocked private and reserved targets make the tool unsuitable for assessing internal-only systems without a separate, appropriately authorized deployment.

The project should be used to prioritize follow-up testing, not as a substitute for authenticated assessment or manual validation.

## Deployment Recommendations

- Restrict access to the API, scan records, and PDF reports when the service is exposed to multiple users.
- Keep `ALLOW_BYO_API_KEY=false` unless caller-supplied provider keys are an explicit requirement.
- Review `CORS_ALLOWED_ORIGINS`, `ALLOWED_HOSTS`, and both rate-limit settings before exposing the service.
- Test target validation against redirects and DNS changes, not only the documented private, loopback, and reserved ranges.
- Review provider-specific data-handling requirements before enabling external AI summaries.
- Protect `.env`, database records, Redis access, and provider keys as sensitive operational assets.
- Validate the Docker Compose path when queue-backed execution and worker fallback behavior matter.
- Treat generated PDF reports as potentially sensitive and distribute them through controlled channels.

## Overall Assessment

Recon-Scan is a practical open-source platform for passive web reconnaissance, multi-module triage, and polished reporting. Its strongest features are the breadth of checks, the `FastAPI` and `Redis`/`ARQ` architecture, optional fallback execution, AI-assisted summaries, and downloadable PDF reports.

Its scope should be understood precisely: it gathers observable signals and organizes them for review, but does not perform active exploitation or prove that a finding can be abused. For internal exposure monitoring and reporting, it offers a convenient foundation that can be tightened with authentication, provider controls, network policy, and careful configuration review.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=recon-scan-review-passive-reconnaissance-and-reporting-for-web-s-0e7ebb)

#ReconScan #Passive_Reconnaissance #Web_Security #Security_Automation #FastAPI