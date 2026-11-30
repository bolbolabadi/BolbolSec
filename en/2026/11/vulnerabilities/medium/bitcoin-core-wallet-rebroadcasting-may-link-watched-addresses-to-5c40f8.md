# Bitcoin Core Wallet Rebroadcasting May Link Watched Addresses to Node IPs

![Bitcoin Core Wallet Rebroadcasting May Link Watched Addresses to Node IPs](https://gbhackers.com/wp-content/uploads/2026/11/6b80bf3f-3734-4dc4-b15d-76ae1972c2ed-1.webp)

Bitcoin Core’s wallet rebroadcast behavior can expose a metadata signal that associates a public Bitcoin address with a node operator’s IP address. The issue affects both hot and watch-only wallets and does not reveal private keys or prove ownership of an address. Although a probe transaction may cost an estimated $0.18 to $0.34 in transaction and relay fees, practical exploitation also requires network-observation infrastructure and remains vulnerable to false positives. The strongest documented mitigation is `-walletbroadcast=0`, with operators accounting for its effect on automatic transaction announcement.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=bitcoin-core-wallet-rebroadcasting-may-link-watched-addresses-to-5c40f8)

#BitcoinCore #WalletRebroadcasting #MetadataLeak #BitcoinPrivacy #NetworkPrivacy #BlockchainSecurity