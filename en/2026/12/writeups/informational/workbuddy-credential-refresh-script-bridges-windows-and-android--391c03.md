# WorkBuddy Credential Refresh Script Bridges Windows and Android Authentication

![WorkBuddy Credential Refresh Script Bridges Windows and Android Authentication](workbuddy-credential-refresh-script-bridges-windows-and-android--391c03.png)

## Executive summary

The source describes `scripts/wb-cred-refresh.mjs`, a Node.js utility that automates authentication maintenance across WorkBuddy on Windows and DSH Go on Android. It locates a local WorkBuddy installation, obtains the application's at-rest encryption key, decrypts AES-256-GCM credential files, checks JWT expiration, and transfers plaintext credentials to a connected Android device with ADB.

This is not a documented software vulnerability in the usual CVE-based sense. The supplied intelligence identifies no affected version range, remote exploitation path, privilege escalation, vendor patch, or disclosure result. Instead, it documents a privileged local workflow capable of handling highly sensitive session material.

The practical security concern is that the script bridges two authenticated environments. An actor already operating with access to the Windows user profile may be able to reproduce the extraction process and reduce the effort needed to reuse or synchronize WorkBuddy credentials. The Android leg also depends on an authorized ADB connection and on how DSH Go validates imported credential files, neither of which is explained in the source.

## Recon and methodology

According to the source, the project is implemented as a single Node.js ES module using built-in modules such as `fs`, `os`, `path`, `crypto`, and `child_process`. Its purpose is broader than simply copying an opaque session file: it reconstructs the application's credential-handling workflow across supported platforms.

The script's discovery phase searches for `WorkBuddy-app.exe` through several methods:

- A user-supplied executable path
- Environment variables
- Running-process inspection through PowerShell
- Standard Windows installation directories

It separately resolves the ADB executable through environment variables or common installation locations. Command-line options can override the WorkBuddy executable path, ADB path, target directories, and behavior. The available examples include dry-run, no-restart, and custom-path options.

The source states that the utility supports both the CN domestic and Global international versions of WorkBuddy. It does not provide release numbers for either variant, nor does it document whether all builds expose the same executable name, storage binding, or credential-file format.

## Extracting the application key

The key-extraction stage depends on a feature associated with Electron applications. The script launches WorkBuddy with `ELECTRON_RUN_AS_NODE` enabled and runs a helper script through the application executable. That helper accesses the `electron_browser_workbuddy_storage` binding to obtain the at-rest encryption key.

This mechanism is central to the workflow because the stored WorkBuddy credential files are encrypted. Without the corresponding key, copying those files to another platform would not expose their contents. The source does not explain whether extracting the key requires administrator privileges, whether it is possible from a separate process, or whether additional operating-system controls can block this technique.

## Decryption and credential validation

After locating the encrypted files in the local AppData directory, the utility decrypts them using AES-256-GCM and the key obtained from WorkBuddy. It then examines the resulting JWT credentials and checks whether they have expired before proceeding.

The combination of key extraction, local file access, and AES-256-GCM decryption turns a normal application secret into usable authentication material. The script consequently handles several sensitive artifacts in the same workflow:

- The application's at-rest encryption key
- Encrypted credential files
- Decrypted credential contents
- Temporary working files
- Files copied into an Android device's download directory

The supplied material does not specify whether decrypted files are protected with additional access controls while stored temporarily. It also does not state whether those files are securely deleted after transfer, whether the Android copy remains plaintext, or whether the transfer relies solely on the ADB channel for protection.

## Transferring credentials to DSH Go

The final stage uses ADB to push the decrypted credential files into the download directory of a connected Android device running DSH Go. The utility can optionally back up existing files before replacing them and can restart DSH Go so the refreshed credentials take effect.

This design makes the Android endpoint an important part of the trust boundary. The source does not specify whether DSH Go authenticates the origin or integrity of imported credential material. It also does not explain whether the target device must have USB debugging enabled and authorized for the same identity used by the script.

The result is a legitimate-looking maintenance flow that extracts secrets from one application and installs them into another. If an unauthorized party can reproduce that flow, the real impact depends on the durability and scope of the resulting WorkBuddy and DSH Go sessions.

## Discovery thought process

The project's apparent objective is to remove the manual friction of maintaining credentials on separate platforms. The implementation indicates that its author reverse-engineered the credential lifecycle rather than merely automating an existing import feature. That required answering several product-specific questions:

1. Where does WorkBuddy store its encrypted credential files?
2. How is the at-rest encryption key exposed by the Electron application?
3. Which cryptographic parameters are used for the stored files?
4. How can expired JWT credentials be identified before transfer?
5. How does DSH Go expect refreshed credentials to appear on Android?
6. Can existing Android files be preserved and the application restarted safely?

The presence of dry-run and no-restart options suggests that the author also considered destructive or disruptive side effects. However, the source provides no original research narrative, bounty submission, researcher identity, or documented vulnerability discovery process, so those implementation choices cannot be attributed to a specific disclosed vulnerability campaign.

## Technical root cause

There is no conventional root cause established by the source. No malformed input, memory-safety issue, authorization bypass, or remotely reachable flaw is described.

The security-relevant behavior instead comes from a chain of trusted local operations:

- WorkBuddy's executable exposes access to the `electron_browser_workbuddy_storage` binding when launched with `ELECTRON_RUN_AS_NODE`.
- The application's at-rest key is sufficient to decrypt its local AES-256-GCM credential files.
- A process running in the relevant user context can invoke Node.js, PowerShell, and ADB.
- ADB can place the resulting credential files into an authorized Android device.

The underlying issue, if one exists, is an exposure or misuse risk around local application-secret extraction and cross-device credential installation. The source does not demonstrate whether these behaviors exceed the permissions already granted to a compromised user or whether the vendor considers them a security boundary violation.

## Exploitation context and impact

The realistic prerequisite is substantial local access. An actor would need access to the WorkBuddy installation, its local credential store, the application's at-rest key, and an ADB-authorized Android device. The available material does not support claims of zero-click exploitation, remote exploitation, cross-user access, or privilege escalation.

On a workstation already controlled by an attacker, the utility could still be useful for credential reuse or session synchronization. It lowers the technical barrier between a compromised Windows environment and an authorized Android endpoint. The severity of that outcome depends on the value, lifetime, and revocability of the transferred WorkBuddy and DSH Go sessions, none of which is quantified in the source.

There is also a confidentiality concern during transfer. Plaintext credentials may exist in temporary directories, process-accessible memory, and the Android download directory. A compromise of the Windows profile, temporary storage, ADB authorization, or Android device could expose or preserve those credentials. The source does not establish whether DSH Go removes or encrypts the imported files after use.

No separate threat activity is reported. The source's own assessment is informational, and it assigns a technical risk score of 0/100 because no vulnerability records are linked.

## Affected products and versions

The source names WorkBuddy, including the CN domestic and Global international versions, and DSH Go on Android. It does not identify specific WorkBuddy or DSH Go releases.

The workflow depends on the `electron_browser_workbuddy_storage` binding, the location and format of credential files, and the expected file layout on Android. Compatibility with the available builds therefore cannot be bounded beyond the versions implied by the source description.

## Disclosure and bounty outcome

The supplied context contains no CVE, vendor advisory, patch, fixed release, disclosure timeline, bounty award, or researcher statement. The publication is an exploit-code entry for the credential-refresh project, not evidence of a coordinated vulnerability disclosure.

Accordingly, no bounty outcome should be inferred. The information establishes the utility's workflow and associated secret-handling risk, but it does not establish that WorkBuddy or DSH Go has a product defect requiring remediation.

## Overall assessment

This publication is best understood as a cross-platform credential synchronization tool with offensive-security relevance. Its most important characteristics are local key extraction, AES-256-GCM credential decryption, JWT validation, and plaintext transfer over ADB. Those operations make the script sensitive infrastructure for anyone with access to the source Windows session and an authorized Android debugging connection.

It should not be presented as a remote exploit or as proof of a patchable WorkBuddy or DSH Go vulnerability. The stronger defensible conclusion is that the workflow exposes authentication material to local tooling and carries security implications for temporary-file handling, ADB trust, and Android-side credential validation.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=workbuddy-credential-refresh-script-bridges-windows-and-android--391c03)

#WorkBuddy #DSH_Go #CredentialSecurity #Electron #ADB #BugBounty