# Windows NTLM Signing Hardening Breaks Third-Party Authentication Proxies, SSO and Packaging Tools

![Windows NTLM Signing Hardening Breaks Third-Party Authentication Proxies, SSO and Packaging Tools](https://gbhackers.com/wp-content/uploads/2026/11/32b17535-4f6e-4703-9e71-18f7c81bf8c2-1.webp)

Microsoft has confirmed that Windows security updates released on or after November 10, 2026 can cause authentication failures in third-party applications and devices that rely on NTLM. The first phase of Microsoft's NTLM message-signing rollout, documented in KB5135557, requires Windows clients to negotiate cryptographic message signing for non-anonymous NTLM connections, which exposes malformed TargetInfo handling in affected proxies, SSO products and application packaging tools. Clients now reject such negotiations with STATUS_LOGON_FAILURE. This is an interoperability regression tied to the hardening for CVE-2026-118737 and to the reduction of Windows authentication relay exposure, not a newly exploitable Windows vulnerability. Windows servers still accept unsigned clients during this phase, but Microsoft intends to require signing by default starting in May 2027, which creates a second enforcement horizon for organizations still running legacy NTLM implementations.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=windows-ntlm-signing-hardening-breaks-third-party-authentication-813170)

#NTLM #WindowsUpdate #Kerberos #NTLMRelay #Authentication #MicrosoftSecurity