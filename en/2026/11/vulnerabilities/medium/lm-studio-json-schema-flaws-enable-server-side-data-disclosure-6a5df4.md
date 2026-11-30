# LM Studio JSON Schema Flaws Enable Server-Side Data Disclosure

![LM Studio JSON Schema Flaws Enable Server-Side Data Disclosure](lm-studio-json-schema-flaws-enable-server-side-data-disclosure-6a5df4.png)

Two related vulnerabilities in LM Studio’s JSON schema handling can expose sensitive information through unauthenticated server/API requests. CVE-2026-133989 permits server-side request forgery through insufficiently validated schema-reference URIs, while CVE-2026-133991 exposes sensitive details in schema-validation error messages. Both are fixed in LM Studio 0.4.16. The documented impact is confined to confidentiality, but exposed installations may allow attackers to retrieve internal or local resources under the service account and chain these weaknesses with other vulnerabilities.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=lm-studio-json-schema-flaws-enable-server-side-data-disclosure-6a5df4)

#LMStudio #SSRF #InformationDisclosure #JSONSchema #CVE2026133989 #CVE2026133991