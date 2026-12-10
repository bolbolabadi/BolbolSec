# Bitcoin Core Wallet Rebroadcasting May Link Watched Addresses to Node IPs

![Bitcoin Core Wallet Rebroadcasting May Link Watched Addresses to Node IPs](https://gbhackers.com/wp-content/uploads/2026/11/6b80bf3f-3734-4dc4-b15d-76ae1972c2ed-1.webp)

## Executive summary

Bitcoin Core can periodically rebroadcast unconfirmed transactions that its wallet recognizes, including incoming payments received by a watch-only wallet. According to the supplied report, this activity occurs on a reported 12-to-36-hour rebroadcast window and differs from ordinary mempool relay behavior.

That difference creates a privacy leak: an observer able to monitor transaction propagation and associate it with network addresses may infer that a particular node tracks a particular Bitcoin address. The result can link public blockchain activity to a node’s IP address without exposing private keys or demonstrating control of the address.

Researcher ismaelsadeeq estimated a transaction and relay cost of $0.18 to $0.34 per probe. That figure excludes the infrastructure required to observe Bitcoin traffic and correlate rebroadcast behavior with node addresses, so it does not represent the full cost of practical surveillance.

This is a metadata-disclosure and deanonymization issue rather than a wallet-compromise vulnerability. No CVE or affected Bitcoin Core version range is identified in the provided intelligence.

## How the metadata leak works

Bitcoin Core normally does not reannounce a transaction to a newly connected peer when that transaction is already in the node’s mempool. Wallet-initiated rebroadcasting behaves differently: it can cause the node to announce a recognized transaction again during the periodic rebroadcast window.

An attacker may use that behavioral difference as a probe. A transaction associated with a target address can be created or selected, and the attacker can then examine how nodes propagate it. A node that recognizes and rebroadcasts the transaction may reveal that its wallet tracks the associated address.

The resulting relationship is between:

- A publicly visible Bitcoin address.
- The IP address or network identity of a node monitoring that address.

It is not proof that the node operator owns the wallet or controls its private keys. A watch-only wallet, exchange, custodial service, analytics provider, or another third party may perform the monitoring.

## Why the reported probe cost is incomplete

The estimated $0.18 to $0.34 cost covers the transaction payment and relay fee, but not the cost of running or obtaining Bitcoin network-observation infrastructure. It also does not account for the work required to distinguish wallet rebroadcasts from ordinary relay behavior and associate a transaction event with a source IP address.

The inexpensive transaction can therefore lower the marginal cost of testing addresses, but the headline figure understates the operational cost of building a reliable mapping system.

## Test results and reliability limits

On Bitcoin Core’s local regression test network, the researcher reportedly matched all 30 addresses to their corresponding nodes across six trials, with five target wallets per trial. This demonstrates the signal under controlled conditions.

It does not establish a 100% success rate on Bitcoin’s public network. The source describes false-positive scenarios in which ordinary relay behavior resembles wallet rebroadcasting. For example, a node that previously dropped a transaction may later receive and relay it in a way that looks similar to a wallet-initiated rebroadcast.

Public-network accuracy, attribution reliability, and the minimum infrastructure needed for sustained observation therefore remain uncertain.

## Affected wallets and configurations

The underlying behavior is associated with Bitcoin Core wallet rebroadcasting. The supplied report identifies the following potentially affected configurations:

- Bitcoin Core hot wallets.
- Bitcoin Core watch-only wallets.
- Sparrow when using its Bitcoin Core integration mode.
- Specter Desktop when using Core watch-only descriptors.
- Liana when configured with a `bitcoind` backend.

No specific affected Bitcoin Core releases are named, and no CVE is provided. The behavior should therefore be evaluated across configurations that support wallet rebroadcasting rather than treated as a vulnerability confined to a documented release range.

## Why common privacy assumptions are insufficient

Using a watch-only wallet or keeping private keys on another system does not prevent this signal. The disclosure arises from normal wallet behavior rather than access to a wallet database, credentials, or private keys.

The `-privatebroadcast` option protects the initial announcement of a transaction, but the report states that periodic wallet rebroadcasting does not follow the same private path. It is therefore not a complete mitigation by itself.

Running Tor alongside ordinary Internet connections also leaves a gap because rebroadcast traffic may reach clearnet peers. Restricting a node to Tor or I2P prevents this behavior from directly revealing a clearnet IP, although observers able to identify the node’s onion or I2P identity may still associate it with monitored addresses.

## Proposed upstream changes

Bitcoin Core pull request #36482 proposes limiting transaction rebroadcasting to transactions newly added to the mempool. This could reduce visibility for transactions that remain in the mempool.

The proposal would not eliminate the leak in every case. If a transaction leaves the mempool and is later reaccepted, the node may still rebroadcast it. The discussion also considered making rebroadcasting of incoming payments opt-in, allowing recipients to avoid automatically announcing payments they did not originate while preserving manual rebroadcast capability where needed.

## Practical impact

The main risk is targeted surveillance and weakened separation between public blockchain activity and network operators. An observer with sufficient visibility may determine which nodes watch particular addresses and reveal relationships among wallets, exchanges, custodial services, and infrastructure operators.

The issue is particularly relevant to organizations that monitor many addresses. Correlation can expose their monitoring infrastructure and position within the Bitcoin network. Even when the identified party is a service rather than an individual, that distinction does not remove the operational privacy risk.

The issue does not directly enable theft, private-key extraction, or spending from a wallet. Its severity is therefore best understood in terms of metadata exposure, attribution risk, and the feasibility of correlating addresses with network identities.


#BitcoinCore #WalletRebroadcasting #MetadataLeak #BitcoinPrivacy #NetworkPrivacy #BlockchainSecurity