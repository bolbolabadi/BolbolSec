# LM Studio JSON Schema Flaws Enable Server-Side Data Disclosure

![LM Studio JSON Schema Flaws Enable Server-Side Data Disclosure](lm-studio-json-schema-flaws-enable-server-side-data-disclosure-6a5df4.png)

LM Studio has addressed two vulnerabilities involving the processing of JSON schemas in chat completion requests. Although ZDI assigned both flaws medium-severity scores, their combination of network reachability, no authentication requirement, and potential access to service-account resources makes them relevant wherever an LM Studio server/API is reachable beyond a trusted local user.

The issues were reported to the vendor on June 2, 2026, and disclosed publicly on November 24, 2026. Both were identified through Pwn2Own research, with ZDI crediting Billy (@st424204), Pan Zhenpeng (@Peterpan980927), and Weiming Shi (@bestswngs) of STARLabs SG (@starlabs_sg).

## CVE-2026-133989: JSON Schema Reference SSRF

CVE-2026-133989 concerns the handling of JSON schema references in chat completion requests. According to ZDI, LM Studio does not properly validate a URI before accessing the associated resource. An attacker can therefore direct the server to retrieve a resource and disclose information available in the context of the LM Studio service account.

ZDI scored the issue at 6.8 with the vector `AV:N/AC:H/PR:N/UI:N/S:C/C:H/I:N/A:N`. The vector captures several important properties:

- The attack is reachable over the network.
- Neither authentication nor user interaction is required.
- Exploitation is considered high complexity.
- Successful exploitation can cross a security boundary and materially affect confidentiality.
- The advisory does not claim direct integrity or availability impact.

This is primarily an SSRF-driven information-disclosure issue rather than a general-purpose write or execution primitive. The supplied advisory does not establish that an attacker can modify data, execute arbitrary code, or reliably cause denial of service.

Its significance depends heavily on the environment in which LM Studio runs. If the application can reach internal services, metadata endpoints, loopback interfaces, or files accessible to its service account, an attacker may be able to extract information that is not directly exposed through the intended API. The advisory also describes the flaw as useful in conjunction with other vulnerabilities, suggesting that its impact may be amplified when chained with additional weaknesses.

## CVE-2026-133991: Validation Error Information Disclosure

CVE-2026-133991 is a separate flaw in JSON schema validation error handling. Sensitive information can appear in error messages returned to the requesting client, allowing an unauthenticated remote attacker to disclose information associated with the service account.

ZDI assigned it a score of 5.9 with the vector `AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:N/A:N`. As with CVE-2026-133989, network exploitation requires no authentication or user interaction, but ZDI rates the attack complexity as high. The stated impact is confined to confidentiality, and the advisory likewise says that the issue can be leveraged with other vulnerabilities.

This advisory does not identify the exact sensitive fields that may appear in error responses. Accordingly, it would be speculative to claim that particular secrets, credentials, file contents, or system attributes are always disclosed. What is established is that the validation-error path can reveal information that should not be returned to an untrusted client.

## Exposure Matters More Than the Scores Alone

Both CVEs require high attack complexity according to ZDI, which supports a measured assessment rather than an emergency framing. At the same time, the lack of authentication means that the relevant trust boundary is the network reachability of the LM Studio server/API—not merely whether the interface is normally intended for local use.

The risk is greatest in deployments where the LM Studio API is exposed to a shared network, an untrusted development environment, or another application that can submit chat completion requests. In such configurations, a remote client may be able to exploit schema processing without first obtaining valid LM Studio credentials.

The supplied material does not provide request examples, affected API paths, operating-system prerequisites, or proof-of-concept details. Those specifics therefore cannot be inferred reliably from the advisories. It is also not possible to establish from the provided context that exploitation is occurring in the wild.

## Fix and Operational Mitigation

Both vulnerabilities are fixed in LM Studio 0.4.16. The supplied context does not enumerate the complete set of earlier affected releases, so a precise lower version bound cannot be confirmed. The established remedy is to upgrade to LM Studio 0.4.16 or later.

For installations that cannot yet be upgraded, limiting exposure of the LM Studio server/API interface reduces the attack surface. Depending on the deployment, this may involve binding the service to loopback, restricting access through a firewall, or placing it behind an authenticated reverse proxy. Such controls can prevent untrusted remote clients from reaching the vulnerable functionality, but they do not repair the underlying URI-validation and error-handling flaws.

## Overall Assessment

CVE-2026-133989 is the more structurally significant of the two findings. Attacker-influenced URI resolution creates an SSRF primitive that can cross network trust boundaries and retrieve resources with the privileges available to LM Studio. CVE-2026-133991 provides a distinct route to information disclosure through schema-validation errors.

Neither advisory claims direct data modification, arbitrary code execution, or denial-of-service impact. Their importance lies in how they expand what an unauthenticated remote client may learn from an exposed installation, particularly when combined with other vulnerabilities. The clearest security significance of the disclosure is therefore the need to remove unauthenticated access to vulnerable schema-processing paths through an update to LM Studio 0.4.16.


#LMStudio #SSRF #InformationDisclosure #JSONSchema #CVE2026133989 #CVE2026133991