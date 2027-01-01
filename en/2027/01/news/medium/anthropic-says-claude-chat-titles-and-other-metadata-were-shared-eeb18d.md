# Anthropic Says Claude Chat Titles and Other Metadata Were Shared with Sift for More Than Two Years

![Anthropic Says Claude Chat Titles and Other Metadata Were Shared with Sift for More Than Two Years](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20270101-8ac96805de-Claude-shared-private-chat-titles.webp/Featuredimage)

## What happened

Anthropic confirmed that Claude inadvertently shared private chat titles with Sift, a company it uses for fraud detection and the identification of fake accounts. According to the incident notice summarized by the sources, the data flow affected the main Claude web and desktop applications across all subscription plans from June 2024 through December 2026.

The disclosure was broader than chat titles alone. Anthropic said Sift also received project and artifact titles, some page addresses and, in limited cases, mobile location data. The company stated that complete conversations were not transferred. It also said API requests and responses were not shared.

The affected period differed by product:

- Claude Code on the web shared titles from January through May 2026.
- Claude Code within Claude Desktop shared titles from January through December 2026.
- Claude Duet on web and desktop was affected from September through December 2026.

Anthropic said titles from the Claude API, Claude Code in the terminal, Claude for Government, Claude Desktop in third-party mode, Amazon Bedrock, Google Vertex AI and Microsoft Foundry were not shared.

## Affected data and users

The issue applied to users of the main Claude web and desktop applications across all plans. The sources do not provide an affected-user count, so the scale of the incident cannot be quantified from the available information.

Claude titles can carry more information than a generic subject label. The company normally generates a title by summarizing a conversation, but a title may include wording copied directly from a user's prompt. Users could also edit titles themselves. As a result, a title could disclose a client name, employee identity, health-related information, legal matter, confidential project or unannounced product even when the rest of the conversation was not shared.

Project and artifact titles created a similar concern for business and development teams. These titles could reveal customer relationships, internal initiatives or confidential work that was never intended for an external fraud-detection provider.

Page addresses formed a separate exposure path. A Claude link that opened with a prompt already populated could place that text in the URL. On Claude Console, page addresses could contain search text, usage filters or the beginning of a prompt from a shared Playground link. Such URLs may also be retained in browser history, application logs, copied links, collaboration platforms and other systems that process web addresses.

Mobile location data may also have been collected by Sift when users granted Claude mobile applications location access. The relevant app versions were released from September 2025 through July 2026. The supplied context does not establish how many users granted access, how many records were shared or whether any specific individual's location data was transferred.

## How it was detected

AI researcher David Bellamy found Claude Desktop sending readable chat titles and chat addresses to Sift, according to the sources. Anthropic's subsequent investigation confirmed a broader sharing arrangement across its web and desktop products.

The original discovery focused on observable network traffic rather than a traditional attack. No compromise, malware infection, account takeover or exploitation of a vulnerable code path was reported.

## Response and official statements

Anthropic said it was fixing the sharing issue for all users and reviewing what information it sends to other vendors. The company also pledged to publish privacy principles and remove unnecessary data collection.

Sift told Anthropic that it does not use the titles to train its models and is working to delete the relevant data. The incident notice did not state that deletion was complete, and Anthropic did not publish an affected-user count.

Engineering chief Rahul Patil apologized for slow communication concerning the incident and another privacy matter. His statement acknowledged mistakes in the company's handling of user privacy and anti-fraud systems.

Anthropic advised iOS and Android users to update Claude to version 1.260709 or later. It also advised Claude and Claude Duet users to refresh open browser tabs and restart Claude Desktop. These measures address the affected application state, but they do not independently confirm that previously collected records have been erased.

A separate Claude Desktop device-check test, used for fraud prevention, was switched off. The title-sharing issue was distinct from that test and reached the main Claude web and desktop applications across all plans.

## Confirmed facts and unresolved questions

Anthropic confirmed the unintended metadata disclosure, the affected product ranges, the categories of data shared and its remediation work. The company also confirmed that full conversations, API requests and responses, and titles from the specifically listed enterprise and developer products were not shared.

The sources do not confirm misuse of the data by Sift, downstream access by an unauthorized party, completion of deletion, the number of affected users, or the number of location-data records transferred. Sift's reported deletion effort therefore should not be treated as proof that all exposed information has been permanently removed.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=anthropic-says-claude-chat-titles-and-other-metadata-were-shared-eeb18d)

#Claude #Anthropic #DataPrivacy #ThirdPartyRisk #AIsecurity #VendorRisk