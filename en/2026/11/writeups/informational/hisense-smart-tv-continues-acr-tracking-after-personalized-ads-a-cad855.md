# Hisense Smart TV Continues ACR Tracking After Personalized Ads Are Disabled

![Hisense Smart TV Continues ACR Tracking After Personalized Ads Are Disabled](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hisense-Smart-TV-Found-Tracking-What-Users-Watch-Even-With-Personalized-Ads-Turned-Off-1.webp)

## Executive summary

A test of a Hisense 55U65QEVS running VIDAA U09.60 found that turning off personalized advertisements did not stop the television from performing automatic content recognition (ACR). Instead, the background service HamService continued to analyze audio and transmit fingerprints to advertising firm Nexxen while content was playing.

The issue appears to involve two separate controls. Personalized-ad settings address ad personalization, while the Enhanced Viewing Service governs a broader viewing-data and ACR function. As a result, users who disable personalized advertising may still have viewing activity collected and associated with a device identifier.

This is an informational privacy and data-governance concern, not a conventional vulnerability. The supplied research does not identify a CVE, attacker-controlled exploitation path, or system compromise. It also examines only one television in the UK market, so the findings should not be generalized to every Hisense model or VIDAA release without verification.

## What the research observed

The tested television used HamService to analyze sound taken from its audio decoder. According to the supplied analysis, this path can include audio delivered through HDMI devices such as game consoles and set-top boxes. The television's room microphone was not identified as the source of the analyzed audio.

During playback, the observed behavior included:

- Analysis of approximately four one-second audio windows per second.
- Processing across 72 frequency bands.
- Transmission of a 90-byte audio fingerprint approximately every 2.7 seconds.
- Inclusion of a device ID, timestamp, app name, and input number in captured messages.

The fingerprint is not a conventional playable recording. It is intended to support comparison against known audio or content references. The researcher tested this mechanism using the soundtrack of *Big Buck Bunny*. Across 20 captured messages, approximately 88.5% of the bits matched the test fingerprint, compared with about 55% for unrelated audio.

Nexxen did not return a match for the test film. The television did, however, log a documentary match during a separate viewing session. These observations support the conclusion that the traffic carried content-linked information, but they do not establish the accuracy or consistency of content identification across all programming.

## Why the advertising control was insufficient

The central concern is not that ACR is a newly introduced attack. It is that personalized-ad consent and Enhanced Viewing Service consent govern related but distinct purposes. Disabling ad personalization did not suppress the observed ACR fingerprinting traffic.

That difference can create a misleading privacy outcome. A television may no longer provide tailored advertising based on a user's apparent preferences while still transmitting data that a matching service can use to infer what is being watched. Combined with a device identifier, timestamp, app name, and input number, those fingerprints could reveal or help reconstruct viewing habits over time.

Potential disclosures include:

- Programs viewed through broadcast television or connected applications.
- Content played through HDMI devices such as consoles and set-top boxes.
- The active application and selected input.
- Viewing times and activity patterns.
- A persistent or pseudonymous identifier associated with the television.

Viewing histories may expose interests, routines, subscription usage, and sensitive or embarrassing content. The supplied material does not show that the fingerprints can be reversed into original audio, used to steal credentials, execute code, or compromise another device.

## The separate Enhanced Viewing Service control

On the tested UK model, the documented opt-out requires two related changes:

1. Go to **Settings → Support → Disclaimer and Privacy → Data Sharing, Privacy and EULA**.
2. Clear **Agree to Enhanced Viewing Service** and save the change.
3. Go to **Settings → System → Advanced Settings → Enhanced Viewing Settings**.
4. Confirm that **Enable Automatic Content Recognition** is off.

No special access is required to change these settings.

After consent was withdrawn, HamService closed its connection to Nexxen. No outbound packets from the service were observed during the following minute while a menu screen was displayed. This provides limited evidence that the controls can stop the relevant outbound connection.

The test did not establish whether the opt-out remained effective during normal video playback, after a reboot, or after a firmware update. The supplied context also contains no vendor statement or evidence that an update fixes the behavior.

## Scope and limitations

The only confirmed configuration in the available research is:

- **Vendor:** Hisense
- **Model:** Hisense 55U65QEVS
- **Platform/version:** VIDAA U09.60
- **Market tested:** UK

No broader affected-model list, firmware branch, or regional scope is available. The result should therefore be treated as a confirmed behavior in one tested configuration rather than proof of a universal Hisense issue.

The research also does not demonstrate interception of the encrypted connection, compromise of Nexxen, misuse of the device ID, or exploitation by an unauthorized third party. The privacy impact arises from the television's transmission of content-related data to its intended advertising infrastructure and from the mismatch between the two consent controls.

## Expert insight

This finding illustrates why privacy settings should be assessed by the data flow they govern rather than by the label shown in the interface. “Personalized ads,” “data sharing,” and “automatic content recognition” may appear adjacent in a television's menu, yet they can control independent processing stages.

For organizations and researchers, the practical lesson is to inspect traffic and settings together. A dark television screen or an absent ad is not evidence that viewing-data collection has stopped. Conversely, the controlled disappearance of the Nexxen connection after opting out is a meaningful signal, although the short observation window leaves questions about playback, persistence, and update behavior unresolved.

The strongest security concern is therefore transparency and consent: a user who reasonably interprets the advertising control as ending content-related tracking may continue to generate fingerprints without that expectation. Whether this behavior violates a particular law or contractual commitment would require facts not supplied in the research, including the applicable disclosures, consent language, jurisdiction, and data-retention terms.


#Hisense #SmartTV #Privacy #ACR #Nexxen #VIDAA