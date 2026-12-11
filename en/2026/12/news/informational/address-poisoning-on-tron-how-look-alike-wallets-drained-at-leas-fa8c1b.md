# Address-Poisoning on TRON: How Look-Alike Wallets Drained at Least 89 Million USDT

![Address-Poisoning on TRON: How Look-Alike Wallets Drained at Least 89 Million USDT](https://securityboulevard.com/wp-content/uploads/2026/08/generated-image-2.png)

## Background

A fraud technique often referred to as *address poisoning* has been observed at scale against USDT users on TRON. According to research cited by Bruce Schneier on Security Boulevard, attackers identify wallets that repeatedly send payments to a particular recipient, generate a new address whose beginning and ending characters resemble that recipient's address, and seed a worthless transfer from the look-alike address into the victim's transaction history. When the victim later needs to pay the real recipient, they copy the wrong entry and send funds to the attacker instead. Because blockchain transfers are generally irreversible, victims have little or no recourse.

## Attack Mechanics

The campaign does not exploit a software vulnerability, a cryptographic weakness, or a compromised wallet implementation. It exploits how wallet interfaces present transaction history and how users select addresses. The reported pattern is consistent across thousands of cases:

- The attacker locates an established victim-to-recipient payment relationship.
- The attacker generates a new TRON-style address (beginning with `T`) whose first 3-4 characters and last 5-7 characters match the legitimate recipient's address. The most common configuration, 3 matching characters at the start and 5 at the end, accounts for 2,077 of the observed mistaken payments.
- The attacker sends a small or zero-value transfer from the look-alike address to the victim so that the deceptive entry appears in the victim's recent activity.
- The victim, expecting to pay the real recipient, selects or pastes the look-alike address from history.

The median interval between the lure transfer and the mistaken payment is approximately 25 hours. Twenty percent of mistaken payments occurred within one hour of the lure, and 49% within one day, suggesting the attack is most effective while the deceptive history entry is fresh.

## Campaign Timeline and Scale

The research describes a dataset covering roughly three years of activity on TRON. The strict counting rules used by the researchers mean the figures below are a lower bound:

| Period | Mistaken payments | Aggregate value |
|---|---|---|
| 2024 (full year) | 2,155 | 33.9 million USDT |
| 2025 (full year) | 1,247 | 27.6 million USDT |
| 2026 (through November 10) | 449 | 26.9 million USDT |

In total, the dataset captures 3,894 payments of at least 10 USDT from 3,833 victim wallets to 3,817 look-alike addresses. The number of incidents has fallen by roughly a factor of five compared with 2024, but the aggregate stolen value has remained close to the 2024 figure, indicating that a smaller number of high-value mistakes still produces substantial losses.

## Where the Money Is

Losses are heavily concentrated in a small number of large payments. The median loss per incident is 3,200 USDT, but:

- 165 payments of 100,000 USDT or more account for 55.2 million USDT (62% of the measured total).
- 9 payments of 1 million USDT or more account for 21.0 million USDT (24% of the measured total).
- The single largest observed payment was 4,500,000 USDT on March 22, 2024, sent less than a minute after the lure transfer appeared. The same wallet had transferred 5,000,000 USDT to the legitimate address two minutes earlier.

In a separately reported multi-victim TRON case from August 2026, 10.2 million in stablecoins reached the collection wallet, of which 1.8 million USDT was captured by the researchers' strict detection rules.

## Victim Behavior and Recovery

Some victims notice the mistake quickly. In 1,552 cases covering 23.4 million USDT, the victim subsequently sent the same amount to the correct address. These corrective transfers are not recoveries: the original funds remain with the attacker, and the victim's total outflow simply grows. The source notes that Tether froze none of the 3,817 look-alike addresses that received the identified funds, indicating that issuer-level intervention has not been available to victims in this dataset.

## Targeted Sectors and Geographies

The campaign targets retail and institutional users of USDT on TRON, regardless of jurisdiction. The on-chain analysis cited does not segment victims by geography or sector, and the technique is fundamentally tied to address reuse and history-based copying, so any TRON user who copies addresses from their wallet history is a potential target. The research does not identify a specific wallet client, exchange, hardware wallet, or browser extension as the affected surface; the vulnerability is in the user workflow rather than in any named product.

## Infrastructure and Indicators

No malware, command-and-control infrastructure, or exploit kit is involved. The attacker infrastructure consists entirely of on-chain assets:

- TRON-style addresses beginning with `T` whose first 3-4 and last 5-7 characters match a known recipient address that previously received funds from the victim.
- Small or zero-value transfers from these addresses used as "lures" to seed the deceptive entry in victim wallets.
- Collection wallets that aggregate the mistaken payments, sometimes reaching seven-figure USDT balances.

Defender-relevant indicators reported in the source include the prefix-and-suffix matching pattern (most often 3 leading and 5 trailing characters) and the timing pattern (a fresh lure within hours of the mistaken payment, median ~25 hours).

## Attribution

The source material does not attribute the campaign to any named threat actor, group, or jurisdiction. There is no claim of a sponsoring state, criminal brand, or specific operator. According to the available reporting, this is best characterized as an opportunistic, financially motivated fraud pattern executed by an unknown set of operators, with no public confidence assessment on attribution.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=address-poisoning-on-tron-how-look-alike-wallets-drained-at-leas-fa8c1b)

#cryptocurrency #address_poisoning #USDT #TRON #crypto_fraud #blockchain_security