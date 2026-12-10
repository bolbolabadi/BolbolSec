# Vmcloudoor: A Linux Backdoor That Hides Inside Alibaba, Tencent and Huawei Cloud

![Vmcloudoor: A Linux Backdoor That Hides Inside Alibaba, Tencent and Huawei Cloud](https://cybersecuritynews.com/wp-content/uploads/2026/11/Vmcloudoor-Malware-Could-Let-Hackers-Secretly-Control-Linux-Cloud-Servers-and-Steal-Sensitive-Files.webp)

## A backdoor that dresses as your cloud management agent

Most Linux intrusions announce themselves. A implant drops a binary, a cron entry appears, an odd outbound connection opens. Vmcloudoor, a newly documented Linux backdoor uncovered by researchers at Exatrack during a threat hunting session, does the opposite: it tries to look like the infrastructure that is supposed to be running on the machine.

The implant targets virtual machines hosted on Chinese cloud platforms, primarily Alibaba Cloud, with Tencent Cloud and Huawei Cloud also in scope. When it starts, it checks which cloud it is running on by looking for known folders and running processes associated with each provider's management agent. Based on what it finds, it selects a matching disguise:

| Environment | Adopted process name |
|---|---|
| Alibaba Cloud | `AliyunSysAssist` |
| Tencent Cloud | `YunJingSysAssist` |
| Huawei Cloud | `UniAgentSys` |
| Unrecognized / fallback | `kworker/0:2H` |

The fallback case is the most instructive from a detection standpoint. When no cloud-agent fingerprints are present, the implant copies itself into the memory-backed directory `/dev/shm/.ov2/` and names its process `kworker/0:2H`, a string shaped to resemble a Linux kernel worker thread. It then renames its own process to match, so a quick glance at a process listing shows what appears to be normal kernel scheduling infrastructure rather than a user-space implant running from a pseudo-filesystem with no on-disk binary.

Researchers describe the tool as deliberately precise about concealment. The broader pattern is not new. The Auto-Color Linux backdoor and BPFDoor attacks observed against telecom networks both involved malware copying the names and folders of trusted server processes. Vmcloudoor extends the technique into cloud environments, where an administrator has every reason to expect agent processes to be present.

## Two modules, one of them never recovered

The implant is built in two parts. Exatrack recovered only the "helper" module, which carries the persistence logic, the disguise, and the command-and-control polling. A second module referred to as "Core" is responsible for executing commands received by the operator and was not obtained by the researchers.

That gap matters analytically. Anything the Core module does beyond receiving and running commands remains unverified, and its on-disk artifacts and persistence hooks are uncharacterized. The absence of evidence in the recovered helper is not evidence of absence in Core, which is one reason remediation for a confirmed host is better handled by rebuild than by in-place cleanup.

## A dead drop built on legitimate cloud storage

The command channel is the technically notable part of this design. Rather than connecting to a server operated by the attacker, the malware polls an Alibaba Cloud storage bucket for task files addressed to one specific machine.

The request path is constructed from a machine fingerprint combined with a five-minute time window. In normal operation the object does not exist and the storage service answers with an HTTP 404 error. When the operator wants the implant to act, a task file is placed at the derived path and the service responds with HTTP 200. The malware never checks HTTPS certificates, which removes a layer of inspection that might otherwise surface an anomalous trust chain and allows the channel to tolerate interception without raising an error on the implant.

Three design consequences follow directly from that architecture.

**Traffic blends into legitimate cloud usage.** Requests are made against a public cloud service endpoint. A firewall or EDR rule written around known-bad command-and-control infrastructure has little to work with here, because real workloads talk to cloud storage constantly. Blocking this path is difficult precisely for the same reason it is effective.

**The beacon looks like a failure.** The steady state is a repeating 404. In proxy logs, a host that generates regular not-found responses against object storage resembles a misconfigured application rather than an implant awaiting instructions. A 404 pattern is not an alert on any reasonable baseline.

**Tasking is individually addressed.** Because the path derives from a per-machine fingerprint, the operator can target a single host and cannot accidentally broadcast a command across every implanted machine. That keeps campaign-level fingerprinting low and supports deliberate, host-specific operations.

The source notes a similar blending approach in BPFDoor attacks, where malware copied trusted server processes to remain inconspicuous in telecom networks.

## What the operator can actually do

Each task carries a type number, and the documented set is small but consequential:

- **Type 1** — execute a command on the host. This is interactive control: binary execution, credential harvesting, lateral movement, data staging, and interference with the host's own logging and security tooling.
- **Type 2** — push a file onto the machine, giving the operator dropper and tooling deployment capability.
- **Type 3** — upload a file from the machine to an attacker-chosen address.
- **Type 9** — collect a machine inventory, including hostname, user name, operating system, kernel version, processor type and memory.

Type 9 is reconnaissance rather than impact, but it is directly actionable for an attacker: the collected facts are exactly what is needed to select a matching exploit payload and to separate a high-value target from a low-value one.

File transfers must reference a full path and remain under 100 MB. That caps the size of any single exfiltration but not the aggregate: a large dataset can be split into a sequence of sub-100-MB transfers, and nothing in the described protocol appears to throttle the number of tasks issued.

The headline framing of this story is file theft, and that capability is real. The more consequential property is the combination of Type 1 with the concealment behaviour. An operator holding command execution on a cloud VM can generally reach instance metadata and instance-role credentials, and from there pivot to other objects in the same account depending on the IAM permissions bound to that role. The available reporting does not describe metadata-service interaction or credential theft specifically, so this is an inference about the consequence of a documented capability rather than a documented capability in itself — but it is the standard escalation path for this class of implant, and it extends the blast radius well beyond a single compromised host.

## Reading the host before deciding how loudly to poll

The malware also inspects the host for security tooling. It looks for products such as CrowdStrike, SentinelOne, Sophos and Elkeid, and it labels the machine as clean, antivirus-protected or EDR-protected. That classification feeds directly into the polling interval: on better-protected hosts, the operator waits longer between check-ins.

This is adaptive cadence in service of evasion, and the trade-off is straightforward. On a monitored endpoint, latency is exchanged for a lower chance of being observed mid-poll. On an unprotected machine, the operator gets fast tasking. The detection consequence is counter-intuitive: the most suspicious pattern is a slow, patient beacon originating from a host that is well protected. Protected endpoints are normally the lower-priority hunting targets, which makes them a good place for this implant to hide.

If the storage bucket is shut down, the implant fetches a replacement configuration from a Gitee repository. Git commit data records a switch from the bucket `top-sec` to `assist-logs`, a detail Exatrack assesses as an operational security slip rather than a deliberate false trail.

## What the Git history does and does not say

The attribution artefacts are unusually rich for a piece of malware. The Gitee repository is named `plus` and was created by a throwaway account called `test9527`. Its commit history carries three different author identities. One is `hpgoc2-deploy`, with the email `deploy@hpgoc2.local`, which suggests an internal project codename. Another is `thor8848`, tied to a GitHub account created in 2020 that appears to belong to a Chinese user working in penetration testing.

Exatrack believes the author may be a Chinese penetration tester, possibly running red team work, and explicitly frames that as an assumption. The commit data does not establish who operated the backdoor, nor whether it was ever used against production systems with authorization.

## Why this is not a vulnerability story

The framing is worth stating plainly: Vmcloudoor is malware, not a vulnerability. There is no CVE, no CVSS score, and no affected product version. The risk assessment attached to this cluster carries a technical score of 0/100 with the reason that no vulnerability records are linked, and that is the correct reading.

Alibaba Cloud, Tencent Cloud and Huawei Cloud are infrastructure contexts, not vulnerable products. The use of an Alibaba Cloud storage bucket as a command channel and of a Gitee repository as a fallback configuration source are abuses of legitimate services by the operator, not flaws in those services. There is no kernel version or OS distribution implicated; kernel version is collected as reconnaissance under Type 9, not because a particular kernel is vulnerable.

There is also no patch, because there is no vulnerable artefact to patch. Remediation is host-side eradication and credential rotation. The practical limitation of this is that a defender cannot scope exposure by version. Exposure can only be scoped behaviourally.

## What remains unknown

Several gaps bound how confidently this can be assessed.

Initial access is unexplained. The implant was found during a threat hunting session, in an environment where it was already running, and the available material does not state how it arrived or what privilege level it requires. Those are the two largest gaps.

The persistence mechanism is not described. Because `/dev/shm` is a `tmpfs` mount, artefacts written there do not survive a reboot, so persistence cannot rest on the `/dev/shm/.ov2/` copy alone — but whatever restores it is not covered by the available reporting.

No file hashes or network indicators are provided, and the exact paths and binary details behind the cloud-agent impersonations are limited to process names. Whether other implanted hosts exist beyond those found is unknown. The operator's identity and intent remain an assumption rather than a conclusion.

The combination of a deliberate operator workflow (dropping task files into a bucket by hand), the absence of any described exploitation chain, and the cautious framing of the researchers all point toward a purpose-built offensive-security implant used in controlled engagements rather than a commodity worm. That distinction changes handling: a red-team artifact still requires eradication, since a deployment left behind on a production account is an unmanaged, credentialed foothold, but it also implies there may be an engagement to coordinate with.

## One note on the framing

The description of Vmcloudoor as malware that lets hackers secretly control cloud servers and steal sensitive files is accurate but undersells the design. An implant that borrows a legitimate cloud storage service as a per-host dead-drop channel, adapts its beacon cadence to the presence of EDR, and impersonates kernel worker threads when no cloud fingerprint is present is a more considered artefact than a short summary conveys. The "informational" severity label attached to this cluster reflects the absence of CVE linkage, not a determination that the risk is low. On hosts that were genuinely compromised, arbitrary command execution combined with covert exfiltration warrants high-priority incident response — with the caveat that nothing in the available material indicates a broad, self-propagating campaign against unpatched infrastructure.


#Vmcloudoor #Linux_backdoor #cloud_security #Alibaba_Cloud #EDR_evasion #malware_analysis