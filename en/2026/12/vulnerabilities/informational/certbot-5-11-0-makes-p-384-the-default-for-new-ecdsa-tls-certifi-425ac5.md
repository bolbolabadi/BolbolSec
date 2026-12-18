# Certbot 5.11.0 Makes P-384 the Default for New ECDSA TLS Certificate Keys

![Certbot 5.11.0 Makes P-384 the Default for New ECDSA TLS Certificate Keys](https://gbhackers.com/wp-content/uploads/2026/12/Certbot-5.11.0-Released-with-Stronger-P-384-Encryption-for-TLS-Certificates-Following-NSA-Warning-1.webp)

## Executive summary

Certbot 5.11.0 introduces a cryptographic-default change that affects newly generated ECDSA keys used in TLS certificates. Instead of P-256, Certbot now selects P-384, also known as secp384r1, by default.

The change follows guidance attributed to the U.S. National Security Agency, which no longer recommends P-256 for new deployments. The supplied source does not link to that underlying guidance, so its exact scope and wording cannot be independently verified from the available material.

This release is a cryptographic-hardening update rather than a response to a disclosed software vulnerability. No CVE, active exploitation, or compromise is identified. The main operational concern is ensuring that certificate renewals actually generate the intended keys and that the resulting certificates are deployed at the public TLS endpoint.

## What changed

Before this release, Certbot used P-256 as the default elliptic curve when generating new ECDSA keys for TLS certificates. Version 5.11.0 changes that default to P-384.

P-384 provides a larger classical security margin for the digital signatures used to authenticate a server through its certificate. It does not change the symmetric encryption that protects application data during a TLS session, and it does not make a connection quantum-resistant.

The behavior applies when Certbot issues a new certificate or renews an existing ECDSA certificate without reusing its key. Most users will therefore transition automatically during the next qualifying issuance or renewal.

P-256 remains supported. Administrators whose environments require the older curve can select it explicitly with:

```text
--elliptic-curve secp256r1
```

## Products and versions affected

The product affected by the changed default is Certbot. The new behavior is associated with Certbot 5.11.0, while earlier versions are described as using P-256 for newly generated ECDSA keys.

This is not an exclusive Let’s Encrypt change. The source mentions Let’s Encrypt in connection with certificate issuance, shorter certificate lifetimes, and separate post-quantum certificate plans, but the new curve default is implemented on the Certbot side.

The effective behavior also depends on the package installed on each system. The source says Certbot maintainers are seeking Canonical assistance to backport the P-384 default into Ubuntu, but it does not identify affected Ubuntu releases or confirm that such a backport is available. A system running an earlier distribution package may therefore continue generating P-256 keys despite the release of Certbot 5.11.0 upstream.

## Why key reuse requires separate handling

A renewal configured with `--reuse-key` retains the existing key rather than generating a new P-384 key. As a result, certificates that rely on key reuse may continue using P-256 until their keys are deliberately replaced.

The source provides the following pattern for migrating a certificate that uses key reuse:

```text
certbot renew --force-renewal --reuse-key --new-key --elliptic-curve secp384r1
```

For multiple certificates, the source recommends adding the relevant certificate name and performing the operation separately for each one:

```text
certbot renew --force-renewal --reuse-key --new-key --elliptic-curve secp384r1 --cert-name YOUR_CERT_NAME
```

Certificate names can be listed with `certbot certificates`. Its output distinguishes RSA from ECDSA but does not identify the elliptic curve, so the certificate itself must be inspected with OpenSSL to determine whether it uses P-256 or P-384.

## Forced renewal and issuance limits

Administrators who want to move a certificate before its scheduled renewal can use:

```text
certbot renew --force-renewal
```

The source warns that forced renewal may trigger certificate issuance rate limits. This makes it unsuitable as an indiscriminate bulk operation and places greater importance on planning and certificate selection.

The release also arrives as Let’s Encrypt moves toward 45-day certificate lifetimes. The source says this transition makes reliable renewal automation more important; it does not indicate that 45-day certificates are already being issued universally or that Certbot 5.11.0 is tied to a specific cutover deadline.

## certonly and deployment considerations

The `certonly` workflow does not generally retain previous key settings. Administrators using that workflow need to pass the desired key options explicitly so that an intended curve or key-reuse behavior is not lost unintentionally.

After renewal, checking only the certificate files written by Certbot is insufficient. The public endpoint should be tested to confirm that it serves the replacement certificate. This is particularly important where a reverse proxy or load balancer terminates TLS: the certificate stored locally by Certbot may differ from the one presented to clients.

## Relationship to post-quantum TLS

P-384 strengthens classical digital signatures, but it is not a post-quantum algorithm. The source separately discusses Let’s Encrypt’s planned post-quantum TLS certificates, targeting general availability for early February 2027 subject to engineering progress and coordination with browser vendors.

That target belongs to a separate effort. It is not a deadline associated with Certbot 5.11.0 and does not indicate that the new P-384 default provides quantum-resistant certificates.

## Real-world impact

The practical impact is primarily compatibility and operational assurance. Relevant risks include:

- An upgrade that appears complete while `--reuse-key` preserves an existing P-256 key.
- Distribution packages that have not adopted the new upstream default.
- Unintended key-setting changes in `certonly` workflows.
- Certificate-issuance pressure caused by unnecessary forced renewals.
- A local certificate that changes without the public endpoint serving it.
- Clients or systems that still require P-256 compatibility.

No exploitation context is provided. The source identifies no vulnerability or active attack involving P-256, P-384, Certbot 5.11.0, or Let’s Encrypt certificates. P-256 use is not presented as an immediate exploit path, and the change is not described as an emergency requirement to replace every existing certificate.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=certbot-5-11-0-makes-p-384-the-default-for-new-ecdsa-tls-certifi-425ac5)

#Certbot #P384 #TLScertificates #ECDSA #Cryptography #Let’sEncrypt