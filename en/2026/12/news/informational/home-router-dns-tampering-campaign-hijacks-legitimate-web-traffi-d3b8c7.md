# Home Router DNS Tampering Campaign Hijacks Legitimate Web Traffic Across Affected Networks

![Home Router DNS Tampering Campaign Hijacks Legitimate Web Traffic Across Affected Networks](https://securityboulevard.com/wp-content/uploads/2026/08/generated-image-2.png)

## Executive Summary

CNCERT, supported by the Cyberspace Administration of Dongguan Municipality and NSFOCUS Fuying Security Lab, identified a DNS-tampering campaign affecting some home routers and other home-networking devices. According to the December 2, 2026 risk alert, attackers modified DNS server settings on compromised routers, causing connected smartphones, computers, and other clients to resolve legitimate domains through rogue infrastructure. The resulting redirects exposed users to pornographic and gambling content, intrusive advertising, suspected phishing pages, fraud, and potential account theft.

The alert reports that the affected routers had weak administrator passwords on their management interfaces. Investigators suspect that attackers first compromised a device already connected to the home network, then used those credentials to access the router administration interface and alter its DNS configuration. This sequence remains a forensic hypothesis rather than a confirmed exploit against a named product or firmware release.

By June, CNCERT had monitored dozens of DNS servers offering malicious resolution and web servers supporting abnormal redirection. The reported volume exceeded hundreds of millions of malicious DNS resolutions per day, while the daily number of unique domestic IP addresses affected peaked at more than 700,000. These figures represent observed resolution and address impact; they do not establish the number of compromised households or routers.

## Campaign Timeline

- **June 2026:** CNCERT began identifying cases in which home users were redirected to illegal websites after connecting to a Wi-Fi network associated with a compromised home router. During the period observed by CNCERT, the number of malicious DNS resolutions exceeded hundreds of millions per day, and affected domestic IP addresses peaked at more than 700,000 unique addresses per day.
- **December 2, 2026:** CNCERT, with support from the Cyberspace Administration of Dongguan Municipality and NSFOCUS Fuying Security Lab, published a risk alert describing the DNS tampering, affected behavior, and recommended checks for compromise.

The supplied sources do not identify an earlier start date for the campaign, a later end date, or a specific incident date for each affected network.

## Targets and Geographic Reach

The reported targets were users of some home routers and related home-networking devices. The affected client population included smartphones, computers, and other devices that obtained DNS settings from the compromised router. The alert indicates that multiple devices sharing the same Wi-Fi network could exhibit the same abnormal redirection behavior, suggesting a network-level control point rather than an isolated browser compromise.

The reported peak of more than 700,000 unique domestic IP addresses affected per day identifies the activity as extending beyond a single router or household. However, the sources do not provide a detailed geographic breakdown beyond the use of the term “domestic IP addresses.” The involvement of the Cyberspace Administration of Dongguan Municipality indicates a Chinese institutional response, but it should not be interpreted as proof that every affected network was physically located in Dongguan or elsewhere in China.

## Malware and Infrastructure

No malware family, executable payload, file hash, command-and-control system, or specific router exploit is identified in the supplied sources. The described campaign instead relies on unauthorized administrative access and persistence through altered router configuration.

The attackers reportedly changed the router’s DNS server settings so that connected clients received rogue resolver addresses. Legitimate domain requests could then resolve to attacker-selected IP addresses. The alert further states that redirection instructions returned by the relevant destination servers could induce clients to open illegal or fraudulent pages.

The infrastructure observed by CNCERT included:

- Dozens of DNS servers specifically providing malicious domain-resolution services.
- Web servers that provided abnormal redirection services.
- A resolution volume exceeding hundreds of millions of malicious DNS resolutions per day.
- A peak of more than 700,000 unique domestic IP addresses affected daily.

These are infrastructure categories and aggregate measurements rather than individual indicators of compromise. The sources do not publish resolver IP addresses, malicious domains, web server addresses, URL paths, port details, or other reproducible blocking indicators.

## Attack Mechanism

Forensic investigation reportedly found weak administrator passwords on the management interfaces of affected routers. The suspected attack chain was:

1. An attacker compromises a device already connected to the home network.
2. The attacker uses weak or reused administrator credentials to access the router’s management interface.
3. The attacker changes the router’s DNS server configuration.
4. Clients obtain the rogue DNS configuration through DHCP and begin resolving legitimate domains through malicious infrastructure.
5. Users are redirected to unwanted, fraudulent, or phishing-related pages.

This method does not require a software vulnerability. It depends on administrative exposure, weak credentials, and insufficient separation between ordinary client devices and router management access. The source context does not establish whether the router administration interfaces were exposed to the internet, whether default credentials were used, or whether the initial endpoint compromise involved malware. It also does not support claims of firmware exploitation, router-to-router propagation, or ISP-side compromise.

## Attribution Assessment

The supplied sources do not name a threat actor, criminal group, or malware family. The attack is associated operationally with CNCERT’s investigation and the support of the Cyberspace Administration of Dongguan Municipality and NSFOCUS Fuying Security Lab. Those organizations are reporting and analyzing the activity; the sources do not attribute it to them.

**Attribution confidence: Low.** There is no actor signature, language-based attribution, malware lineage, infrastructure history, or campaign declaration linking the activity to a named group. The evidence supports attribution only to an unattributed operator or operators using compromised routers and malicious DNS infrastructure.

## Defensive Significance

DNS tampering can make a legitimate website appear to have been compromised even when the website itself remains intact. Because multiple devices on the same network may receive DNS settings from the router, this pattern can serve as an important detection signal. The visible endpoint DNS address is not conclusive when the router uses DNS proxy mode: the client may display the router’s local address while the router sends upstream queries to a malicious resolver.

The campaign’s principal impact is redirection of users rather than direct interception of arbitrary traffic content. The sources do not indicate that attackers decrypted traffic, modified router firmware, or maintained a general-purpose man-in-the-middle platform. Nevertheless, directing users to convincing phishing or fraud pages can lead to credential theft and financial loss. The reported scale also creates a broad disruption risk because malformed DNS resolution can interfere with ordinary connectivity checks and normal web access.

## Detection and Verification

Affected networks may show several of the following indicators:

- Legitimate websites redirecting to pornographic, gambling, advertising, phishing, or fraud pages.
- The same abnormal behavior occurring across multiple devices connected to one Wi-Fi network.
- Router DNS values that differ from the expected ISP-assigned or explicitly trusted resolvers.
- Unfamiliar DNS server addresses in endpoint Wi-Fi details, connection details, or network-adapter settings.
- On Windows systems, unusual DNS entries visible through `ipconfig /all`.

The router’s upstream DNS configuration must be checked directly in settings such as “Internet Settings,” “Network Parameters,” “LAN Settings,” or “DHCP Server.” IPv4 and IPv6 settings should also be reviewed where applicable. Endpoint symptoms should be compared with the expected baseline for the network.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=home-router-dns-tampering-campaign-hijacks-legitimate-web-traffi-d3b8c7)

#DNSTampering #HomeRouterSecurity #NetworkSecurity #WeakCredentials #ThreatIntelligence