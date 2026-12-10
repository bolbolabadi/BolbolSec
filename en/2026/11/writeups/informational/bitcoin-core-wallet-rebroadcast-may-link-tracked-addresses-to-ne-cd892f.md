# Bitcoin Core Wallet Rebroadcast May Link Tracked Addresses to Network Identifiers

![Bitcoin Core Wallet Rebroadcast May Link Tracked Addresses to Network Identifiers](https://cybersecuritynews.com/wp-content/uploads/2026/11/Bitcoin-Privacy-Flaw.webp)

## Overview

A reported privacy weakness in Bitcoin Core's wallet transaction-rebroadcast behavior could expose a link between a publicly visible Bitcoin address and the network identifier of a node tracking that address.

Bitcoin Core contributor Abubakar Sadiq Ismail reported on November 25 that the linkage could be induced with a small payment costing approximately 18 to 34 cents, depending on the address type and the Bitcoin price used in the report. His test identified the correct node in 30 out of 30 attempts on a private regtest network. The supplied context does not establish how reliably the technique works on Bitcoin's live network or provide a complete estimate of the operational cost required to monitor and analyze network traffic.

This is not a cryptographic break, a private-key disclosure issue, or a method for stealing Bitcoin. The potential exposure is the association of a wallet address with an IP address or, in some configurations, a Tor identity.

## How the wallet can reveal a tracked address

Bitcoin Core can rebroadcast unconfirmed transactions to help keep payments visible across the peer-to-peer network. The reported weakness concerns wallet rebroadcast behavior extending to incoming payments associated with addresses loaded into the wallet.

That distinction matters. A node may reveal that it recognizes a receiving address even when the wallet operator neither created nor initiated the payment. The behavior can therefore expose information about a watch-only wallet that holds no spending keys.

The reported method relies on an observer being able to distinguish the relevant wallet's rebroadcast from ordinary transaction relay by other nodes. It also requires the observer to associate that advertisement with the node's network address. The context does not specify the validation heuristic, observation window, peer requirements, false-positive rate, or precise mechanism used to complete that attribution.

## Why the headline cost needs context

The reported figure of approximately 18 to 34 cents, described in the cluster summary as less than 35 cents, covers the small transaction and its associated fee. It does not include the cost of continuous peer-to-peer monitoring, historical transaction collection, analysis, infrastructure, or the effort needed to turn an IP-address match into a meaningful identity.

The 30-of-30 result was obtained on a private regtest network using standard Bitcoin Core software, five wallets, and six trials. On Bitcoin's live network, transaction visibility, the behavior of other relaying nodes, and network topology may make the source of a rebroadcast less distinct. The available evidence therefore supports the existence of a privacy concern, but not a precise live-network success rate or a complete cost model.

## Who and what may be affected

The reported behavior is associated with the Bitcoin Core wallet, not with every Bitcoin Core node. A node that operates without a wallet and does not load the relevant address is not described as vulnerable through this specific mechanism. Normal transaction relay by a node without the tracked address should not be conflated with wallet-driven rebroadcast.

Exposure can also occur in several indirect configurations:

- A watch-only Bitcoin Core wallet that tracks an address without holding private keys.
- Sparrow in Bitcoin Core mode.
- Specter Desktop configurations that load a Bitcoin Core wallet.
- Shared wallet services, exchanges, or other platforms that monitor many addresses through Bitcoin Core.

The supplied context does not identify affected versions of Bitcoin Core, Sparrow, or Specter Desktop. It also provides no CVE. The affected-version boundary therefore remains unestablished, and it would be inaccurate to assume that all historical releases—or only particular current releases—are affected.

## What the result does—and does not—identify

A successful match identifies a node or service that tracks an address. It does not automatically identify the person or organization controlling it. The node could belong to the wallet owner, a watch-only operator, a shared platform, a custodial service, or another party monitoring the address on the owner's behalf.

Likewise, an IP address may represent a residential connection, a NAT gateway, VPN endpoint, hosting provider, or other shared infrastructure. Converting that network identifier into a verified person generally requires additional corroboration. The risk is therefore best described as de-anonymization or metadata linkage rather than conclusive identity attribution.

## Tor and the remaining exposure

Using Tor while also maintaining direct connections to public peers may not protect the node's public IP address because the direct connection can still expose it. A Tor-only configuration may avoid that public-IP linkage, but it can associate the Bitcoin address with the node's Tor identity instead.

Tor therefore changes the identifier at risk rather than eliminating the broader linkage problem. Operators evaluating privacy properties should distinguish between hiding a public IP address and preventing correlation of a tracked wallet address with any stable network identity.

## Software response and operational implications

The documented immediate mitigation is the Bitcoin Core option `-walletbroadcast=0`. It prevents the wallet from announcing transactions through its normal wallet-rebroadcast path. The trade-off is that the wallet also stops making the first announcement for outgoing payments, requiring those transactions to be broadcast separately.

Developers reportedly discussed making automatic rebroadcast of incoming payments opt-in. That is a prospective design change, not a confirmed completed fix in the supplied context. The report also notes that a narrower proposal would not necessarily close every related path, leaving uncertainty about the completeness of the longer-term approach.

For security teams, this is primarily an exposure-management issue rather than a conventional intrusion alert. Relevant checks include identifying Bitcoin Core processes with wallets enabled, determining whether `-walletbroadcast=0` is present, locating watch-only wallets and address-import activity, reviewing Sparrow and Specter Desktop configurations, and noting nodes that combine Tor with direct public-peer connections.

Detection logic should not treat every wallet rebroadcast as malicious. The behavior can be legitimate, and the available information does not define a reliable standalone exploitation signature.

## Expert insight

The important security property here is not whether an attacker can identify a wallet address from the blockchain—that is already public—but whether the wallet creates an additional link to a network-level identity. Automatic rebroadcast changes the trust boundary by turning ordinary payment processing into a potential disclosure channel.

The strongest practical concern is not direct wallet compromise. It is deanonymization of users whose addresses are watched through Bitcoin Core, especially watch-only users who may not realize that address import activates wallet rebroadcast behavior. Shared infrastructure also limits certainty, but does not remove the privacy risk: linking an address to a provider, organization, household, or geographic area may still be sensitive.

Evidence quality remains the main qualification. The successful 30-of-30 regtest result demonstrates the mechanism under controlled conditions, while the absence of live-network measurement prevents a defensible claim about practical success rates, costs, or probability. The issue should therefore be treated as a meaningful but bounded privacy risk rather than a critical wallet-compromise event.


#BitcoinCore #PrivacyLeakage #NetworkAttribution #CryptocurrencySecurity #WalletSecurity