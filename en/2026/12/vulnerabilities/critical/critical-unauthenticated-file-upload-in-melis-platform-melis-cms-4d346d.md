# Critical Unauthenticated File Upload in Melis Platform melis-cms-slider: Dissecting CVE-2025-10353

![Critical Unauthenticated File Upload in Melis Platform melis-cms-slider: Dissecting CVE-2025-10353](critical-unauthenticated-file-upload-in-melis-platform-melis-cms-4d346d.png)

## Background

CVE-2025-10353 targets the **melis-cms-slider** component of **Melis Technology Melis Platform**. The CVE carries a CVSS 3.1 base score of **9.8** with the vector `CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`, plus a secondary **CVSS 4.0** score of **9.3**. The core defect is described as **Unrestricted File Upload & Remote Code Execution**.

The vulnerability is older than its CVE year suggests: the comparison in the published exploit metadata positions the first fix in **5.3.1** and a broader hardening pass in **6.0.6**.

## Where the bug lives

The vulnerable workflow is exposed at:

```
POST /melis/MelisCmsSlider/MelisCmsSliderDetails/saveDetailsForm
```

Two request parts matter:

- `mcsdetail_mcslider_id` – the value used to build the destination directory.
- `mcsdetail_img` – the actual uploaded file.

What makes the bug dangerous is how `mcsdetail_mcslider_id` is consumed. It is concatenated directly into the path passed to `mkdir()` and to the upload transfer adapter's `setDestination()`, without integer normalization or boundary checks.

The Melis document root is `public/`, which means anything written beneath `public/media/sliders/...` is reachable through the web server. Slider numbering normally begins at **1**, so the folder `public/media/sliders/0/` exists in the upload path but is **never enumerated** by the legitimate slider manager – making it a quiet storage location for an attacker's file.

## How the upload becomes code execution

The exploit primitive is unauthenticated arbitrary file placement. The escalation to *code* execution requires the uploaded artifact to be interpreted by PHP. Two conditions cooperate:

1. The file lands in `/media/sliders/0/` – a path the front controller can serve.
2. The stored filename carries an extension PHP will execute, e.g. `.php`.

When both hold, the request `GET /media/sliders/0/<attacker>.php` runs the payload in the context of the web server.

Even without a `.php` extension, the same primitive can be used to deface the site, store phishing content on a trusted origin, seed malicious downloads, or to upload HTML files that abuse reflected content or client-side vulnerabilities.

## The exploit that is now public

The public package includes both a scanner and an exploit driver. The detection logic is a faithful two-stage nuclei-style check, not a single reflective probe:

**Stage 1 – upload**
- Multipart `POST` to `/melis/MelisCmsSlider/MelisCmsSliderDetails/saveDetailsForm`
- `mcsdetail_mcslider_id` set to `0`
- `mcsdetail_img` containing a probe string `CVE-2025-10353-<rand>` in a `.txt` file
- Match fires when response `status_code == 200` AND body contains `"success"` or `"uploaded"`.

**Stage 2 – retrieval**
- `GET /media/sliders/0/<filename>.txt`
- Match fires when response `status_code == 200` AND body contains the probe payload.

A target is reported `VULNERABLE` only when **both stages** succeed. A 12-character md5 `token` of the JSON result is added to distinguish real storage from reflected responses.

The driver exposes parallel scanning, retries, CSV/JSON output, and automatic `http://` prefixing for scheme-less hosts, kicking off in the form:

```
python scanner/CVE-2025-10353/scanner.py urls.txt 8 CVE-2025-10353.csv --json CVE-2025-10353.json
python exploit/CVE-2025-10353/exploit.py http://target/ --csv CVE-2025-10353.csv --json CVE-2025-10353.json --verbose
```

## What changed in the fix

The patch history gives a granular view of how the vendor closed the gap.

**5.3.0 → 5.3.1 (the fix for CVE-2025-10353)**
- Uploaded file array is now merged into the form's value collection: `array_merge($postValues, $this->getRequest()->getFiles()->toArray())`.
- The form-message label lookup iterates only `$appConfigForm['elements']` instead of the whole configuration array, narrowing what the upload can influence in subsequent processing.

**5.3.1 → 6.0.6 (broader hardening)**
- Adds `Laminas\Validator\File\Extension` allow-list covering `jpg, jpeg, png, gif, webp` to the transfer adapter itself.
- Casts `mcsdetail_mcslider_id` to `int` before path interpolation, eliminating the `"0"` path trick.
- Reduces the stored basename regex to `[A-Za-z0-9_-]`, blocking arbitrary extensions.
- Forces created folders to mode `0755`.
- Adds tool-right permission checks to the affected actions so unprivileged callers receive a denial rather than an upload.

## Who should care

- Organizations running the **Melis Platform** with the **melis-cms-slider** module at any version **below 5.3.1**.
- Deployments that expose the `/melis/...` request tree to the internet without a WAF or front-end authentication.
- Operators who rely on PHP execution under `/media/sliders/` for legitimate cloning workflows – a permission-denied configuration there may break those use cases and should be tested before rollout.

## Operational triage

A clean detection run with a `.txt` probe that is retrievable from `/media/sliders/0/` proves arbitrary file placement. It does **not** by itself prove code execution. To assess whether the host is already compromised, look for:

- Unexpected files in `public/media/sliders/0/` (and any other slider-id folders), especially with PHP extensions, double extensions, or unusual basenames.
- Access-log hits to the `saveDetailsForm` endpoint from external addresses, particularly ones shortly followed by `GET /media/sliders/...` requests.
- Web-server processes executing shell commands, opening outbound sockets, or writing to startup directories – classic post-RCE indicators.
- New PHP files reachable from the web root outside the standard image directories.

## A note on the source record

The article is based on a third-party exploit publication tagged with a future-dated timestamp (`2026-12-02 18:22:14.000`) and an internal editorial risk rating of `informational` with `no vulnerability records linked`. That rating reflects limitations in the supplied intelligence feed, not a reduction in the technical severity of the behavior. The CVSS vector, the missing `int` cast, the documented public path, and the published exploit script are all consistent with a critical unauthenticated upload primitive.

[Full story](http://127.0.0.1:8090/en/writeup.php?slug=critical-unauthenticated-file-upload-in-melis-platform-melis-cms-4d346d)

#CVE-2025-10353 #Melis_Platform #Unrestricted_File_Upload #Remote_Code_Execution #PHP #Vulnerability_Management