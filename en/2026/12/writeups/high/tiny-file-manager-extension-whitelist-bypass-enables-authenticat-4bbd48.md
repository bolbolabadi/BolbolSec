# Tiny File Manager Extension Whitelist Bypass Enables Authenticated PHP Upload and Remote Code Execution

![Tiny File Manager Extension Whitelist Bypass Enables Authenticated PHP Upload and Remote Code Execution](tiny-file-manager-extension-whitelist-bypass-enables-authenticat-4bbd48.png)

## Executive summary

A proof-of-concept script demonstrates how inconsistent upload validation in Tiny File Manager may allow an authenticated user to bypass an extension whitelist and upload executable PHP content. The attack works by combining two multipart fields: `filename` carries a benign `.txt` extension, while `fullpath` identifies the same upload with a `.php` extension.

The script automates login, payload creation, upload, and remote code execution verification. Its demonstrated chain requires valid Tiny File Manager credentials and a CSRF token obtained from the login page. The supplied source does not establish which Tiny File Manager versions are vulnerable, whether every installation behaves the same way, or whether a patch is available.

Although the associated risk metadata labels the report as informational, the demonstrated behavior has meaningful operational consequences wherever the vulnerable upload logic is present and uploaded PHP files are executed by the web server. Actual impact depends on deployment configuration, operating-system permissions, PHP settings, and the privileges available to the web-server process.

## Recon and methodology

The published proof of concept treats Tiny File Manager as a web application exposed through the `tinyfilemanager.php` endpoint. The script accepts a base URL, username, and password, with defaults of `localhost:8000`, `admin`, and `admin@123`. Its use of `curl`, `grep`, `mktemp`, and standard shell utilities makes the automation portable across common Unix-like testing environments.

Rather than relying on a pre-existing session, the script begins by requesting the login page. It extracts a 64-character hexadecimal CSRF token from the returned HTML using a regular expression. It then submits the token, username, and password to the same endpoint and checks whether the response still contains the login form. A response without that form is treated as confirmation of successful authentication.

This establishes the preconditions for the test: the operation is presented as an authenticated file-management action, not as an unauthenticated upload path. The source does not discuss how credentials were obtained, whether default credentials were present on a real deployment, or whether a stolen session could provide an equivalent starting point.

## The discovery thought process

The core insight is that a file-upload whitelist is only reliable if the application applies the same policy to every value that influences the stored filename. Tiny File Manager apparently permits two relevant client-supplied values during upload: `filename` and `fullpath`.

The proof of concept uses a disagreement between those fields. The `filename` value ends in `.txt`, which appears acceptable under the extension restriction, while `fullpath` ends in `.php`. If the application checks `filename` but later uses `fullpath` to determine the server-side destination, the uploaded content can retain PHP content while appearing to pass validation as a text file.

This is a parameter-validation inconsistency rather than a general claim that every file-upload restriction in Tiny File Manager can be bypassed. The exploit remains useful as a focused test because it checks both sides of the behavior: the control upload uses matching extensions, while the mismatched upload is then retrieved and inspected for the expected PHP output.

## Technical root cause

The root cause described by the source is inconsistent validation between two upload parameters:

- `filename` is presented to the upload-validation logic with a `.txt` extension.
- `fullpath` is presented with a `.php` extension.
- Validation appears to rely on one value while the upload destination appears to be derived from the other.

That separation creates a confused-deputy condition within the upload parser: one representation is approved, while another determines the artifact that the server ultimately stores. The proof of concept does not provide source-code analysis, a vulnerable commit, a complete affected-version matrix, or a patch diff. Consequently, the exact implementation defect and its presence across releases cannot be confirmed from the supplied evidence.

The broader security issue is still clear at the policy level. A robust implementation should canonicalize the submitted filename and destination path, derive the final extension from one authoritative server-side representation, and ensure that both the validation decision and the storage operation use that same result.

## Exploitation walkthrough

The source describes the following automated sequence:

1. The script requests the Tiny File Manager login page and extracts a CSRF token.
2. It authenticates by posting the supplied username, password, and CSRF token to `tinyfilemanager.php`.
3. It verifies that the login form is absent from the response, treating the session as authenticated.
4. It creates a local PHP payload containing an `echo` statement that returns a marker string and the PHP version.
5. It submits a multipart form upload in which `filename` uses a `.txt` extension and `fullpath` uses a `.php` extension.
6. It performs a control upload with matching extensions for comparison.
7. It requests the uploaded PHP resource and checks whether the response contains the expected marker.

The final HTTP check is the proof-of-concept confirmation step. It distinguishes a merely successful upload from server-side code execution by looking for output generated by the PHP payload.

The script then cleans up its temporary cookie jar. The supplied material describes exploitation against a controlled or local endpoint and provides no evidence of compromise of a live internet-facing installation.

## Impact

Successful exploitation produces arbitrary PHP file upload followed by execution in the web server's PHP context. The exact payload functionality is unrestricted by the application unless the server environment imposes additional controls, although the impact of any executed code is bounded by the permissions of the PHP process and the server configuration.

Potential consequences include reading or modifying files accessible to the web-server account, accessing credentials or configuration exposed to the PHP process, executing application-level operations, and reaching other systems available from the server. The source does not quantify these outcomes and does not document a real-world compromise.

The attack also requires authentication in the demonstrated chain. That requirement reduces exposure compared with an unauthenticated upload flaw, but it does not remove significance when Tiny File Manager is exposed with weak credentials, reused passwords, compromised accounts, or stolen sessions. Administrative file-management interfaces are especially sensitive because a successful session may already carry broad privileges.

The issue becomes most consequential when the web server executes PHP from directories into which Tiny File Manager can write. Deployments that store uploads outside executable paths or disable PHP handling in upload directories may prevent the final execution stage even if the extension check can be bypassed.

## Disclosure and bounty outcome

The supplied source presents the work as a proof-of-concept exploit repository containing `README.md` and `poc_bypass.sh`. It reports publication on 2026-12-15 08:32:09.000, but provides no CVE identifier, linked vulnerability record, affected version range, fixed release, vendor advisory, bounty amount, or award decision. The associated risk assessment also notes that no vulnerability records were linked and assigns an informational technical score.

That metadata does not explain the technical basis for treating the demonstrated behavior as harmless. The script directly attempts authenticated PHP upload and verifies code execution. At the same time, the absence of version and advisory information means that readers should not infer that all Tiny File Manager installations are vulnerable or that a particular release has fixed the flaw.

## Deployment-specific considerations

Several conditions affect whether the proof of concept translates into meaningful risk:

- **Authentication:** Working credentials are required by the demonstrated chain.
- **Upload validation:** The bypass depends on inconsistent handling of `filename` and `fullpath`.
- **Storage behavior:** The server must ultimately create or expose the uploaded resource under the `.php` path selected through `fullpath`.
- **Execution policy:** The web server must be configured to execute PHP from the resulting location.
- **Permissions:** The PHP process determines which files, secrets, and downstream systems the payload can affect.

These conditions should be evaluated together rather than inferred from product exposure alone.

## Expert insight

This proof of concept highlights a recurring weakness in file-upload controls: validating a display name while deriving storage from a separate path parameter. Multipart parsers and frameworks may expose both values for legitimate reasons, but they should not be treated as independent authorities over the final on-disk artifact.

A sound design computes the destination path on the server, strips or rejects path components, selects the effective extension once, and then applies the same extension decision to both validation and storage. Rejecting mismatches is useful as a defense in depth, but consistency is more important than merely blocking one observed pairing.

The proof of concept also demonstrates why an upload alone is not a complete validation of exploitability. Its execution marker confirms the relevant end state in the tested configuration. Defenders should therefore examine the combination of upload routing, stored file paths, and web-server handler configuration when assessing exposure.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=tiny-file-manager-extension-whitelist-bypass-enables-authenticat-4bbd48)

#TinyFileManager #FileUploadBypass #RemoteCodeExecution #ApplicationSecurity #OffensiveSecurity