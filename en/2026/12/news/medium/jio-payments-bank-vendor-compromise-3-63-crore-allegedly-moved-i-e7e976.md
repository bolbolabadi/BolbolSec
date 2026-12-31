# Jio Payments Bank Vendor Compromise: ₹3.63 Crore Allegedly Moved in 17 Minutes Over IMPS

![Jio Payments Bank Vendor Compromise: ₹3.63 Crore Allegedly Moved in 17 Minutes Over IMPS](https://imagedelivery.net/UTUutcta8Gy226BTDjWHNQ/20261230-7e53184ff5-Jio-Payments-Bank-Cyberattack.webp/Featuredimage)

## What happened and when

Jio Financial Services disclosed on 30 December 2026, in an exchange filing, that a cyberattack had affected a third-party system relied on by its wholly owned subsidiary, Jio Payments Bank. The filing identifies the vendor as **EpikInDiFi Software & Solutions**, which processed transactions on behalf of the bank's business correspondents — agent intermediaries that used virtual accounts issued by the bank to handle cash withdrawals and commission payments.

Separately, a police complaint cited in media reporting alleges that unidentified attackers moved approximately **₹3.63 crore** across more than **100 unauthorised transfers** in a **17-minute** span on **19 December 2026**, between **2.48 pm and 3.05 pm**, using India's **Immediate Payment Service (IMPS)**.

The company confirmed the vendor incident. It did **not** independently verify the reported amount or the number of transactions, so both figures remain allegations advanced by the complainant rather than audited or company-confirmed numbers.

Two timings appear in the reporting and should not be merged:

- a **17-minute window** during which the disputed transfers are said to have executed;
- a **32-minute interval** measured from the bank's identification of the incident to shutdown of the affected system.

The bank's fraud risk team reportedly attempted to stop the payments while they were in progress. The complaint asserts that transfers continued through the platform during that attempt. The filing does not describe what enforcement options were available at that moment.

## Affected systems and users

The source material does not identify any product, version, firmware level, operating system or application build. The affected surface, as described, is operational rather than version-specific:

- the vendor-side transaction processing platform operated by EpikInDiFi Software & Solutions;
- the network interconnection between that vendor environment and Jio Payments Bank;
- virtual accounts provisioned to business correspondents for cash withdrawal and commission disbursement workflows;
- the IMPS channel as the outbound settlement path for the disputed transfers.

On the human side, the directly implicated parties are the bank's business correspondent agents — the users of the virtual accounts and the disbursement workflows — and the holders of the beneficiary accounts that allegedly received funds. The filing does not disclose how many agents, customers or accounts were affected, whether any customer data beyond transaction initiation was accessed, or whether other customers of the vendor were impacted. Those points are unknown from the available reporting.

## How it was detected

The source does not describe the detection mechanism. What is stated is that the bank identified an incident, that its fraud risk team attempted to intervene during the payment window, and that the affected system was shut down within 32 minutes of identification. Whether detection came from internal monitoring, a reconciliation discrepancy, a partner alert or a customer report is not disclosed.

## The response

Reported as performed by the organisation:

- shutdown of the affected vendor-connected system within **32 minutes** of identifying the incident;
- an attempted intervention by the bank's fraud risk team while the disputed transfers were in progress;
- forensic investigation, root cause analysis and remediation, stated in the filing as complete;
- notification to **CERT-In** and to the **Reserve Bank of India's CSITE** department;
- law-enforcement engagement, with police reportedly tracing proceeds to suspected mule accounts and freezing roughly **₹68 lakh**.

A freeze is a hold, not a recovery. The source does not establish that the bank has reclaimed those funds, and it does not quantify how much of the reported ₹3.63 crore remains outstanding.

Not disclosed, and therefore not confirmable from this material:

- the initial access vector, and whether it has been closed;
- whether the vendor connection has been re-architected, re-authenticated or re-scoped;
- how many transfers were blocked in flight, and whether any were reversed;
- the final unrecovered amount;
- any customer- or agent-level remediation.

## Confirmed versus suspected

**Company-confirmed:** a cyberattack affected a third-party system used by Jio Payments Bank; the vendor is EpikInDiFi Software & Solutions; the affected system was shut down within 32 minutes of identification; forensic investigation, root cause analysis and remediation are complete; the incident had no material impact on the parent company; CERT-In and RBI CSITE were notified.

**Alleged or suspected, not confirmed by the company:** the ₹3.63 crore figure; the count of more than 100 transfers; the 17-minute transfer window and its timing; the hypothesis that attackers gained access to the vendor's system and used its connection to the bank's network to originate transfers toward multiple beneficiary accounts; the tracing of funds to mule accounts and the ₹68 lakh freeze figure.

## Official statements

Jio Financial Services characterised the event as a cyberattack on a third-party system used by its subsidiary, stated that the affected system was shut down within 32 minutes of identification, and said the incident had no material impact on the parent company. The filing did not specify how attackers first gained access.

## Context within the wider trend

The reporting draws several comparisons, none of which imply a connection between the incidents. Public reporting on the **Crédit Mutuel Arkéa** cyberattack also linked a service provider compromise to fraudulent transactions. The **JPMorgan Chase** vendor incident reportedly involved possible exposure of marketing data rather than unauthorised transfers — a reminder that "third-party breach" spans data confidentiality and transactional integrity, and only the latter moves money. In a separate December event, **Bank of India** suspended online fund transfers and blocked new beneficiary additions after detecting suspicious activity in a digital banking transaction flow; that lender described the restrictions as precautionary, whereas here the police complaint describes funds already moved.

The structurally significant detail is the reported failure of an in-progress stop attempt. Detection that exists without an effective enforcement lever on the outbound payment path leaves a real-time rail like IMPS to settle at machine speed.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=jio-payments-bank-vendor-compromise-3-63-crore-allegedly-moved-i-e7e976)

#JioPaymentsBank #third_party_risk #IMPS_fraud #vendor_compromise #payment_security #India_fintech