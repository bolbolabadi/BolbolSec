# subjack: DNS Takeover Scanner for CNAME, NS, MX, SPF and AXFR Exposures

![subjack: DNS Takeover Scanner for CNAME, NS, MX, SPF and AXFR Exposures](subjack-dns-takeover-scanner-for-cname-ns-mx-spf-and-axfr-exposu-9b2bca.png)

## What subjack is

subjack is a DNS takeover scanner written in Go. It takes a list of domains, resolves their DNS records concurrently, fingerprints the hosting services behind those records, and reports hosts whose DNS configuration points at a third-party resource that has expired, been deleted, or can be claimed by someone else. When such a resource is claimable, an attacker who registers it can effectively redirect traffic, influence mail handling, or hijack certificate issuance for the affected hostname.

The upstream project describes it as designed to scan a list of domains concurrently, and it explicitly warns that results should always be double-checked manually to rule out false positives. That caveat is central to understanding the tool: subjack produces *candidates*, not confirmed takeovers.

## What it detects

subjack covers a broad set of dangling-DNS conditions:

- **CNAME takeovers** — dangling CNAMEs pointing to unclaimed third-party services.
- **NS delegation takeovers** — expired nameserver domains and dangling cloud DNS zones (Route 53, Google Cloud DNS, Azure DNS, DigitalOcean, Vultr, Linode).
- **Stale A records** — A records pointing to dead IPs on cloud providers (AWS, GCP, Azure, DigitalOcean, Linode, Vultr, Oracle).
- **Zone transfers (AXFR)** — misconfigured nameservers leaking entire zone files, with nameserver hostname bruteforcing.
- **SPF include takeovers** — expired domains referenced in SPF `include:` directives, enabling email spoofing.
- **MX record takeovers** — expired mail server domains enabling mail interception.
- **CNAME chain takeovers** — multi-level CNAME chains where an intermediate target is claimable.
- **SRV record takeovers** — SRV records pointing at expired or registrable domains.
- **NXDOMAIN registration** — non-existent domains that appear available to register, confirmed via RDAP.

## Installation

Building from source requires Go:

```bash
go install github.com/haccer/subjack@latest
```

Prebuilt binaries for Linux, macOS and Windows are also published on the project's releases page, which is useful on small VPS instances where compiling would be slow.

## Basic usage

```bash
subjack -w subdomains.txt -t 100 -timeout 30 -o results.txt -ssl
```

This reads a wordlist of subdomains, raises concurrency to 100 threads, waits up to 30 seconds per connection, writes findings to `results.txt`, and forces HTTPS when talking to the target service.

### Flag reference

| Flag | Description | Default |
|---|---|---|
| `-d` | Single domain to check | |
| `-w` | Path to wordlist of subdomains | |
| `-t` | Number of concurrent threads | `10` |
| `-timeout` | Seconds to wait before connection timeout | `10` |
| `-o` | Output results to file (use `.json` extension for JSON output) | |
| `-ssl` | Force HTTPS connections (may increase accuracy) | `false` |
| `-a` | Send requests to every URL, not just those with identified CNAMEs (recommended) | `false` |
| `-m` | Flag dead CNAME records even if the domain is not available for registration | `false` |
| `-r` | Path to a list of DNS resolvers (one IP or `host:port` per line, falls back to `8.8.8.8` on failure) | |
| `-ns` | Check for NS takeovers (expired NS domains + dangling cloud DNS delegations) | `false` |
| `-ar` | Check for stale A records pointing to dead IPs (may require root for ICMP) | `false` |
| `-axfr` | Check for zone transfers (AXFR) including NS bruteforce | `false` |
| `-mail` | Check for SPF include and MX record takeovers | `false` |
| `-srv` | Check for SRV record takeovers (adds ~28 DNS queries per domain) | `false` |
| `-v` | Display more information per request | `false` |

Note that the takeover-specific checks are opt-in. A plain invocation focuses on CNAME analysis; NS, stale A record, AXFR, mail and SRV detection each require their respective flag.

### Stdin support and pipelines

subjack reads domains from stdin, so it chains cleanly with subdomain enumeration tooling:

```bash
subfinder -d example.com | subjack -ssl -o results.json
cat domains.txt | subjack -t 20 -o results.txt
```

Using a `.json` extension on the `-o` path switches the output format to JSON, which is the practical choice when findings are being fed into a triage script.

## Nameserver takeover checks in depth

With `-ns`, subjack performs two distinct classes of nameserver checks.

**Expired NS domains.** subjack checks whether any of a domain's nameservers have themselves expired and are available for purchase. If an attacker registers such an expired nameserver domain, they can take full control of DNS for the delegating domain — pointing records anywhere, intercepting email, and issuing certificates for delegated hostnames.

**Dangling NS delegations.** Here the domain's NS records point at a cloud DNS provider, but the hosted zone behind that delegation has been deleted. subjack queries each nameserver directly for an SOA record to determine whether the zone still exists.

## Practical notes on accuracy

Several flags trade speed for confidence. `-a` sends requests to every URL rather than only hosts that already showed a CNAME, which the upstream project marks as recommended. `-ssl` forces HTTPS and may improve fingerprinting accuracy. `-m` widens the net by flagging dead CNAME records even where the target domain is not currently available for registration — useful for finding resources that are merely dormant, but noisier.

Stale A record checks (`-ar`) may require root for ICMP, and SRV checks (`-srv`) add roughly 28 DNS queries per domain, which is noticeable at scale. `-r` lets you supply your own resolver list and falls back to `8.8.8.8` when a resolver fails.

## How it compares to alternatives

The broader tooling landscape divides into categories, and subjack sits in the mass-scanning one. Compared with a single-domain, browser-oriented takeover tester, subjack's advantage is throughput: Go-based concurrency, wordlist input, stdin pipelines and JSON output make it well suited to running across an entire asset inventory. Compared with generic subdomain enumerators, it goes one step further by fingerprinting the resolved service to determine whether the referenced provider resource is still claimable. Compared with dedicated zone-transfer or DNSSEC auditing utilities, its AXFR and NS checks are part of the same pass rather than a separate tool in the workflow. The trade-off is that subjack is deliberately broad: it will report candidates across many record types, so manual validation remains a required step in the pipeline.

## Where subjack sits in a workflow

A practical pattern is to enumerate broadly, then narrow with subjack, then verify by hand. Use `subfinder` or an asset list to produce candidate hostnames, pipe them into subjack with the takeover-specific flags enabled for the asset types you care about, output JSON, and then confirm each candidate by resolving the record, checking the provider fingerprint, checking registration status through RDAP, and verifying whether the provider would actually honour a new claim. Cloud providers may impose registration, account, billing or organization-verification requirements that make a hijack impractical even when a resource looks claimable.

[Full story](http://127.0.0.1:8090/en/tool.php?slug=subjack-dns-takeover-scanner-for-cname-ns-mx-spf-and-axfr-exposu-9b2bca)

#subjack #DNSTakeover #PenetrationTesting #CybersecurityTools #CloudSecurity #DNS