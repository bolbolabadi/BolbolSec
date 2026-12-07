# Rclone B2 Backend Leaked Account Tokens Through Redirects Until 1.75.2

![Rclone B2 Backend Leaked Account Tokens Through Redirects Until 1.75.2](rclone-b2-backend-leaked-account-tokens-through-redirects-until--f248b6.png)

## What happened

CVE-2026-116196 describes a credential-disclosure chain in the Backblaze B2 backend of **rclone**, the cross-platform file synchronization utility. A user-supplied or third-party `--b2-download-url` host that responds with a redirect was, in vulnerable builds, enough to cause rclone to forward the live B2 `Authorization` token — and, when configured, the SSE-C customer-provided key headers — to an attacker-controlled destination.

The flaw is classified as **CWE-522 (Insufficiently Protected Credentials)** with a secondary **CWE-200** exposure tag, and was patched in rclone **1.75.2** via upstream commit `30009599`. The advisory is also tracked as GHSA-gpw7-77cq-9f72, credited to Nick Craig-Wood (rclone) and VulnCheck.

## Root cause: Go's default redirect policy meets B2 secrets

Two design gaps combined in the B2 HTTP client:

1. **Scheme downgrade was not refused.** Go's `net/http` default `CheckRedirect` strips `Authorization` only on cross-domain redirects; an HTTPS→HTTP redirect on the **same** host was followed silently, with the token appended in cleartext over plaintext.
2. **Backblaze-specific headers were unknown to the standard library.** `x-bz-sse-algorithm`, `x-bz-sse-key`, and the SSE-C MD5 header were treated as ordinary headers and forwarded across redirects regardless of host or scheme.

The vulnerable code path instantiated the B2 client through the generic helper `rest.NewClient(fshttp.NewClient(ctx)).SetErrorHandler(errorHandler)`, inheriting those defaults. The patched path installs an explicit `CheckRedirect`:

```go
var redirectSecretHeaders = []string{
    "Authorization",
    sseAlgorithmHeader,
    sseKeyHeader,
    sseMd5Header,
}
func newClient(ctx context.Context) *http.Client {
    client := fshttp.NewClient(ctx)
    client.CheckRedirect = rest.StripHeadersOnCrossHostRedirectFn(redirectSecretHeaders...)
    return client
}
```

The new policy refuses HTTPS-to-HTTP downgrades unconditionally and scrubs the four protected headers whenever a redirect leaves the origin host. Same-origin, same-scheme redirects still pass through, and harmless headers survive — an upstream regression test pins exactly that surface.

## What an attacker actually obtains

The disclosed material is the most sensitive configuration of a B2 account:

- **B2 `Authorization` token:** typically an account- or application-key-derived capability token whose possession permits arbitrary read/write against the associated bucket(s), including deletion, key listing, and lifecycle changes within the key's scope.
- **SSE-C key material:** disclosure of the customer-provided encryption key plus its MD5 lets an attacker with B2-side ciphertext decrypt stored objects offline. Impact then becomes independent of any later B2 key rotation.

Because the leak happens during a routine download initiated by a legitimate user, the attack is essentially transparent: rclone continues to function and may show no local symptoms unless the attacker tampers with returned bodies.

## Exploitation conditions

The vector is configuration-gated, not a network-position attack:

- The rclone remote must use `--b2-download-url` pointing at a host an attacker controls or has compromised. Users who fetch only from `api.backblazeb2.com` are not exposed by this code path.
- That host must respond with a redirect that lands on a different host (forwarding SSE-C headers) or performs same-host HTTPS→HTTP (forwarding the `Authorization` token in cleartext).

Realistic delivery vectors include copied remote definitions from public tutorials, an accidentally mistyped CDN URL, a compromised CI/CD template, or a "performance optimization" suggestion in a support thread. Because third-party download URLs are a plausible legitimate lever (Cloudflare-style accelerators, regional mirrors), the threat model should treat the value as untrusted regardless of provenance.

A reproducer is published as a Podman image `cve-2026-116196:vuln` plus a PoC image `cve-2026-116196-poc:local`, scoped to the `cve116196lab` network with 2 CPU / 4 GB bounds. The companion Python harness (`poc/poc.py`, `exploit/exploit.py`) is stdlib-only and exits non-zero on observed leakage.

## Affected versions and remediation

| Item | Value |
|---|---|
| Product | rclone |
| Component | `backend/b2/b2.go`, B2 HTTP client |
| Vulnerable range | rclone **before 1.75.2** |
| Fixed release | **1.75.2** (commit `30009599`) |
| Primary CWE | CWE-522 |
| Secondary CWE | CWE-200 |
| Advisory identifiers | CVE-2026-116196; GHSA-gpw7-77cq-9f72 |

Operators should upgrade to rclone 1.75.2 or later. Where a same-day upgrade is not feasible, removing or strictly validating any `--b2-download-url` values on B2 remotes materially reduces exposure. The same redirect-and-strip posture already shipped for rclone's S3, WebDAV and HTTP backends; the B2 client now matches them.

## Server-side detection

A leaked request leaves no rclone-side artifact by default. Detection requires correlating B2 access logs — destination IP recorded against the application key — with the host actually contacted by the client. IP allow-listing at the B2 side is a partial but useful signal because the leak can land on any host the redirect targets.

## Scope notes

The provided intelligence cites only the rclone advisory page, the upstream commit, and a VulnCheck-hosted vulnerability listing; an independent NVD/MITRE record for CVE-2026-116196 was not visible in the source context. The embedded "Risk assessment" line on the source listing scores technical=0/100 and editorial=43/100 because no vulnerability record was crawler-linked. That score reflects collection quality rather than exploitability risk; the technical content in the listing unambiguously describes a reproducible credential-leak chain against rclone versions prior to 1.75.2 whenever a custom download URL is in play.

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=rclone-b2-backend-leaked-account-tokens-through-redirects-until--f248b6)

#rclone #backblaze_b2 #credential_leak #CWE-522 #go_http_client #redirect_security