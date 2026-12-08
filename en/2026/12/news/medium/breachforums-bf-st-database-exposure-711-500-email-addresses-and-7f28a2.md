# BreachForums (bf[.]st) Database Exposure: 711,500 Email Addresses and Argon2 Hashes Surface in December 2026

![BreachForums bf.st Database Exposure: 711,500 Email Addresses and Argon2 Hashes Surface in December 2026](https://gbhackers.com/wp-content/uploads/2026/12/6013b6af-f163-4f93-8d0f-572930b5bc87-1.webp)

# BreachForums (bf[.]st) Database Exposure — December 2026

## Incident Summary

On December 1, 2026, an administrator of a competing cybercrime forum — operating under the alias **diencracked** — claimed responsibility for breaching the current incarnation of BreachForums hosted at **bf[.]st** and publishing what he described as the site's complete database and source code. By December 2, 2026, Have I Been Pwned had ingested the resulting dataset. The leaked material contains roughly **711,500 unique email addresses**, private messages, and registered account records with passwords stored as **Argon2** password hashes, sourced from a **MariaDB** database that also contained **MyBB** user records and administrator activity logs. The reporting cites Dark Web Informer for the actor's statements.

This incident is distinct from the **October 2025** law enforcement seizure of an earlier public-facing BreachForums domain by US and French authorities. Successive versions of the marketplace reuse the brand name while operating on different infrastructure, so aggregated "BreachForums" breach totals across separate reports may measure different things — registered accounts versus all unique addresses found in a dataset.

## What Was Actually Exposed

The figure of 711,500 counts unique email addresses encountered anywhere in the dataset, including inside post bodies and private message content — not the number of registered accounts. Following from that, an address appearing in the leak does not confirm that its owner registered, posted, or otherwise participated, and the presence of an address does not guarantee a corresponding password hash exists.

Three distinct exposure categories emerge:

- **Registered account credentials** — Argon2-hashed passwords stored against MyBB user records.
- **Private message content** — including exchanges with non-registered participants who may not even realise their address is now in a public dump.
- **Administrator activity logs** — present in the sampled MariaDB database.

Each category carries a different risk profile. The first creates a credential-recovery risk. The second creates a credible phishing pretext. The third creates operational intelligence value to interested parties.

## Argon2 Raises the Cost but Does Not Eliminate Risk

Argon2 is a memory-hard password hashing function that materially raises the cost of offline cracking compared with unsalted SHA-1 or MD5 hashes. That relative strength slows bulk recovery and forces attackers toward specialised hardware. What Argon2 does not do is protect weak passwords, short passwords, dictionary-based passwords, or passwords that a user has reused on other services.

Once a hash recovers to plaintext, the password's risk profile depends on reuse elsewhere. Reused credentials become the input of **credential stuffing** — automated replay of stolen username/password pairs against unrelated services. This is the mechanism cited in the reporting chain via the ASOS account-takeover incident, where credentials surfaced in a criminal-adjacent dataset translated into compromise at an unrelated retailer.

The source-code claim, if accurate, would lift the exposure above the credential and content layer. Forum source code can expose additional logic flaws, administrative tooling, and infrastructure details useful both to a rival operator and to law enforcement observers. The reporting flags that claim as unverified, and no initial access vector has been disclosed.

## What Remains Unverified

Open questions that materially affect downstream risk assessment:

- Whether the published release contains the full database or only a sampled subset
- Whether the source-code element is real or performative posturing by the rival forum operator
- The initial access vector — application flaw, stolen administrator credentials, infrastructure compromise, or insider leak
- The snapshot date from which the data was drawn
- The number of registered accounts, which differs from the 711,500 unique-email count

Each of these would change the credential-stuffing tail, the operational exposure of the forum itself, and the relevance of address-only entries to phishing pretexts.

## Practical Risk Profile

For individuals whose addresses appear in the dump:

- Where a password hash exists, the practical risk is primarily credential reuse on other services — not direct use of the forum account itself.
- Where an address appears only in posts or private messages, the practical risk is targeted phishing grounded in real conversation content, generally the highest-conversion pretext available in any dump.
- Confirmation via Have I Been Pwned is a useful exposure checkpoint but does not distinguish between credential-hash holders and address-only appearances.

For the broader ecosystem:

- The dataset is circulating on dark-web-adjacent channels and is being fed into existing credential-stuffing toolchains.
- Argon2 cost shapes which passwords recover first — short and dictionary-based accounts surface earliest.
- Administrator logs create intelligence value for both rivals and observers.

For defensive teams:

- The principal operational signal is credential-stuffing volume spikes against consumer platforms in the weeks following the dataset's distribution.
- Argon2 hashes create a slow-burn curve rather than a sudden credential-stuffing explosion, so monitoring should run over months rather than days.
- The unverified source-code element is operationally the most consequential unknown for the forum itself rather than for end users.

## Separation from the October 2025 Seizure

Reporting on BreachForums over the past year mixes two distinct events: the **October 2025** domain seizure of an earlier public-facing site by US and French authorities, and the **December 2026** rival-actor compromise of the bf[.]st incarnation. Because both events use the same marketplace name while operating on different infrastructure, headline breach totals aggregated across sources are not directly comparable. Distinguishing the two is essential when assessing whether a given "BreachForums" figure refers to registered accounts, unique addresses, or measurement units that have not been specified.


#DataBreach #CredentialStuffing #Argon2 #MyBB #CybercrimeForum #InfoSec