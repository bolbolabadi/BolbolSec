# NetScout: A Modular Go-Based OSINT Tool for Asset Discovery and Reconnaissance

![NetScout: A Modular Go-Based OSINT Tool for Asset Discovery and Reconnaissance](http://vulners.com/static/img/kitploit.png)

## Overview

NetScout is an OSINT (Open Source Intelligence) reconnaissance tool written in Go that consolidates multiple asset-discovery techniques into a single binary. Given a seed URL, the tool surfaces related domains, subdomains, directories, endpoints, and downloadable files by orchestrating five modules: a BinaryEdge client, a DNS zone-transfer module, a web crawler, a SERP client for Google dorking, and a shortened-URL scanner. The project is distributed as a Go module and is intended for legitimate penetration-testing, attack-surface-management and red-team reconnaissance workflows.

## Architecture: The Five Modules

According to the upstream documentation, NetScout is structured around the following components:

- **BinaryEdge client** — queries the BinaryEdge API for historical subdomain records tied to the seed URL.
- **DNS module** — attempts DNS zone transfers (AXFR) against the seed's authoritative name servers to enumerate subdomains through authoritative DNS.
- **Crawler** — recursively walks the seed URL to discover URLs and directories, with configurable depth and optional headless Chrome rendering.
- **SERP client** — leverages SerpAPI to issue Google dork queries that target the file extensions surfaced by the crawler, producing direct links to those documents.
- **Shortened-URL scan** — downloads URLTeam's most recent shortened-URL list (a text dump that can exceed 500 MB), parses every entry, and matches entries whose host equals the seed URL's host. This scan is gated behind the `--deep` flag and can take several minutes to complete. The README acknowledges inspiration from `urlhunter` for this module.

## Installation

NetScout supports two installation paths that the source material documents.

**Option 1 — Go install (recommended for users with Go on PATH):**

```bash
go install github.com/caio-ishikawa/netscout@latest
```

**Option 2 — Build from source:**

```bash
# Clone the repository
cd netscout
# Build via the project's make target
make install
```

Both routes produce a single `netscout` executable on the operator's PATH.

## API Key Configuration

NetScout delegates two of its modules to paid third-party services: BinaryEdge (for historical subdomain lookups) and SerpAPI (for Google dorking). The tool reads their credentials from environment variables. Per the upstream README, the supported names are:

```bash
export BINARYEDGE_API_KEY="<your_binaryedge_api_key>"
export SERP_API_KEY="<your_serpapi_key>"
```

Operators reusing these values at scale should treat them with the same care as any other third-party API credential — exporting them in a shared shell history file, inside a logged CI runner, or via an unredacted debug log could expose the keys to anyone who reads the environment.

## Command-Line Reference

The binary accepts the following flags:

| Flag | Description |
| --- | --- |
| `-u string` | The seed URL to analyze |
| `-d int` | Crawl depth (number of link hops) |
| `-t int` | Number of concurrent threads (default 5) |
| `-delay-ms int` | Delay between requests in milliseconds |
| `-lock-host` | Save only URLs whose host matches the seed's host |
| `-o string` | Output file name |
| `-h string` | Comma-separated request headers |
| `-c string` | Comma-separated request cookies |
| `-v` | Display all discovered URLs |
| `-skip-axfr` | Disable the DNS zone-transfer module |
| `-skip-binaryedge` | Disable the BinaryEdge subdomain scan |
| `-skip-google-dork` | Disable the Google filetype scan |
| `-headless` | Route crawler requests through a headless Chrome instance (requires Google Chrome) |
| `-deep` | Enable the URLTeam shortened-URL scan |

## Usage Examples

The upstream README demonstrates three common run profiles.

**Default run against a test target:**

```bash
netscout -u https://crawler-test.com -d 2 -o netscout.txt
```

This writes discovered assets to `netscout.txt` after two crawl hops.

**Disabling third-party API calls:**

```bash
netscout -u https://crawler-test.com -d 2 --skip-binaryedge --skip-google-dork -o netscout.txt
```

This profile keeps all traffic fully on-host (no BinaryEdge, no SerpAPI), which is useful for air-gapped tests or when API quotas are exhausted.

**Throttled, headless crawl:**

```bash
netscout -u https://crawler-test.com -d 2 -t 5 --delay-ms 1000 --headless -o netscout.txt
```

With five threads, a one-second delay between requests, and rendering via a local Chrome browser, the run prioritizes stealth over speed. Headless Chrome is typically required when the seed and its links include JavaScript-heavy single-page applications.

## Practical Use Cases

NetScout fits a range of reconnaissance workflows commonly encountered in attack-surface management, red-team engagements, and bug bounty reconnaissance:

- **Asset inventory:** Discovering forgotten subdomains, development environments, and customer portals that have drifted outside the production inventory.
- **Leak hunting:** Using the SERP/dork module to find PDFs, spreadsheets, presentations and configuration files that the organization has inadvertently indexed.
- **Authoritative DNS hardening checks:** The AXFR module makes it trivial to confirm whether a domain's name servers still allow unrestricted zone transfers — a long-standing hardening recommendation.
- **Shortened URL archaeology:** The `--deep` module identifies which URLTeam-tracked short URL services previously pointed at the target, often surfacing deprecated marketing campaigns or affiliate links.
- **Crawl coverage:** The crawler plus optional `--headless` rendering captures endpoints and directories that pure HTTP scrapers miss on JavaScript-driven sites.

## How It Compares

NetScout is best understood as a glue tool rather than a category replacement for any one of its underlying primitives. Projects such as `subfinder` and `assetfinder` focus narrowly on subdomain enumeration; `dirsearch` and `gobuster` focus on directory bruteforcing; `urlhunter` is the explicit inspiration for NetScout's shortened-URL module and provides that single capability well; and tools like `gau` and `waybackurls` recover historical URLs from third-party archives. NetScout's distinguishing position is convenience: a single binary chains five complementary recon phases together behind a single seed URL, with shared threading, delay, scope, and output controls. For practitioners who routinely need all five views, NetScout reduces the operational overhead of orchestrating individual tools; for those who only need one of those views, a focused specialist tool will typically remain faster and more configurable.

## Operational Notes

- The `--skip-axfr` flag exists for a reason. AXFR attempts can be noisy and may trigger reputation alerts on shared DNS providers; the pre-flight default is to attempt the transfer.
- The `--deep` URLTeam scan can take several minutes and pulls multi-hundred-megabyte text dumps over the network. Plan bandwidth and timeouts accordingly.
- A `-lock-host` flag prevents the crawler from saving assets discovered on linked third-party domains, which is useful when running reconnaissance on a client organization and you want to limit collateral reach.
- Aggressive default threading (5) with zero default delay can produce non-trivial load; combining `--delay-ms` with a lower `-t` is a common pattern for polite, stealth-sensitive scans.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=netscout-a-modular-go-based-osint-tool-for-asset-discovery-and-r-e64d97)

#NetScout #OSINT #Reconnaissance #AttackSurfaceManagement #BugBounty #Cybersecurity