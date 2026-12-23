# Demon Cookies: Fake Adobe Sign Lures and a Client-Side Device-Code Trick Against Microsoft 365

![Demon Cookies: Fake Adobe Sign Lures and a Client-Side Device-Code Trick Against Microsoft 365](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261223-c52dd206f3-Fake-Adobe-Sign-Requests.webp/Featuredimage)

## Executive summary

A phishing operation targeting Microsoft 365 accounts is using an adversary-in-the-middle (AiTM) kit that the researchers call **Demon Cookies**, according to research by ZeroBEC as reported by GBHackers on December 23, 2026. The lures impersonate **Adobe Sign** e-signature notifications and are built around a calendar invitation, which causes **Outlook** to display the message as a meeting request rather than as an ordinary link-bearing email.

The most consequential technical detail is not the branding. The kit imitates Microsoft's **OAuth 2.0 device authorization grant** by generating the user code in the victim's browser instead of obtaining it from Microsoft. Per the source, an analyst searching **Entra** for OAuth device grants would therefore find nothing — the challenge has no server-side counterpart in the identity provider's device-code records.

The source contains no CVE identifier, no vendor advisory, and no affected version range. The automated risk scoring supplied with the material rates technical severity 0/100 with the stated reason "no vulnerability records linked — nothing to score." That rating reflects the absence of a scoreable vulnerability record, not an assessment that the described activity is harmless. What is described is an active credential- and session-theft campaign whose scale is not stated.

## The lure and the delivery chain

The campaign is reported to have begun on **December 11, 2026**. The email body is deliberately sparse: the plain text reads only **"e-Sign Delivered."** Two attachments accompany it — a funding agreement PDF and a calendar invitation framed as a payment reminder. The PDF's **"the document"** link and the **"Join the meeting"** button both resolve to the same destination on **noacss[.]pk**.

Because the invitation carries a **VALARM** trigger of **-PT15M**, any client that honours the alarm re-presents the link on **December 13**, fifteen minutes before the purported meeting. This is a second exposure window that does not require the victim to reopen the original message.

The landing page is served at **/esign/secureshare.html**, accepts any email address, and displays a nine-character code. Its **secureshare.js** component references **office_poll.php** on the document host. Once the interaction completes, the victim is moved to a Microsoft 365 lookalike at **98oiukjq[.]f1maimigp[.]com**.

The researchers also describe a parallel branch: an inline comment reading **"DocuSign Blue"** in the script led them to a DocuSign-themed variant that redirected to **JIVS**, characterised in the source as a credential harvester. Adobe and DocuSign are both impersonated here; neither is implicated as vulnerable.

## The device-code deception

In Microsoft's legitimate device authorization grant flow, Microsoft issues the user code, and the code expires after 15 minutes by default. In this kit, a failed request switches the script to a function named **generateCodeClientSide()**. The browser fabricates the code itself and stores it alongside the email address, a status field, and timestamps, with a lifetime of **900,000 milliseconds** — 15 minutes.

When the entered code matches the locally generated value, a pop-up notifies the original window through **postMessage**. Only at that moment does navigation proceed to the Microsoft 365 lookalike. The authors of the research note the operational consequence directly: since Microsoft never issued the code, an analyst hunting for OAuth device grants in Entra will miss the entire challenge. Detection content written against genuine device-code abuse is structurally blind to this kit.

The source reports code-level overlap between Demon Cookies and a separate device-code kit designated **DEBULL**: seven shared function names and eleven shared variable identifiers. ZeroBEC is said to have tied DEBULL to **Storm-2372**-style tradecraft and **GraphSpy** post-exploitation. That attribution and the linkage between the two kits should be treated as claims advanced by the researchers; code reuse or a shared builder is an equally consistent explanation on the evidence presented in the source, and common authorship is not established there.

## Evading content inspection

ZeroBEC counted **eight copies** of the malicious URL distributed across **three MIME parts**. The calendar's **CONFERENCE** field wraps the hostname and path across lines 23 and 24, so a line-by-line URL search misses two of the eight copies. Unfolding content lines in accordance with **RFC 5545** recovers the full URL. Inspection pipelines that scan raw lines without MIME-aware calendar unfolding will systematically under-detect this lure family.

The source adds a second caution: all observed lures use the same **office_poll.php** filename despite leading to different kits. A rule keyed only to that name will merge unrelated campaigns into a single cluster and hide kit-level distinctions.

## Operator infrastructure

The operator panel is labelled **"DEMON v3.5.9 – Cookies Panel."** It is described as a **Flask**/**Werkzeug** application listening on port **8443** and protected by its own six-digit authenticator prompt for operators. The address **94[.]154[.]32[.]198**, which geolocates to **France**, hosted that panel and also appears as the source of the second of two Microsoft 365 sign-ins recorded for the compromised account.

The researchers identified six further panels located in **Turkey, Germany, the Netherlands, Romania, Spain, and Singapore**, but only the French address appeared in this account's logs. A design brief left in the kit's code is cited as suggesting AI-assisted development; the source does not elaborate on that inference, and it should be read as suggestive rather than established.

## Targeted sectors and geographies

The source does not name victim organisations, sectors, or a victim count, and it does not state the campaign's success rate or geographic distribution of targets. The only geographic data points are the locations of the seven operator panels listed above. Any claim about which industries were targeted would be speculation and is not supported by the available material.

## Attribution and confidence

All technical findings trace to a single research source, **ZeroBEC**, reported second-hand by GBHackers. Attribution of the tradecraft to **Storm-2372**-style activity is the researchers' assessment and is relayed here as such — not as an established fact. The headline assertion that accounts were compromised despite MFA is not accompanied, in the supplied text, by per-victim detail on which factor types were in use or how each was defeated. Analysts should treat the mechanics as well-described and the scope as unknown.

## Defender-relevant indicators as reported

| Indicator | Description as reported |
|---|---|
| `noacss[.]pk` | Landing host for both the PDF link and the "Join the meeting" button |
| `/esign/secureshare.html` | Adobe-branded landing page accepting any email address |
| `98oiukjq[.]f1maimigp[.]com` | Microsoft 365 lookalike reached after the code check |
| `94[.]154[.]32[.]198` (port 8443) | Demon Cookies operator panel; geolocated to France; source of a second sign-in |
| `office_poll.php` | Filename referenced by secureshare.js; shared across lures leading to different kits |
| `generateCodeClientSide()` | Function responsible for client-side device-code generation |
| `"DEMON v3.5.9 – Cookies Panel"` | Operator panel label |
| `-PT15M` / `900,000 ms` | Alarm advance and client-side code lifetime, both 15 minutes |

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=demon-cookies-fake-adobe-sign-lures-and-a-client-side-device-cod-cbf403)

#Microsoft_365 #adversary_in_the_middle #phishing #OAuth_device_code #credential_theft #Storm_2372