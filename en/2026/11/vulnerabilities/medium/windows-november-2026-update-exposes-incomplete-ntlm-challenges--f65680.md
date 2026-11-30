# Windows November 2026 Update Exposes Incomplete NTLM Challenges in SSO and Third-Party Apps

![Windows November 2026 Update Exposes Incomplete NTLM Challenges in SSO and Third-Party Apps](https://cybersecuritynews.com/wp-content/uploads/2026/11/Microsoft-Updates-Break-SSO-and-Third-Party-App-Logins.webp)

Microsoft has confirmed that the November 10, 2026 Windows security update, and later updates carrying the same changes, can disrupt sign-ins through products that generate malformed NTLM authentication challenges. Updated Windows clients now offer NTLM signing by default and reject challenges missing the required MsvAvNbComputerName ( 0x0001 ) or MsvAvNbDomainName ( 0x0002 ) TargetInfo attributes. The result is authentication denial of service affecting some authentication proxies, SSO tools, third-party applications, and packaged applications, while Kerberos-based services remain unaffected. The preferred response is a vendor correction or migration to Kerberos; Microsoft documents a temporary ClientAllowUnsignedNtlm registry workaround that reduces protection against relay and modification attacks.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=windows-november-2026-update-exposes-incomplete-ntlm-challenges--f65680)

#Microsoft_Windows #NTLM #SSO #Authentication #Patch_Tuesday #CVE-2026-118737