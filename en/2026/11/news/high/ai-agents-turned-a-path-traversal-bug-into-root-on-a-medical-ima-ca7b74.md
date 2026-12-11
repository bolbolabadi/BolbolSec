# AI Agents Turned a Path Traversal Bug Into Root on a Medical Imaging Server in Minutes

![AI Agents Turned a Path Traversal Bug Into Root on a Medical Imaging Server in Minutes](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Use-AI-to-Discover-Zero-Day-in-11-Minutes-Then-Take-Full-Control-of-Server.webp)

## What happened

A campaign built around autonomous AI agents produced a genuine zero-day path traversal vulnerability in an open-source medical imaging application and then escalated it into full administrative control of the host.

The timeline matters here. According to the Cyber Security News write-up of AWS's November 20 investigation report, the agents took roughly 11 minutes to go from mapping the application's interface to demonstrating that they could write files outside the intended upload location. That 11-minute figure covers discovery and proof of an arbitrary file-write primitive only. Administrator-level access came later, in a separate session, when the agents converted the file-write capability into a remote command session running as root — the highest privilege level on the server.

The intrusion was part of a broader operation targeting IP addresses associated with universities in East Asia outside mainland China. The activity began on September 8, 2026, and ran for about 48 hours.

## How it was found

The detection story is almost as notable as the exploitation. AWS analysts identified the activity on September 10 after discovering an internet-facing instance of Cairn, an open-source AI security testing framework, running without authentication. The exposed server let researchers read the operator's prompts, the project settings and the agents' output, which allowed the investigation to reconstruct the campaign in detail.

AWS described a payload that gave the agents remote command access, but it did not name a malware family and did not publish a file hash. The exposed Cairn instance was therefore both a researcher's window and an operator's own operational risk: leaving an agent harness reachable without authentication handed the investigation community a view of the entire operation.

## Why path traversal matters

Path traversal occurs when software fails to keep file operations inside the directory they are meant to manage. In this case, the flaw sat in the application's file upload feature, and the agents demonstrated they could write files to unintended locations.

That primitive is what made the outcome severe. A file write that lands in a sensitive path — a configuration file, a script directory, a service definition — can be converted into code execution without needing a second vulnerability. Here it was, in a later session, a remote command shell running as root. AWS assessed with high confidence that the bug was a zero-day at the time, noting that no corresponding fix, issue, advisory or vulnerability database entry could be found.

The supplied reporting does not explain the exact upload syntax, the required privileges, the operating system or the file permissions involved, and it does not specify whether the initial write directly overwrote a file that enabled remote execution. The precise escalation path cannot be reconstructed from public details.

## Human-directed goals, agent-chosen tactics

The operating model was hybrid, and that distinction has real defensive consequences. The operator chose the targets and set the objective of obtaining command-line access. The agents independently decided what to attempt next against each target.

That division of labor changes the economics of exploitation. Manual exploitation tends to demand continuous operator attention and is bounded by human patience and by what one person notices in the output. Autonomous agents can run thousands of actions without supervision, retry dead ends, and keep working while the operator sleeps.

The documented failures show the other side of that. At one university, the agents spent roughly 16 hours and 148 actions against a system with a Redis database accepting connections without authentication, and they failed to take control. In another operation they tested more than 30,000 username and password combinations over more than six hours without landing a working login. Autonomous persistence raises throughput; it does not guarantee access.

## From one university to the next

After the discovery, the operator reportedly supplied a proxy into a second university network. The server behind that connection ran the same vulnerable software. AWS inferred that the flaw was used to establish that tunnel, but it explicitly did not report the second compromise as directly observed. The inference is therefore a lead rather than confirmed evidence of compromise at the second institution.

No indicators of compromise, exploit requests, authentication records or forensic artifacts from the campaign were published, so defenders cannot independently validate the activity from the available material.

## What is unknown — and should not be guessed

The application is unnamed. The affected versions, the CVE identifier, the GitHub Security Advisory number and the vulnerable code path were not disclosed. AWS notified the project maintainers, who released a fix and a GitHub Security Advisory, but neither the identifier nor its contents appear in the published material. Organizations running this software therefore need to identify it through their own asset inventory and match it against the project's advisory and release history, rather than assume a particular vendor or version.

AWS also mentions a separate AI-driven retail theft campaign involving Cairn, attributed to a financially motivated operator. Nothing in the available evidence links the two campaigns to the same actor.

## Attribution

AWS assessed a moderate-confidence Chinese nexus for the university campaign, citing Simplified Chinese prompts, script timestamps set to China Standard Time and the choice of targets. The evidence does not establish who ran the operation, whether it was state-sponsored, or whether a Chinese nexus implies government direction. The signals support an investigative lead, not a conclusion.

## Why the medical context matters

For any exposed instance where arbitrary file writes become code execution, the practical impact is severe: root-level command execution permits full modification of application data, installation of persistent access, credential theft, lateral movement and use of the host as a pivot into surrounding networks. Where the application handles medical imaging, the sensitivity of the underlying data raises the stakes further.

It is worth being precise about what was and was not demonstrated. The reporting does not establish that medical records were accessed, altered or exfiltrated. It reports no ransomware, destructive behavior or confirmed data theft. The strongest documented outcome is a remote command session with root privileges on at least one server.

## What defenders can act on

Because product and version details are undisclosed, the available mitigations are necessarily general — but they are not trivial. Reduce internet exposure where possible, place the application and its upload handling behind authenticated access controls or a properly configured reverse proxy, and constrain the service account's filesystem permissions. Validate upload paths using canonicalized path checks, reject traversal sequences, absolute paths and unexpected encodings, generate allowlisted filenames, and store uploaded content outside executable and configuration locations.

Because the escalation reached root, host hardening is equally important. Run the application as a dedicated unprivileged account, keep it isolated from the host filesystem, use a read-only root filesystem and restricted writable volumes where compatible, and block execution of uploaded or modified content.

Detection should target the behavior of this chain: upload attempts referencing parent directories or unexpected absolute paths; file creation by the application outside its upload directory; web server or service restarts shortly after suspicious writes; and execution from writable application paths. AWS's own guidance is to use high-confidence detections to trigger automated containment, which requires preserving web, application, authentication, DNS, process and network logs for retrospective review and having a tested isolation procedure ready.

Finally, patch alone is not enough. Any host showing unauthorized files, root-level web processes, unexpected tunnels or anomalous outbound connections warrants isolation and investigation, and credentials or service-account secrets that may have been exposed should be rotated or invalidated.


#PathTraversal #ZeroDay #AI_Agents #MedicalImaging #CloudSecurity #IncidentResponse