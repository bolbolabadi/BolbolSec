# Dify Inner API Default Key PoC Claims Cross-Tenant File Upload Without a CVE

![Dify Inner API Default Key PoC Claims Cross-Tenant File Upload Without a CVE](dify-inner-api-default-key-poc-claims-cross-tenant-file-upload-w-525853.png)

## Overview
A proof-of-concept published through Sploitus asserts a credential-design weakness in Dify, the LLM application development platform. According to the listing, the platform's inner API trusts a hardcoded default API key supplied in the `X-Inner-Api-Key` header. Because that key is deployment-wide rather than tenant-scoped, the PoC claims a caller can obtain an upload URI for an arbitrary tenant and write a file into that tenant's namespace. The demonstrated endpoint is `/inner/api/agent/files/upload-request`.

The provided material does not include a CVE identifier, vendor advisory, CVSS vector, affected or fixed version range, or patch reference. It also reports no exploitation in the wild. The listing's own risk metadata rates technical severity 0/100 because no vulnerability records are linked and assigns an overall severity of informational; that reflects record completeness rather than a confirmed absence of risk. This analysis treats the finding as an unconfirmed but security-relevant claim.

## What the PoC demonstrates
The main script, `pocs/inner_api_default_key.py`, uses Python's `urllib.request` to send HTTP POST requests with the `X-Inner-Api-Key` header set to the claimed default value. It targets `/inner/api/agent/files/upload-request`, handles multipart file uploads, and takes a base URL and tenant ID as arguments. Supporting artifacts include shell execution wrappers such as `run-proof.sh`, captured evidence, reproduction guidance, and CVE submission documentation.

The script runs three stages:

1. **Negative control.** It sends a request with an incorrect key to confirm the endpoint exists and rejects invalid credentials.
2. **Key validation and URI allocation.** It resends the request with the hardcoded default key to obtain an upload URI for the chosen tenant.
3. **File write.** It performs a multipart upload to that URI, demonstrating that a file can be placed in another tenant's namespace.

The script reports PASS/FAIL at each stage and exits with status 0 when the claimed vulnerability is confirmed exploitable. The source demonstrates file write only; no downstream impact beyond that should be assumed.

## Affected systems
- **Product:** Dify self-hosted platform, inner API surface.
- **Versions:** Unknown. The source provides no version numbers, release boundaries, or confirmation of which distributions contain the default key.
- **CVE:** None present in the provided material. The repository includes CVE submission documentation, but no identifier is supplied.
- **Patch:** Unknown. No vendor fix or fixed version is identified.
- **Exposure:** The inner API is typically not internet-facing. Practical risk concentrates on deployments where `/inner/api/*` is reachable from untrusted networks through misconfiguration, reverse-proxy routing, or flat internal networks.

## Root cause and exploit chain
The described flaw combines two design choices. First, the inner API relies on a predictable, shipped default secret rather than a per-deployment value. Second, the key is a deployment-wide bearer credential rather than a tenant-scoped or per-request authorization mechanism. The endpoint accepts a tenant identifier from the request and performs the upload for that tenant without an independent tenancy check, so possession of the shared key is treated as permission to act across tenants.

The attack requires network reachability to the inner API and knowledge of the default key. The key value is not reproduced in the provided material, and tenant IDs may be observable in multi-tenant deployments, though the source does not confirm either point. No prior authentication, memory-safety exploit, or race condition is needed. The PoC automates the full chain from key validation through file upload.

## Real-world exploitability and severity
Analyst assessment: **medium**. The chain is low-complexity and fully automated if the claim holds, but it is unverified and limited by inner-API exposure. No in-the-wild exploitation is reported, and no vendor acknowledgement or independent scoring is available. A medium rating reflects potential cross-tenant integrity impact rather than confirmed active threat.

One data-quality flag is the listing timestamp of 2026-12-21, which is anomalous for typical reporting and should be reconciled before the record is used for tracking.

## Detection opportunities
Useful signals include failed `X-Inner-Api-Key` validation followed by a successful call from the same source, inner-API requests from outside the expected service mesh, and `upload-request` activity referencing tenant IDs that do not match normal caller patterns. Baselines for inner-API upload volume and source-to-tenant pairs can help identify first-seen combinations. Files appearing in tenants without a legitimate agent workflow are also worth review.

## Mitigation
Patch status is unknown. No vendor fix, advisory, or fixed version is identified in the source. The first step is to check Dify's release notes and security channels for an inner-API key change or a tenant-scoped authorization fix, and to treat a release that removes the shipped default as the remediation target. Until such a release is confirmed, a patch should not be assumed.

Interim mitigations include:
- Rotate the inner API key to a strong, deployment-unique random value and verify that the running instance uses the rotated value.
- Restrict `/inner/api/*` at the reverse proxy or firewall so it is reachable only from components that legitimately call it.
- Disable the inner API entirely where it is not required.
- Enforce tenant-scoped authorization at the application layer so a leaked shared key does not by itself grant access to every tenant.
- Inject secrets at deploy time through environment variables or a secret manager rather than leaving defaults in images, Compose files, or Helm values.
- Monitor for failed `X-Inner-Api-Key` validation followed by successful calls, and for `upload-request` activity involving unexpected source-to-tenant pairs.

## Intelligence gaps
Unresolved items include the CVE ID, CVSS score, affected and fixed version ranges, whether the default key exists in all distributions or only specific deployment templates, whether a vendor fix exists, and independent corroboration of the PoC's evidence. Closing these gaps should precede severity-driven prioritization; meanwhile, exposure-reduction measures do not depend on confirming the claim.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=dify-inner-api-default-key-poc-claims-cross-tenant-file-upload-w-525853)

#Dify #default_credentials #tenant_isolation #API_security #proof_of_concept