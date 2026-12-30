# Wyoming Declares State of Emergency After December Cyberattack Waves Steal Citizen and Employee Data

![Wyoming Declares State of Emergency After December Cyberattack Waves Steal Citizen and Employee Data](wyoming-declares-state-of-emergency-after-december-cyberattack-w-b577e6.png)

## Executive summary

Wyoming has declared a state of emergency following a sequence of cyber incidents and third-party disruptions that ran through December 2026 and ended with confirmed theft of personal information. At a press conference on 29 December, state officials said the data loss occurred in an attack on Christmas Day that exploited flaws in web servers and applications. A separate wave on 20 December caused IT system outages, and on 8 December software vendor CGI took systems offline after detecting suspicious activity at its data center, disrupting Wyoming's financial systems.

Officials framed the activity as part of a broader campaign: a coordinated series of incidents and vendor-linked disruptions that affected public sector infrastructure across more than 25 states. Governor Mark Gordon's executive order mobilizes the Wyoming National Guard, directs agencies to coordinate with federal partners, and mandates a full security assessment of the state's technology estate.

The most important technical facts remain undisclosed. There is no CVE identifier, no named vulnerable product or version, no patch reference, no indicator list and no attribution to a threat actor in the public record. What is confirmed is the impact: stolen personal data, disrupted government services, and a rebuild-and-revalidate process that keeps dozens of services offline for an extended period.

## What happened, and when

The reported sequence is as follows. Dates are as given by the source; the state has not published a detailed technical timeline.

| Date | Event |
|---|---|
| 8 December 2026 | Vendor CGI takes systems offline after detecting suspicious activity at its data center; Wyoming financial systems disrupted |
| 9 December 2026 | CrowdStrike notifies Wyoming's Department of Enterprise Technology Systems (ETS) of a mass exploitation event affecting state servers |
| 20 December 2026 | Attack wave causes IT system outages |
| 25 December 2026 | Attack exploiting web server and application flaws; personal information of state employees and citizens stolen |
| 28 December 2026 | Governor Mark Gordon issues executive order declaring a state of emergency |
| 29 December 2026 | Officials hold press conference confirming data theft |

State officials characterized the December 20 and December 25 waves, together with the vendor-linked disruption, as a coordinated series rather than isolated events, and said the same pattern of activity hit public sector infrastructure in more than 25 states.

## Affected systems and users

According to the state's ETS portal, impacted services include:

- The Governor's Office website
- Business registration and filing portals
- Healthcare applications
- Workforce services
- Shared state login and identity services
- More than 30 state agencies, departments, boards and services placed under security evaluation or remediation

Two categories of people are directly affected: state employees and members of the public whose personal information was taken. The state has not specified which data elements were stolen — there is no confirmation of credentials, financial account details, health records or government identifiers beyond the general term "personal information." The presence of healthcare applications on the affected list raises the possibility of health data exposure, but that is an inference from the service list, not a reported fact.

ETS director Jeff Clines stated that some agency applications and public-facing portals were taken offline as a precaution, and cautioned that an offline website is not by itself evidence of compromise. The published list of unavailable services therefore overstates the set of systems actually breached.

Statutory filing deadlines remained in force despite the disruption, with alternative submission procedures offered — shifting a continuity burden onto filers and agency staff.

## How it was detected

Detection appears to have come from outside the state in the first instance. On 9 December, CrowdStrike informed ETS of a mass exploitation event against state servers, indicating that external threat intelligence or telemetry identified exploitation before the state had characterized its full scope. The specific exploit being mass-exploited, and the detection method, have not been disclosed.

The 8 December CGI event was detected by the vendor itself, which then took systems offline. Whether that event is technically connected to the attacks on state systems, or merely concurrent, is not established in the public record.

For the Christmas Day intrusion, the source provides no information on how the data theft was discovered or how long the attacker had access before detection.

## Response

State-level measures described by officials:

- An executive order from Governor Mark Gordon authorizing mobilization of the Wyoming National Guard and directing state agencies to coordinate with federal partners and pursue available recovery funding.
- A mandate for a comprehensive security assessment of the state's entire technology infrastructure to identify and remediate vulnerabilities.
- Rebuilding affected applications on clean infrastructure so that attackers can no longer reach government systems.
- A gating process before any service returns online: comprehensive security evaluation, vulnerability remediation and credential reset.
- Coordination with the Cybersecurity and Infrastructure Security Agency (CISA) and the Wyoming National Guard.

Guidance issued to the public by ETS director Clines: remain vigilant against phishing, monitor accounts for unusual activity, change reused passwords, and enable multi-factor authentication where possible.

Notably absent from the disclosure: patch identifiers, indicators of compromise, detection signatures, any statement on whether the exploited web flaws were known and patched issues or previously unknown, and any attribution.

## Confirmed versus unconfirmed

**Confirmed by state officials:**

- Personal information of state employees and citizens was stolen in the Christmas Day attack.
- The attack exploited flaws in web servers and applications.
- IT system outages occurred on 20 December.
- CGI took systems offline on 8 December after detecting suspicious activity, disrupting state financial systems.
- CrowdStrike notified ETS of a mass exploitation event on 9 December.
- More than 30 state agencies and services are under evaluation or remediation.
- The wider activity affected public sector infrastructure in more than 25 states.

**Stated by officials but not independently verified:**

- That the December 20 and December 25 attacks showed sophistication and speed consistent with the use of AI tooling. ETS director Clines attributed this assessment to the character of the attacks; the specific role of AI — reconnaissance, exploit development, lateral movement, or simply faster operational tempo — was not described, and no technical evidence was published.

**Unknown or unconfirmed:**

- The vulnerability class, affected products and versions, and whether a patch exists.
- The identity or motivation of the attackers; no attribution has been made.
- The exact data elements stolen and the number of individuals affected.
- Whether the CGI incident is technically linked to the state-facing attacks.
- Whether the shared identity services were compromised or only taken offline defensively.

## Official statements

Governor Mark Gordon confirmed that some personal information had been taken. ETS director Jeff Clines said some applications and portals were taken offline out of caution, that an offline website does not indicate compromise, and that each service must pass a security evaluation, vulnerability remediation and credential reset before returning online. Clines also advised the public to watch for phishing and monitor accounts for unusual activity, and described the December attack waves as exhibiting sophistication and speed consistent with AI-assisted operations.

## Expert insight

The disclosure pattern here is as instructive as the incident itself. Wyoming has confirmed a data breach, named the affected service categories, and described its recovery gating in detail — while disclosing nothing about the vulnerability that was exploited. That gap is not unusual during an active recovery, but it means defenders elsewhere cannot map the campaign to their own exposure. Organizations running public-sector web estates should read the affected-service list rather than wait for a CVE: internet-facing web servers and application tiers were the entry point, and central identity services appear on the impacted list, which is the item with the largest blast radius.

The response sequence described by ETS — rebuild on clean infrastructure, then security evaluation, then vulnerability remediation, then credential reset, with each service gated individually — is a defensible pattern for an environment where persistence is assumed. It is also slow, and the state has acknowledged as much. The trade-off between restoring service and guaranteeing a clean rebuild is the central operational tension in this incident.

The claim of AI-assisted attack sophistication should be treated as an official characterization rather than a technical finding. It may reflect genuinely accelerated exploitation, or it may reflect the tempo of a mass campaign against many states simultaneously. Without published indicators, the distinction cannot be tested.

The multi-state scope — more than 25 states, per officials — reframes this from a single-state emergency to a sector-wide exploitation event against public sector infrastructure. The 9 December notification from CrowdStrike suggests commercial threat intelligence had visibility into the campaign before at least one victim did, which is a meaningful argument for intelligence-sharing arrangements that reach state and local government, not just large enterprises.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=wyoming-declares-state-of-emergency-after-december-cyberattack-w-b577e6)

#Wyoming_cyberattack #web_application_exploitation #government_cybersecurity #data_breach #incident_response #public_sector_security