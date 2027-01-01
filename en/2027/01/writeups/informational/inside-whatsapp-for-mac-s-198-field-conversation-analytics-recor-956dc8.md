# Inside WhatsApp for Mac’s 198-Field Conversation Analytics Record

![Inside WhatsApp for Mac’s 198-Field Conversation Analytics Record](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261231-dc0a4727a0-WhatsApp-Can-Track-Users_-Relationships.webp/Featuredimage)

## Executive Summary

Symbolic Software examined WhatsApp for Mac version 27.1.19 to determine whether the client can derive sensitive information about a conversation without decrypting its messages. The researchers identified a conversation activity record capable of holding 198 fields and tested 185 inputs with fictional data.

The record can describe behavioral metadata such as message counts, profile views, unread disappearing messages, View Once activity, privacy-setting changes, Chat Lock usage, and call outcomes. Seven reporting routines reportedly share a monthly conversation identifier, creating the possibility of linkage across separate records if the data is later combined.

This is not an encryption bypass or a conventional remotely exploitable vulnerability. The key finding is narrower: the tested client contains an optional mechanism for expressing detailed relationship metadata. Its switch reportedly defaults to off, and the research does not establish that Meta enables it for all users, transmits every field, combines the records in production, or retains them for a particular period.

The practical concern is that end-to-end encryption protects message content while leaving operational metadata potentially visible to the application, its service provider, or an organization that can access device and telemetry data.

## Research Question

The research asks a privacy-oriented question rather than pursuing an exploit: can WhatsApp for Mac infer and record how a relationship develops without reading the encrypted messages exchanged within it?

The distinction matters for threat modeling. Message encryption addresses confidentiality of content, but an application may still process observable actions around that content. A profile visit, an unread expired message, a call, or the activation of a privacy feature can all become data points even when the underlying conversation remains opaque.

## Methodology

Symbolic Software reverse-engineered WhatsApp for Mac version 27.1.19. The researchers located a conversation-analytics record with a capacity of 198 fields and exercised 185 inputs individually using fictional data.

This approach supports a limited but important conclusion: the tested client can construct particular categories of metadata. The use of synthetic inputs reduces the risk of exposing real conversations and makes the observed transformations reproducible within the examined build.

The analysis also covered seven reporting routines that can use the same monthly conversation identifier. According to the supplied research coverage, these routines include call behavior and separate relationship events such as blocking or reporting. The researchers tested the routines independently; they did not verify server-side joining or aggregation of their outputs.

## What the Client Can Record

The 198-field record has a broad schema. The supplied coverage identifies the following categories.

### Contact and conversation history

The record can distinguish whether a participant was already in the user’s contacts when the thread began and whether that participant was added later. It can also represent group size, membership-related replies, archival, deletion, pinning, muting, blocking, and reporting states.

### Interaction and engagement counters

Observed fields include counts of messages sent and received, read and unread messages, marked-read events, reactions, replies, forwards, comments, status views, and status reactions. The schema separates several media types, including audio, documents, GIFs, photos, stickers, text, URLs, and video. It also represents polls, events, and broadcasts.

The field names include `profile_views`, `messages_read`, `messages_unread`, `reactions_received`, and `reactions_sent`, among many others. These counters indicate that the record is not limited to a single interaction statistic; it can model the volume and shape of a conversation.

### Disappearing and View Once behavior

The record can represent how many disappearing messages expired while unread and whether View Once messages were opened. In the example described by the researchers, ten messages set to expire after seven days with only two read produce a record showing eight expired unread.

This does not reveal the message text. It can nevertheless expose whether a recipient opened particular content or left it unattended until expiry.

### Advanced Chat Privacy

In one-to-one conversations, the client can distinguish which participant enabled Advanced Chat Privacy. The schema also records when that setting changed.

Advanced Chat Privacy restricts chat exports and automatic media downloads. The research shows that using the feature does not necessarily prevent the client from recording the fact of its activation or which participant requested it. In other words, a privacy control can influence content handling while remaining observable as a behavioral event.

### WhatsApp Chat Lock

Daily reporting routines can count how many chats a user locked and how often the protected folder was opened. They can also indicate whether the folder was hidden or a secret code was configured. The available fields do not include the code itself or the names of protected contacts.

### Calls and cross-record identifiers

Call-related records can represent missed or declined calls and total call duration. Seven routines reportedly use the same monthly conversation identifier, which means separate records could in principle be associated with one another.

That linkage is a possibility shown by the schema, not a confirmed production behavior. The researchers did not establish that WhatsApp joins these records on its servers.

## Evidence and Interpretation

### What the Researchers Demonstrated

The demonstrated result is that WhatsApp for Mac version 27.1.19 contains code capable of constructing a rich conversation-activity record. The researchers exercised 185 inputs and observed corresponding fields using fictional data. They also documented the use of a shared monthly identifier across seven reporting routines.

The analysis found no break in end-to-end encryption. It also does not identify a conventional vulnerability record, attacker-controlled trigger, authentication bypass, arbitrary code execution, or path for reading encrypted messages.

### What the Research Does Not Establish

Several conclusions commonly associated with the headline claim are not supported by the evidence:

- The record can hold 198 fields, but that is not the number populated for every user or conversation.
- The configuration flag reportedly defaults to off, so universal collection is not demonstrated.
- No evidence shows that every record is transmitted to WhatsApp or Meta servers.
- The research does not confirm that the seven routines are combined in production.
- Retention duration, server-side access controls, and data-subject handling are not established.
- The tested scope is WhatsApp for Mac version 27.1.19; equivalent behavior on other versions and platforms was not verified.
- There is no evidence of active exploitation or exposure of a specific user.

### Analyst Interpretation

Even if only a subset of the fields is populated, the schema creates a broad profiling surface. Relationship behavior may be inferred from combinations rather than from any one counter. A concentrated pattern of calls, profile views, message responsiveness, or use of disappearing messages can be more informative than isolated events.

The shared monthly identifier deserves attention because correlation often matters more than raw collection. Call outcomes and chat behavior may be sensitive in different ways, while blocking or reporting states can reveal a relationship’s state without exposing a conversation. Combining such records would increase the risk of identifying socially or operationally sensitive associations.

The journalistic scenario in the research illustrates this inference risk: a reporter receiving many tips but spending disproportionate time in calls with one source could potentially be singled out even if neither the messages nor the participants’ names appear in the records. It is an illustrative threat model, not evidence of actual surveillance.

## Limitations

The analysis covers one Mac client version and focuses on client-side implementation. That limits any conclusion about deployment prevalence, account configuration, backend behavior, or platform parity. Reverse engineering can also reveal what code is capable of recording without establishing that it records data under production conditions.

The switch being off by default materially reduces the demonstrated exposure, although the supplied context provides no supported user interface for inspecting or controlling it. The source material does not quantify how many users have the option enabled, how records are generated, or whether server-side policy can enable it.

The public reports are dated December 30–31, 2026. Those publication dates and the underlying claims should be independently checked against the original Symbolic Software analysis before they are treated as established production facts. No vendor patch or formal security mitigation is identified in the supplied context.

## Practical Implications for Defenders

For organizations, WhatsApp is an operational-security dependency rather than merely a communications choice. Device telemetry, endpoint monitoring, support tooling, and employee-managed workflows may create additional access to local application behavior. The research does not establish that these controls expose the WhatsApp record in a particular environment, but it raises a concrete question for data-governance reviews: what application metadata can be collected alongside protected communications?

Threat models should distinguish message confidentiality from metadata confidentiality. Encryption can remain technically sound while timing, frequency, contact additions, privacy-setting changes, call patterns, and unread-event counts remain accessible.

The concern is especially relevant to journalists, legal teams, investigators, source handlers, and other groups whose relationship graphs carry sensitivity. In these settings, metadata may reveal as much operationally as message content, even without breaking encryption.

Defenders should also avoid overstating the finding. There is no demonstrated external exploit, no confirmed universal collection, and no proof that all records are correlated in production. The appropriate response is privacy-focused due diligence rather than treating the issue as an active compromise.

## Expert Insight

The important architectural lesson is that “encrypted messaging” does not automatically provide “private relationships.” Encryption protects a payload; applications still need operational data to deliver notifications, synchronize state, support calls, render profiles, and implement disappearing messages. Some of that processing is necessary. The security question is whether the client minimizes it, exposes it to users, controls its transmission, and limits server-side correlation.

The 198-field design is therefore more significant as a map of potential data flows than as a count of facts actually collected. A schema defines what can be expressed. Privacy guarantees depend on which fields are populated, the switch state, transmission behavior, retention, access controls, and whether records are joined.

The strongest unanswered issue is linkage. One-to-one counters may have limited value on their own, while a monthly identifier shared across chat, call, privacy, and moderation routines can support a richer relationship profile. Any future assessment should prioritize evidence of backend transmission and record correlation rather than relying on the number of fields alone.

For defenders, this is best classified as a design and privacy exposure concern. Its real-world severity depends on deployment and configuration, neither of which the supplied context resolves.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=inside-whatsapp-for-mac-s-198-field-conversation-analytics-recor-956dc8)

#WhatsApp #MetadataPrivacy #EndToEndEncryption #ReverseEngineering #OperationalSecurity #DataProtection