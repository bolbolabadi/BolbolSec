# pCloud Pass Cyberattack Exposes Limited User Data and Raises Session-Hijacking Concerns

![pCloud Pass Cyberattack Exposes Limited User Data and Raises Session-Hijacking Concerns](https://gbhackers.com/wp-content/uploads/2026/11/pcloud-pass-hit-by-cyberattack-exposing-user-emails-and-triggering-suspicious-login-alerts-6b0a941601be8.webp)

## What pCloud confirmed

pCloud has acknowledged a cyberattack involving pCloud Pass. According to the supplied report, the incident exposed a small number of user email addresses and generated automated “You connected a new device” notifications. The company said it contained the incident quickly and that the activity was limited to pCloud Pass rather than pCloud Cloud Storage.

That is a confirmed security incident, but not yet a fully documented breach. No linked CVE, vulnerable software version, exploit details, or public forensic incident report are available in the supplied material. There is therefore no reliable patch target or affected-version range to identify.

## Suspicious authentication activity

Users reported device connections involving an entry labeled “pd” from IP address 45.131.244.7, which was geolocated to Luxembourg and associated with AS51154 (45.131.244.0/22). Users noted that the range appeared to belong to pCloud’s own infrastructure.

If that attribution is accurate, the requests may have traversed pCloud-controlled infrastructure or infrastructure operating as a proxy. It does not prove that an external attacker operated from the address. Replay of compromised authentication material, misuse of internal systems, and other compromise mechanisms remain possible explanations rather than confirmed findings.

The most important unresolved issue is whether the notifications represented failed login attempts or successful device registrations. In a Reddit statement, pCloud reportedly described them as “login attempts.” Some users with 2FA enabled, however, said the messages indicated successful device registration and asked how a second factor could have been bypassed.

A stolen session cookie or refresh token can allow an attacker to reuse an authenticated session without entering the password or completing a new MFA challenge. Adversary-in-the-middle proxies are one known route for obtaining such material. No evidence in the supplied context links that specific technique to this incident, so it should not be presented as the established attack method.

## No confirmed vault or Cloud Storage compromise

pCloud states that passwords, notes, and other pCloud Pass vault contents are encrypted client-side and can only be unlocked with the user’s Master Password. Under that design, server-side access alone would not expose readable vault contents.

Client-side encryption does not, however, eliminate every downstream risk. If encrypted vault data were copied, attackers could attempt offline password cracking. The reference to the 2022 LastPass breach illustrates that general risk, not evidence that equivalent vault exfiltration occurred here.

pCloud has not confirmed whether any encrypted vault blobs were copied. Claims that pCloud-related files were circulating in darknet Telegram channels are also unverified. Neither claim should be treated as proof of data theft.

There is additional uncertainty over the stated scope of the incident. Some recipients reportedly had only pCloud Cloud Storage accounts, while others described being unable to log in after changing credentials. These are user reports rather than independently verified forensic findings, but they show why the absence of a detailed incident report matters.

## Why the email exposure still matters

Even a limited email disclosure creates a credible phishing opportunity. An attacker could use an affected address to impersonate pCloud and request a password, Master Password, or recovery information. The supplied report states that pCloud does not request Master Passwords or recovery words by email, phone, or chat.

The broader risk is account takeover. Password managers protect credentials for banking, government, email, and corporate systems, so unauthorized sessions may matter more than the initial email exposure suggests. Recent reporting on RevStealer targeting password managers and session cookies reinforces the need to treat unexpected device and token activity seriously, although that ecosystem is not evidence of a direct link to this pCloud incident.

## What remains unknown

Several key questions are still unanswered:

- Whether any authentication event succeeded
- Whether attackers obtained usable session cookies, refresh tokens, or other credentials
- Whether MFA challenges were bypassed or previously completed authentication was reused
- Whether encrypted vault data was accessed or copied
- Whether affected email addresses were obtained from pCloud Pass or another system
- Whether pCloud Cloud Storage was genuinely outside the incident boundary
- The root cause of the attack and the identity or activity of the intruder

Without answers to these questions, severity should be based on demonstrated impact rather than worst-case possibilities. The available evidence supports a limited but consequential incident involving email disclosure and suspicious authentication activity. It does not establish a software vulnerability, general pCloud Cloud Storage compromise, or confirmed theft of vault contents.


#pCloudPass #PasswordManagerSecurity #SessionHijacking #Cyberattack #AccountTakeover #Phishing