# RevStealer Masquerades as a Free Claude AI App to Harvest Credentials and Wallets

![RevStealer Masquerades as a Free Claude AI App to Harvest Credentials and Wallets](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Hide-RevStealer-Malware-in-Fake-Claude-AI-App-to-Steal-Passwords-and-Crypto-Wallets.webp)

## Overview

Attackers are using a fake Claude AI desktop application to distribute RevStealer, a Windows information stealer. The package is advertised as **“Claude Opus 5 Free Desktop”** and arrives as an archive of roughly 101 MB through GitHub repositories and game-cheat-themed websites.

The lure offers two routes to potential victims: it presents itself as free access to paid AI capabilities, while also fitting the pattern of unauthorized or modified gaming tools offered through familiar download channels. No exploit against Claude, Anthropic infrastructure, or an official installer is described in the available intelligence.

Running the counterfeit application does not produce the expected chat interface. Instead, it deploys malware in the background, giving the user the misleading impression that the application merely failed to start.

## How the malware deploys

The counterfeit app is built with Electron, the framework also used by legitimate desktop applications. Its loader checks the computer’s memory, processor, hostname, and graphics hardware before unpacking an encrypted component. It then places that component in a randomly named directory under Windows AppData and executes it in the background.

RevStealer also checks for indicators that it is running in a security researcher’s test environment. It attempts to make Microsoft Defender skip scanning its AppData location, providing responders with a useful behavioral lead when it appears alongside a suspicious download or an unexpected process running from a user directory.

The information stealer targets an unusually broad collection of local and authenticated data:

- Saved browser passwords and browser encryption keys
- Session cookies
- Windows Credential Manager entries
- Password-manager artifacts
- Cryptocurrency wallet data
- VPN and remote-access credentials
- Data from messaging and gaming applications
- Clipboard contents
- Screenshots
- Selected documents

The supplied intelligence does not identify specific legitimate Claude versions, file hashes for the counterfeit package or RevStealer payload, a complete list of targeted wallets, or a patch associated with this campaign.

## Why session theft changes the response

Password changes alone may not fully address a RevStealer compromise. An active session cookie can sometimes be reused to access an account after the victim has already completed authentication, without triggering a new multifactor authentication challenge.

That distinction is important for both individuals and organizations. Browser sessions, VPN profiles, remote-access credentials, cloud consoles, and privileged accounts may all provide a path beyond the victim’s personal accounts. A compromised workstation can therefore become a bridge between personal activity and corporate access.

Some credentials may also remain valid after a password is changed until the service revokes them. Account recovery should consequently address active sessions and application tokens, not only static passwords.

## Cryptocurrency and financial exposure

The malware targets cryptocurrency wallet data, but the available source does not provide a complete inventory of the wallets, applications, or specific artifacts collected. The impact depends on what sensitive material was present on the infected computer.

If a private key or recovery phrase was stored locally, the consequences could extend beyond the infected device. The excerpt discussing wallet remediation is incomplete, so it does not support additional claims about precise wallet procedures.

The campaign also targets clipboard contents and screenshots, which may capture recovery phrases, authentication codes, or other sensitive information without being identified by a conventional file signature.

## Evasion and operational resilience

RevStealer sends stolen information in encrypted records. It can obtain a replacement server address through a Polygon smart contract if its current infrastructure becomes unavailable. This blockchain-based fallback is an infrastructure-resilience feature for the operators, not evidence of a vulnerability in Polygon.

The tasking channel can also deliver additional components. After completing its collection and exfiltration activity, the malware deletes itself rather than remaining resident on the machine.

That behavior creates an important investigative complication. The absence of a persistent RevStealer process or its AppData directory does not rule out compromise. Endpoint alerts, network records, Defender changes, and anomalous account activity may remain after the malware removes itself.

## Campaign context

Cyberint researchers reportedly first observed RevStealer in September 2026 and described the campaign in an October 18 report. The source article was published on November 23, 2026. No named threat actor has been attributed in the supplied context.

A separate fake Claude download campaign used similar impersonation and targeted Microsoft Defender, but it delivered remote-access malware rather than RevStealer. The two campaigns share a theme but are distinct operations and should not be conflated.

The incident is therefore best understood as an impersonation-led malware-distribution campaign rather than a vulnerability in Claude. The supplied technical risk score of 0/100 reflects the absence of linked vulnerability records; it does not represent the possible impact on a successfully infected endpoint.


#RevStealer #Claude_AI #Information_Stealer #Credential_Threats #Social_Engineering #Windows_Malware