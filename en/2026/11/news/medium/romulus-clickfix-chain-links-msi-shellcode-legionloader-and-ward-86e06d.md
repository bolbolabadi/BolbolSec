# ROMULUS ClickFix Chain Links MSI, Shellcode, LegionLoader, and Warden Stealer

![ROMULUS ClickFix Chain Links MSI, Shellcode, LegionLoader, and Warden Stealer](romulus-clickfix-chain-links-msi-shellcode-legionloader-and-ward-86e06d.png)

A Windows user may think they are applying a routine fix while actually handing control to a multi-stage malware chain. That was the pattern documented by eSentire’s Threat Response Unit in a November 2026 intrusion involving ROMULUS, LegionLoader, Warden Loader, and Warden Stealer.

The incident is a malware campaign rather than the exploitation of a software vulnerability. It does not involve a CVE or an affected product version. Its importance lies in the combination of social engineering, deceptive installer metadata, encrypted in-memory execution, sandbox checks, remote tasking, and process hollowing.

## From ClickFix prompt to silent MSI installation

The operation began with a ROMULUS ClickFix lure. It placed a command on the victim’s clipboard and instructed the user to open the Windows Run dialog and paste it. This user-assisted step makes the delivery dependent on social engineering, but the activity that follows can be silent and difficult to recognize.

The pasted command downloaded an MSI installer into a temporary directory and ran it without visible interaction. Its download URL concealed the server in a decimal-format IP address, potentially sidestepping simple filters centered on conventional hostnames or URL patterns.

The MSI also carried fake vendor and product metadata associated with another ClickFix campaign documented by Black Hills Information Security on October 14. This overlap suggests that the ROMULUS operation reused an existing installer kit, although it does not establish common operator attribution.

## VBScript and PowerShell unpack an encrypted payload

The MSI custom action launched an embedded VBScript, which wrote an obfuscated PowerShell file. After two deobfuscation stages, the PowerShell decrypted another stream embedded in the MSI using AES-256.

The script then compiled two small C# programs at runtime. One extracted the encrypted payload from the installer with Microsoft’s installer library, while the other loaded the decrypted payload directly into memory. The result was a mostly fileless execution sequence following the initial MSI and script artifacts.

eSentire identified suspicious use of `msi.dll` APIs as a useful detection point, especially when the calls originate from `PowerShell` or another high-risk process.

## Shellcode checks its execution environment

An in-memory loader decrypted shellcode and scheduled its execution through a Windows thread pool callback. This technique reduced reliance on more conspicuous process-creation behavior.

Before proceeding, the shellcode performed two environment checks:

- It inspected display-adapter names for indicators associated with `VMware`, `VirtualBox`, `Hyper-V`, `Parallels`, and other virtual environments.
- It queried `IPInfo` to determine whether the public IP address belonged to a hosting provider.

These checks appear intended to evade sandboxes and virtualized analysis systems, particularly because many sandboxes use hosting-provider networks. The display-adapter test can be harder for researchers to simulate convincingly. However, these conditions may also generate false positives on legitimate cloud, corporate, or research systems using virtualized hardware or hosting-provider address space.

When both checks passed, the shellcode decrypted and loaded `LegionLoader`.

## LegionLoader establishes task-based control

`LegionLoader` registered with its command-and-control infrastructure over `HTTP POST`. Its registration data included the Windows version, a hashed disk serial number, and a campaign ID. The data was encrypted with `RC4` and encoded with `Base64`.

According to eSentire, the same hard-coded `RC4` key appeared across numerous `LegionLoader` samples, and every observed sample used the same registration path. Those consistent properties may support network detection, although the supplied context does not include the actual key, exact path, or complete URI. The C2 hostnames and IP addresses are also absent and cannot be reconstructed from the available material.

After registration, the server returned a task list. `LegionLoader` performed those tasks and reported results through a second endpoint. This design separates the initial loader from later payloads: additional components could be retrieved only after the loader registered and received instructions.

## Process hollowing delivers Warden Loader

In the analyzed intrusion, one task directed `LegionLoader` to retrieve `Warden Loader`, which was written to a randomly named temporary file. The loader then launched a legitimate `.NET Framework` utility in a suspended state and replaced its in-memory code with `Warden Loader`.

Through process hollowing, the malicious code could run under the identity and apparent legitimacy of the trusted executable. The provided source excerpt ends during this stage, so it does not establish the exact persistence, data-collection, or exfiltration procedures that followed. It also does not identify the legitimate utility used for hollowing or name the specific browsers, cryptocurrency wallets, and messenger applications affected.

The broader malware set is characterized as capable of stealing browser data, cryptocurrency-wallet material, and messenger information, but the potential data loss cannot be quantified from the excerpt. The analysis also does not demonstrate ransomware, destructive behavior, lateral movement, system-wide remote access, or a specific antivirus bypass.

## Why the chain matters

The intrusion combines several techniques that can frustrate layered defenses:

- A ClipFix lure induces the user to execute a seemingly benign command.
- The first payload is an MSI rather than a conventional executable.
- The download endpoint uses a decimal-format IP address.
- VBScript and PowerShell unpack encrypted content.
- Runtime-compiled C# helpers extract and load the payload.
- Later stages execute primarily from memory.
- Shellcode checks for virtualized analysis environments.
- `LegionLoader` receives additional tasks after command-and-control registration.
- Process hollowing places malicious code inside a legitimate `.NET Framework` process.

The technique remains user-assisted at the start, but it does not require a macro-enabled document, browser memory-corruption flaw, or exposed vulnerable service. Once the command is pasted, the attacker gains access to a modular intrusion chain capable of deploying further components.

## Scope and attribution

The threat actor remains unknown, and the findings are based on one analyzed intrusion. The available material does not establish campaign scale, victim count, or attribution. It supports a technical relationship among the observed components but does not show that every `LegionLoader` deployment or every `Warden Stealer` infection follows this exact sequence.

The November 2026 date and single-event basis also limit conclusions about prevalence and dwell time. No affected Windows release should be interpreted as inherently vulnerable: the chain uses standard Windows components, including the Run dialog, `PowerShell`, `VBScript`, `msi.dll`, Windows thread pools, `.NET Framework` executables, and process-hollowing APIs, but no specific product weakness was identified.


#ROMULUS #ClickFix #LegionLoader #WardenStealer #ProcessHollowing #WindowsSecurity