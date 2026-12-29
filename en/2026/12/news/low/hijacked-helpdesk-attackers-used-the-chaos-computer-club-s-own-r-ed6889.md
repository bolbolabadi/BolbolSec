# Hijacked Helpdesk: Attackers Used the Chaos Computer Club's Own Request Tracker to Send Fake Security Warnings to 40C3 Attendees

![Hijacked Helpdesk: Attackers Used the Chaos Computer Club's Own Request Tracker to Send Fake Security Warnings to 40C3 A](http://cms.therecord.media/uploads/hamburg_414c6d3f75.jpg)

## What happened

Ahead of the 40th Chaos Communication Congress (40C3), one of Europe's largest hacker gatherings, an unidentified attacker took control of part of the Chaos Computer Club's communications infrastructure and used it to distribute fabricated security warnings to attendees and past contacts. The congress is a four-day event held at the Hamburg Messe exhibition center and was expected to draw more than 14,000 participants.

The fraudulent messages were written in German and English, according to screenshots that recipients shared online. They asserted that a security threat existed for 40C3 and its attendees, told some recipients not to travel to Hamburg, and urged those already in the city to leave immediately. The emails further claimed that recipients would be refused entry to the event and carried a slogan calling for Palestinian freedom.

According to a report by Recorded Future News published on 28 December, the CCC issued a statement on the Saturday before the congress opened, distancing itself from the messages and describing their content as untrue and the warnings as baseless. The congress began the following day, on Sunday.

## The entry point: Request Tracker

The attacker exploited an unsecured access point in a system known as Request Tracker, which the CCC uses to coordinate events, communicate with speakers and handle support requests. The mass-messaging capability of that system is what turned a single point of access into a large-scale distribution channel: automated messages went out to 5,144 email addresses within the roughly 20 minutes it took organizers to block unauthorized access, and some recipients received multiple copies.

Organizers stopped a further 82,849 emails from being delivered. The CCC's investigation found that correspondence believed to have been deleted was still present in the system, which let the attacker reach people who had contacted the organization at some earlier point, potentially including individuals with no involvement in this year's congress. The source does not break down how many of the 5,144 delivered messages went to current participants versus former correspondents.

## Who was affected

The affected population spans two groups: registered or prospective 40C3 participants who were expecting communications from the CCC, and previous correspondents whose records had outlived their intended lifetime in the tracker. Because the messages originated from the organization's own tooling rather than from an external or spoofed sender, they carried a plausibility that ordinary phishing typically lacks.

No credentials, malware payloads, or attachments are described in the source, and no physical security incident has been reported.

## Confirmed versus unconfirmed

**Confirmed by the CCC:**

- The warnings were fabricated and did not originate from the organization.
- An unsecured access point in Request Tracker was the entry vector.
- 5,144 email addresses received automated messages; 82,849 more were prevented from being sent.
- Unauthorized access was blocked in under 20 minutes.
- The organization has found no evidence of data theft.
- The attacker could send email but could not read previous correspondence or access email addresses or other sensitive data.
- Stale correspondence that was thought to be deleted remained in the system.
- Some recipients doubted the messages and alerted organizers, which aided containment.

**Not established in the available information:**

- The identity and motive of the attacker.
- The precise nature of the unsecured access point — whether it involved weak authentication, exposed administrative functionality, a configuration error, or something else.
- Whether the entry point was internet-facing, how access was obtained, and whether credentials played a role.
- The specific detection mechanism that triggered the 20-minute containment window, beyond the recipient reports the CCC acknowledged.
- Any Request Tracker version, deployment configuration, or vendor advisory. No CVE or vulnerability record is associated with this incident in the available material.
- The exact split of recipients between current congress attendees and prior contacts.

## Detection and response

The public record credits two parallel response threads. First, recipients who questioned the authenticity of the warnings contacted the CCC, giving organizers early warning while the send was in progress. Second, organizers cut off the unauthorized access in under 20 minutes and halted the queued remainder of the campaign — 82,849 messages that never left the system.

The CCC opened an investigation, which it described as ongoing. The club also publicly repudiated the messages, and it had not responded to a request for further comment at the time the report was published.

## Background

Founded in 1981, the CCC is among the largest hacker associations in Europe, with a public profile built on disclosing flaws in government systems, commercial software and biometric identification technologies. That profile makes its communications channels an unusually attractive target for anyone seeking an audience of security practitioners, and it makes the credibility of those channels a asset the organization has to defend.

The available reporting does not name any other affected product or service beyond the CCC's Request Tracker installation, and it does not describe any third-party victim organizations.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=hijacked-helpdesk-attackers-used-the-chaos-computer-club-s-own-r-ed6889)

#Chaos_Computer_Club #Request_Tracker #phishing #misconfiguration #incident_response #40C3