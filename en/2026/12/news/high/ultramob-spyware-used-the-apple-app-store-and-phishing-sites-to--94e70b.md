# UltraMob Spyware Used the Apple App Store and Phishing Sites to Target Italian Mobile Users

![UltraMob Spyware Used the Apple App Store and Phishing Sites to Target Italian Mobile Users](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEg3Ij24NZkLaPJ1UFRAK1MPoJWxxMRq3wKSkyEGv14iTp7BwITcBDXPnV_uazWpsc-rMCdxrqHAV60QepErGGJDmBGcIqn9eksw0BeyBBF3mD-w6TOPvemv1XSZgIzFb83IuVptoseaFd_6FlUKMMwfn978yS8uTIa99R5oCVLh3ulSNS0WIPiIQvPvtPmL/s1600/apple-spyware.png)

## Executive Summary

UltraMob represents a commercial mobile-spyware campaign that combined official-app distribution with targeted phishing. According to Osservatorio Nessuno, the operation is attributed to Robco SpA, with MKV Srls serving as the App Store publisher and shared administrative links connecting both entities to surveillance vendor Makrovision Srl.

The iOS implant, MySupport, was published in Apple’s App Store as a mobile-network diagnostic utility. It was listed on March 31, 2026, received regular updates through September, and was removed on October 7 after researchers disclosed its role. Sensor Tower data showed fewer than 5,000 downloads, although that figure represents exposure rather than confirmed infections.

MySupport did not begin surveillance immediately after installation. Activation required both a signed iOS Shortcut and a separately redeemed Pro code. Once activated, the app could use granted permissions to record ambient audio, collect location history, contacts, photos, and videos, and communicate with a command-and-control server over WebSocket. Version 1.1.7 also incorporated a previously disclosed WhatsApp sandbox escape, potentially exposing locally stored chats on vulnerable devices.

The Android component, Smart Scan, was distributed through cloned pages impersonating Italian mobile operators and other public services. It used a fake SIM-verification screen to obtain Accessibility access, then concealed additional permission grants behind a waiting screen. Once installed, the malware could capture audio, images, and screenshots, inspect messages visible in open applications, hide its launcher icon, and interfere with permission revocation or removal.

The operation is serious for targeted victims, but the supplied evidence does not support describing it as an indiscriminate compromise of every device that downloaded MySupport. It also does not establish remote code execution against arbitrary iPhones, self-propagation, a breach of Apple’s review infrastructure, or the identity of the customer that commissioned the surveillance.

## How the iOS Component Was Distributed

MySupport appeared on Apple’s App Store under the name MKV Srls and used the bundle identifier `com.mkv.MobAssistance`. Its listing claimed that it could help users understand network and call problems, display nearby cell towers, and diagnose coverage or signal-quality issues.

That legitimate diagnostic premise helped the app request sensitive permissions through familiar iOS prompts. One function asked users to repeat numbers as an audio test, providing a plausible reason to request microphone access. Features described as removing duplicate contacts or photos offered an explanation for requesting access to the address book and media library.

Researchers examined versions 1.1.4 through 1.1.7. Official distribution and regular updates from April through September 2026 gave the application an appearance of legitimacy, but the surveillance workflow remained gated.

## Selective Activation Through a Shortcut and Pro Code

The iOS activation chain began with a signed iOS Shortcut shared through Apple’s built-in Shortcuts mechanism. A phishing page impersonating Lotto Italia contained a link to a Shortcut that invoked MySupport and extracted a command-and-control URL and an encrypted `deviceID`.

In its default state, the `deviceID` was empty. A request to the C2 URL returned the boolean value `false`, causing the Shortcut to stop. After the user entered a valid Pro code, subsequent executions took a different path, checked that the `deviceID` was populated, and established a C2 connection over WebSocket. The app also sent a unique Apple Push Notification service (APNs) device token, giving the operators an additional way to issue notifications to the device.

The researchers suspect Pro codes were distributed selectively through another channel, such as a phone call or SMS. The exact method used to persuade a victim to install and run the Shortcut remains unknown. This two-stage gate meant that downloading MySupport was insufficient to activate the implant, making the active victim population potentially smaller than the download total.

## Data Collection and WhatsApp Exposure

After users granted the relevant permissions, the reported iOS capabilities included:

- Recording ambient audio, including while the phone was locked.
- Collecting location history, contacts, photos, and videos.
- Establishing a WebSocket connection with the operator infrastructure.
- Receiving an APNs token that supported remote notification delivery.
- Using the WhatsApp sandbox escape included in version 1.1.7 to expose WhatsApp’s local chat database on vulnerable devices.

The WhatsApp capability was not a zero-click attack against an arbitrary device. It depended on an activated MySupport installation, sufficient permissions, and a vulnerable iPhone. Updating iOS to a patched release would block that particular route, but an update alone would not remove MySupport, revoke previously granted permissions, or undo data collection that had already occurred.

## Android Distribution Through Cloned Support Pages

UltraMob’s Android campaign followed a more conventional social-engineering model. The phishing infrastructure included clones associated with Very Mobile, TIM, Vodafone, WindTre, Lyca Mobile, Kena Mobile, an Italian hospital’s medical-records portal, and Lotto Italia.

The cloned mobile-operator pages offered a `Smart Scan` download under the guise of a support utility. Some instructions directed users to disable Google Play Protect, permit installation from unknown sources, and grant Accessibility access. A fake SIM-verification screen supported the latter request.

With Accessibility access, the implant could approve additional permissions while a fake waiting screen concealed the process. Researchers said the Android package `com.smart.scan` could then:

- Hide its launcher icon.
- Capture screenshots, photographs, and audio.
- Read messages visible in open WhatsApp, Telegram, and Messenger conversations.
- Interfere with attempts to revoke permissions or uninstall the application.
- Communicate with the same command infrastructure used by the iOS component and upload data to MinIO object storage.

The supplied context does not identify the affected Android version or versions.

## Infrastructure and Corporate Links

The iOS and Android campaigns shared WebSocket command channels and MinIO object storage. Researchers also traced phishing pages and a Robco test environment to the same server, providing technical evidence that the two components belonged to one operation.

Osservatorio Nessuno attributed UltraMob to Robco SpA and identified MKV Srls as a likely disposable App Store publisher. Both companies reportedly shared an administrator with Makrovision Srl.

These links establish operational and corporate connections, but they do not reveal who commissioned the campaign. That distinction is important in investigations involving commercial spyware: technical attribution can be stronger than attribution of the customer, operator, or individual responsible for selecting targets.

## Real-World Impact

For a successfully activated iPhone, the potential consequences were severe. Ambient recording could expose conversations and other audible activity, while location tracking, contact theft, media collection, and access to locally stored WhatsApp messages could combine into a comprehensive surveillance capability.

The Android implant posed similarly serious risks, with the added persistence-oriented behavior of hiding its icon and interfering with security controls. The use of Accessibility access created a comparatively powerful path for expanding permissions after the initial social-engineering stage.

The scale remains uncertain. Fewer than 5,000 downloads is an upper bound on MySupport exposure, not a confirmed infection count, and researchers did not report the number of devices infected. The evidence also does not show that Apple’s App Store review infrastructure was compromised or that a separate unpatched iOS vulnerability enabled arbitrary-device exploitation.

## Detection and Response

For iOS, defenders can search for the bundle identifier `com.mkv.MobAssistance` and investigate unfamiliar Shortcuts. Reviewing `Settings → Privacy & Security` is especially important for microphone, contacts, photos, videos, and location access. Configuration and identifier searches are more durable than file-hash matching because application contents and infrastructure can change.

For Android, searches for `com.smart.scan` can identify the implant, while enabled Accessibility services should be reviewed for unexpected entries. Administrators can also examine sideloaded applications, hidden launcher icons, unusual support-site visits followed by Accessibility grants, and behavior that blocks permission revocation or uninstallation.

The supplied sources do not provide a complete list of C2 domains, IP addresses, or a definitive method for identifying an unauthorized APNs token. Network retrospective blocking should therefore rely on locally available telemetry and validated infrastructure indicators rather than a supposedly exhaustive list from these reports.


#UltraMob #iOS_Spyware #Android_Malware #Mobile_Security #Commercial_Spyware #Apple_App_Store