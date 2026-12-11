# Subfinder Deep Dive: ProjectDiscovery's Passive Subdomain Enumeration Tool

![Subfinder Deep Dive: ProjectDiscovery's Passive Subdomain Enumeration Tool](subfinder-deep-dive-projectdiscovery-s-passive-subdomain-enumera-d31297.png)

## What Is Subfinder

Subfinder is a passive subdomain enumeration tool maintained by ProjectDiscovery. As described in its official repository on GitHub, subfinder is built to do "one thing only – passive subdomain enumeration, and it does that very well." The tool queries curated passive online sources to assemble a list of valid subdomains for a target domain, without directly probing the target infrastructure.

This approach is intentional. Unlike active scanners, subfinder leans on data that is already publicly indexed: certificate transparency logs, search engines, threat intelligence feeds, DNS aggregators, and other third-party sources. The result is a discovery workflow that is fast, stealthy, light on resources, and broadly compatible with both penetration testing engagements and bug bounty programs that prohibit aggressive scanning.

## Core Features

According to the project's README, subfinder advertises the following capabilities:

- Fast and powerful resolution and wildcard elimination modules that help remove false positives and DNS wildcards from the result set.
- A curated list of passive sources designed to maximize coverage.
- Multiple output formats, including JSONL, plain files, and stdout.
- A design optimized for speed and lightweight on resources.
- STDIN and STDOUT support, which enables easy integration with recon pipelines and other ProjectDiscovery tooling.

## Installation

The official repository at https://github.com/projectdiscovery/subfinder documents installation options in its README under the Install section. Because the source material under review does not enumerate the exact installation snippets in full, operators should consult the canonical Install section of the project README for the most accurate, up-to-date commands. In general practice, the ProjectDiscovery toolchain can be installed via a Go `go install` command against the module path and through pre-built binary releases published in the repository, but readers should verify the exact form in the README section referenced above before installing.

## Basic Usage

Running `subfinder -h` displays the full flag reference. A selection of the most common invocations, drawn from the flags documented in the README, looks like this.

Enumerate subdomains for a single domain:

```
subfinder -d example.com
```

Read a list of domains from a file:

```
subfinder -dL domains.txt
```

Write the result to a file in plain format:

```
subfinder -d example.com -o subdomains.txt
```

Emit results as JSONL, useful for downstream tooling:

```
subfinder -d example.com -oJ -o subdomains.json
```

Show only subdomains on stdout, ideal for piping into other tools:

```
subfinder -silent -d example.com
```

Update the binary in place:

```
subfinder -up
```

Disable the periodic automatic update check:

```
subfinder -duc -d example.com
```

Print the running version:

```
subfinder -version
```

## Source Selection

A useful design choice in subfinder is that operators can choose which passive sources to query. According to the documented flags:

- `-s` selects specific sources. For example, `-s crtsh,github` runs only the crt.sh and GitHub-based enumeration paths.
- `-ls` lists every available source. Adding `-oJ` returns the source listing as JSON, which is convenient for pipeline automation.
- `-all` queries every source, which may be slower but yields broader coverage.
- `-es` excludes specified sources, for example `-es alienvault,zoomeyeapi`.
- `-recursive` enables the use of sources that can handle subdomains recursively, which is useful when pivoting from a parent zone to its child zones such as `subdomain.domain.tld`.
- `-rz` (`-recursive-zones`) re-enumerates the n busiest discovered sub-zones using recursive-capable sources, trading breadth for depth.

Curating sources matters for both performance and operational risk. Some passive sources expose API keys, others have request quotas, and several include defensive flags against abuse. Selecting only the sources that fit the engagement scope reduces noise and avoids triggering provider rate-limiters.

## Filtering and Matchers

Subfinder ships separate whitelist and blacklist filters, plus regex variants:

- `-match` (`-m`) keeps only subdomains that contain the supplied string or list; the list may be comma-separated or read from a file.
- `-filter` (`-f`) drops subdomains matching the supplied string or pattern, useful for excluding known infrastructure that is out of scope.
- `-match-regex` matches output against a list of regular expressions; the list may be passed on the command line or from a file.
- `-filter-regex` negates a regex match, removing output that matches the supplied patterns.

Regex variants are typically the most expressive option on long engagements where the in-scope surface is irregular.

## Rate Limiting

Two rate-limit flags are documented:

- `-rl` sets a global maximum number of HTTP requests per second.
- `-rls` accepts per-provider rate limits in `key=value` format, for example `-rls "hackertarget=10/s,shodan=15/s"`. Per-provider shaping is the recommended approach when a small number of sources are slow or sensitive to bursts.

`-t` controls the number of concurrent goroutines used during active resolution (`-active`/`-nW`).

## Active Mode, Proxies and Resolution

By default subfinder is purely passive. The `-nW` flag toggles active mode so that only actively-resolved subdomains are returned. Active mode also unlocks two additional flags:

- `-oI` includes the resolved IP address for each probed subdomain in the output.
- `-t` controls the concurrency of the resolution workers, with effect only in active resolution.

For organisations that egress through a forward proxy, `-proxy` configures an HTTP proxy to be used with subfinder. Inside the flag, the placeholder takes the form `--proxy <proxy-host>:<port>` with no scheme prefix, and the scheme is left to the underlying proxy library.

The `-r` and `-rL` flags configure the resolvers used by the resolution modules, allowing operators to point subfinder at trusted DNS infrastructure rather than the system resolver. The `-ei` flag excludes resolved IPs from the output entirely.

## Output and Pipeline Integration

Subfinder is designed to slot into recon pipelines:

- `-o` writes discovered subdomains to a file.
- `-oJ` produces JSONL output, which is straightforward to parse with `jq`, Python, or other ProjectDiscovery tools.
- `-oD` writes per-domain output files into a directory and is intended to be combined with `-dL` (a list of input domains).
- `-cs` (JSON mode only) includes the source that contributed each subdomain in the output, useful for trail attribution.
- `-silent` reduces output to only the discovered subdomains, ideal for piping into other tools.

The tool also supports `-config` and `-pc` to read configuration from a YAML file and a provider-configuration file respectively. The provider configuration is where API keys and per-provider settings live. STDIN support enables `subfinder` to consume a domain list produced by a previous tool in the pipeline.

## Comparison Context

The source material provided does not present a head-to-head comparison with competing tools, so an apples-to-apples comparison is outside the scope of this article. As a general positioning note in the broader reconnaissance ecosystem, subfinder is typically framed as the passive-discovery counterpart to active scanners in the recon workflow. Tools such as amass and assetfinder share overlapping goals but differ in architecture, source coverage, and licensing terms. Readers evaluating tooling should consult each project's own documentation directly, since provider lists, output formats and rate-limit behaviour vary between implementations.

## Operational Notes for Operators

A few practical notes that apply when subfinder is used in production:

- Authorisation still applies. Passive queries are issued to third parties, but using them against systems the operator does not own or has not been authorised to test can create legal and operational exposure. Always confirm scope before running.
- Wildcard DNS can produce long lists of false positives. Subfinder's wildcard elimination helps, but a sanity check against the configured resolver remains good practice.
- API keys for paid providers should be stored and rotated through a secrets manager rather than committed to the provider configuration file.
- Combine subfinder's stdout with `httpx`, `nuclei`, or `naabu` to pivot from subdomain discovery to service fingerprinting and template-based checks, respecting the rate limits of each downstream tool.

## References From The Project Documentation

The following anchor points inside the official repository are referenced from this article:

- Repository home: https://github.com/projectdiscovery/subfinder
- Features section: https://github.com/projectdiscovery/subfinder#features
- Install section: https://github.com/projectdiscovery/subfinder#install
- Usage section: https://github.com/projectdiscovery/subfinder#usage
- API Setup section: https://github.com/projectdiscovery/subfinder#api-setup
- Library section: https://github.com/projectdiscovery/subfinder#library


#subfinder #projectdiscovery #subdomain_enumeration #reconnaissance #bug_bounty #golang