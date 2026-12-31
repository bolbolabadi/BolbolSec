# Coinbase Loses $87.5 Million in Corporate Funds to Solana Deposit Logic Exploit on Christmas Day

![Coinbase Loses $87.5 Million in Corporate Funds to Solana Deposit Logic Exploit on Christmas Day](coinbase-loses-87-5-million-in-corporate-funds-to-solana-deposit-a6b7e5.png)

## What happened

On Christmas Day 2026, attackers exploited a flaw in how Coinbase processes deposits on the Solana network and walked away with an estimated **$87.5 million of the exchange's own corporate funds**, according to a company statement reported by BleepingComputer on 30 December 2026.

Coinbase's account of the mechanism is specific. Within a single Solana transaction, the attackers closed an empty token account controlled by the exchange, re-initialised the identical address under a wallet they controlled, and then sent tokens to it. Coinbase's deposit-processing software checked the balance associated with that address but did not re-verify who owned the account by the end of the transaction. Because the crediting logic matched token balances to addresses rather than to current ownership, the platform continued to treat the address as belonging to Coinbase and credited the incoming transfers as legitimate deposits.

That produced **hundreds of fabricated deposit credits spread across 54 accounts** — credits the attackers could then attempt to withdraw.

Coinbase frames the event as the exploitation of a bug, not an intrusion. Its statement says there was **no unauthorised access to Coinbase systems**, and that the attackers did not obtain credentials or establish a foothold inside the corporate environment. The attack surface was the exchange's interpretation of on-chain state.

## Affected systems and users

- **Affected surface:** Coinbase's internal Solana deposit-processing and crediting pipeline. The Solana network itself is not described as vulnerable.
- **Customer funds:** Coinbase states that no customer funds were impacted and that customer assets are held 1:1.
- **Corporate funds:** the loss is estimated at $87.5 million, which the company characterises as roughly 1% of the $8.6 billion in cash and cash equivalents it reported as of 30 September 2026.
- **Disclosed identifiers:** the source provides no CVE ID, CWE mapping, CVSS vector, patch version, build number or product release identifier. There is no external exposure matrix an outside party could apply to determine whether a given deployment was affected.

## How it was detected

According to Coinbase, **balance monitoring raised the alarm within eight minutes** of the fraudulent activity. Engineers **halted the fraudulent credits within 34 minutes**. During containment, the company says it blocked **$16.2 million in fake deposits** and **reversed another $11 million before withdrawal**.

The source does not reconcile those blocked and reversed amounts against the $87.5 million headline figure, so the net loss after recoveries is not established by the available material.

## The response

Coinbase's published account of its response includes:

- Blocking the accounts involved and stopping the fraudulent crediting.
- Deploying a patch to the deposit-validation logic.
- Adding an automatic safeguard that pauses Solana processing whenever balance discrepancies are detected.
- Sharing technical details with **Crypto-ISAC** and other cryptocurrency exchanges.
- Reporting the incident to the relevant authorities and working with law enforcement to trace and recover the stolen corporate funds.

## Confirmed versus unconfirmed

**Confirmed by the company:** the bug in Solana deposit processing; the estimated $87.5 million loss from corporate funds; the count of 54 accounts and hundreds of fake deposits; the absence of customer-fund impact and of unauthorised system access; the eight-minute detection and 34-minute halt; the $16.2 million blocked and $11 million reversed; the patch, the new processing pause safeguard, and the Crypto-ISAC sharing.

**Attributed by the company but not independently verified in this source:** the entire technical reconstruction, the loss figure, the containment timings and the assurance that no customer funds were affected. There is no third-party forensic report, no on-chain transaction identifiers and no independent corroboration in the material available.

**Not stated anywhere in the source:** who carried out the attack, how the Coinbase-owned token account came to be closed in the first place, whether any fabricated credits were successfully withdrawn before the 34-minute halt, and whether other exchanges have confirmed exposure.

**Reported as background context, previously attributed to Coinbase:** a May 2025 data breach affecting data of nearly 70,000 individuals, with a $20 million ransom demand linked to rogue support agents; a February statement that a contractor gained unauthorised access to data of about thirty customers in December 2025; and, in the week before this disclosure, a breach stemming from the compromise of identity verification provider AU10TIX that exposed customer names, government-issued ID details and links to submitted ID images. These are separate incidents with a different root cause class — third-party and insider data exposure rather than on-chain logic — but they bear on cumulative counterparty and impersonation risk.

## Technical reading

In taxonomy terms, this is a time-of-check/time-of-use and state-association defect. The address functioned as a stable proxy for a trust relationship, when on Solana the address and its owner are separable across the account lifecycle. The exchange validated a balance tied to an identifier while leaving the ownership binding unvalidated at the point of crediting.

Coinbase says the technique had been exercised on the Solana network **since at least May 2025**, which suggests a pattern already observable in the wild rather than a novel research primitive. That framing — reinforced by the decision to circulate detail through Crypto-ISAC and to peer exchanges — implies the exposure is ecosystem-wide: any venue that credits Solana deposits by matching address and balance, without validating current ownership, is a candidate for the same abuse.

## Open questions

The most consequential unanswered question is the precondition: how was a Coinbase-owned account closed in the first place? Whether that relied on a misconfigured close authority, on routine exchange-side account hygiene that left addresses reclaimable, or on something else determines how many other operators share the same exposure. Also unresolved are the net loss after blocked and reversed amounts, whether any fraudulent credits were withdrawn before containment, and whether the technique has since been observed against other targets.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=coinbase-loses-87-5-million-in-corporate-funds-to-solana-deposit-a6b7e5)

#Coinbase #Solana #business_logic_flaw #crypto_exchange #deposit_validation