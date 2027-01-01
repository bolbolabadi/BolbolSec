# Foxit Discloses Cross-Tenant Breach of Admin Console and Microsoft Entra Integration Secrets

![Foxit Discloses Cross-Tenant Breach of Admin Console and Microsoft Entra Integration Secrets](http://vulners.com/static/img/thn.png)

## What happened and when

Foxit disclosed that it had been targeted by a coordinated cyberattack affecting Foxit Admin Console. The activity followed reports of mass malicious sign-ins to Foxit PDF SSO applications.

According to Foxit, attackers exploited a cross-tenant authorization vulnerability in Foxit Admin Console and accessed certain customer integration settings and credentials. The company said it was working to contain the incident, monitoring its production systems, and investigating the full scope of the attack.

The supplied report was published on 2027-01-01 and does not identify the exact date on which the intrusion began or when Foxit first detected it.

## Affected systems and users

The confirmed attack path involved:

- Foxit Admin Console
- Foxit PDF SSO applications
- The Microsoft Entra ID app registration used for Foxit single sign-on (SSO) and directory synchronization

The exposed credential was the client secret associated with the app registration used for Foxit SSO or directory synchronization. Foxit also advised customers to revoke older Foxit secrets that were no longer in use.

The number of affected tenants or customers is not disclosed. Nor does the available information establish which customer applications or data were accessed, whether authentication data was exfiltrated, or whether malicious activity remained limited to obtaining credentials.

## How the incident was detected

The disclosed investigation began after reports of mass malicious sign-ins against Foxit PDF SSO applications. Foxit identified a cross-tenant authorization vulnerability in Foxit Admin Console as the exploited weakness.

The supplied context does not describe the vulnerable endpoint, request, or technical conditions required for exploitation. It also does not state whether an attacker needed a valid account, prior authentication, or elevated privileges before crossing tenant boundaries.

Foxit advised customers to search sign-in records for activity associated with the IP address `149.88.98.71`. The presence of this indicator does not, by itself, prove that every sign-in from that address was malicious.

## Foxit's response

Foxit released an emergency hotfix for the Foxit Admin Console vulnerability and said it was containing the incident, monitoring production systems, and investigating its scope. The source does not name the affected release, provide the patched version number, or specify mandatory upgrade steps.

The company also warned that the hotfix does not revoke credentials already issued to affected customer tenants. Its customer guidance therefore includes:

1. Reviewing sign-in logs for activity associated with `149.88.98.71`.
2. Revoking the client secret on the app registration used for Foxit SSO or directory synchronization.
3. Revoking older Foxit secrets that are no longer in use.
4. Pausing directory synchronization.
5. Avoiding the addition of a new secret until further notice.
6. Reviewing the application's permissions and activity.
7. Checking API permissions, admin consent, Microsoft Entra directory roles, and Azure role assignments.
8. Exporting and preserving audit and sign-in logs before their retention period expires.

Foxit also explained that deleting or revoking the secret stops directory synchronization, but SSO sign-in can continue to work unless the enterprise application is separately disabled. This distinction matters because credential rotation alone may not terminate an attacker's access through an existing authenticated session or another authorization path.

## Confirmed cause versus unresolved questions

Foxit confirmed that the attack exploited a cross-tenant authorization vulnerability in Foxit Admin Console. That statement establishes the exploited weakness at a high level and identifies customer integration settings and credentials as accessed.

Several aspects remain unconfirmed:

- The initial access vector
- The vulnerable component and affected version numbers
- The number of affected tenants or customers
- The precise actions performed through compromised integrations
- Whether customer data was accessed or exfiltrated
- Whether additional Foxit products or vulnerabilities were involved

No CVE identifier or linked vulnerability record appears in the supplied context. The absence of version details should not be interpreted as evidence that only certain releases—or no releases—were affected.

## Expert insight

The central risk extends beyond the exposed client secret itself. Once an attacker obtains a valid secret, the practical impact depends on what the associated Microsoft Entra ID application can reach. Broad API permissions, granted admin consent, inherited Microsoft Entra directory roles, or Azure role assignments could allow activity beyond the original Foxit integration.

Foxit's guidance also reveals an important containment gap: patching the Admin Console vulnerability closes the reported authorization flaw, but it does not invalidate existing credentials. Incident recovery therefore requires both software remediation and tenant-side credential and authorization cleanup. Preserving logs before they expire is equally important because Entra audit records, application activity, and directory-sync evidence may be needed to determine whether unauthorized access occurred.

The reported cross-tenant pattern warrants particular attention in multi-tenant environments, where authorization boundaries can connect one customer's administrative configuration to another customer's identity integration. However, the available evidence does not support a conclusion about the scale of customer compromise or the presence of confirmed data theft.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=foxit-discloses-cross-tenant-breach-of-admin-console-and-microso-68032c)

#Foxit #Microsoft_Entra #Cross_Tenant_Authorization #Credential_Exposure #Cyber_Incident #Incident_Response