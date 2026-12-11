# WP Connect Plugin Supply-Chain Attack: Six WordPress Plugins Shipped a Remote-Control Backdoor

![WP Connect Plugin Supply-Chain Attack: Six WordPress Plugins Shipped a Remote-Control Backdoor](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Plant-Backdoors-in-6-WordPress-Plugins-to-Steal-Passwords-and-Take-Over-Websites.webp)

## Executive Summary

Six WordPress plugins maintained by WP connect were compromised through the developer’s own WordPress.org account, according to the supplied advisory. The attacker committed malicious code to nine releases, with the backdoor shared across all six products. It could execute arbitrary PHP without a WordPress login, run operating-system commands, manipulate files, query databases, and extract usernames, email addresses, and password hashes.

The incident was contained before the malicious versions were distributed through the normal update channel. WordPress.org’s Plugins Team placed the releases on hold, while its automated reviewer, Gandalf, independently stopped the rollout. All six plugins were closed on the evening of November 22, 2026.

Despite the malware’s severe capabilities, the advisory does not report a confirmed production compromise, password theft, or website takeover. Wordfence estimated that the six plugins had more than 3,600 combined active installations, but that number describes their potential reach, not the number of affected sites.

## The Compromised Plugin Releases

The following versions reportedly contained the backdoor:

- **Air WP Sync – Airtable to WordPress** 2.9.1–2.9.4
- **WP Sync for Notion – Notion to WordPress** 1.7.4
- **Add-on Brevo for Gravity Forms** 2.6.3
- **Add-On for Contact Form 7 to Airtable** 2.5.4
- **Add-On for Contact Form 7 to Notion** 1.6.4
- **Orders Sync to Airtable for WooCommerce** 1.0.2

The release immediately preceding each affected version or range did not contain the backdoor. WP connect reported that its WordPress.org account had been compromised, although the initial access method remained unknown when the advisory was published.

This was a software supply-chain attack rather than a vulnerability in WordPress core. The malicious code entered trusted release channels after the attacker obtained enough access to commit changes under the developer’s account.

## How the Backdoor Operated

Each affected release added a PHP file positioned to resemble an analytics and update component. Its expected location was:

`wp-content/plugins/<plugin>/includes/airwp-online.php`

The module loaded during ordinary WordPress requests. It also used WP-Cron to contact its remote server every 30 minutes as a fallback, providing redundancy if one execution path failed.

Before checking in, the module could send the remote server the site URL, software versions, server account name, and output from previous commands. The server could then return PHP for execution without requiring a WordPress login.

The backdoor reportedly disabled verification of the remote server’s TLS certificate. That weakened transport protection and allowed the controller to blend with ordinary outbound HTTPS activity.

## Malicious Capabilities

The shared module gave an attacker several powerful avenues for compromising a WordPress installation:

- Execute operating-system shell commands
- Read, modify, or create files
- Query database tables
- Extract usernames, email addresses, and password hashes
- Install a webshell for remote access
- Create an hourly task that executes malicious code

Arbitrary command execution and file access could enable website defacement, malware deployment, database manipulation, and theft of information stored on the host. The ability to run as the web server’s operating-system account could also affect other applications or credentials sharing the same hosting infrastructure.

A password hash is not a plaintext password. Nevertheless, stolen hashes can be tested against password guesses offline, particularly when users reuse weak credentials or attackers have access to efficient cracking hardware.

The installation of additional components increased the risk that simply removing the plugin would not fully remediate the incident. The advisory notes that related, previously observed self-rebuilding WordPress backdoors could leave artifacts behind after the original package was deleted.

## Detection and Containment

Wordfence researchers identified the malicious module independently of the WordPress.org Plugins Team. Its PRISM monitoring system flagged suspicious changes in two plugins within a minute of each other. Researchers then traced the same module to four additional plugins. A researcher known as Computeronfire separately reported the backdoor in Air WP Sync.

Two controls limited exposure. The Plugins Team held the affected releases in the release channel, and Gandalf independently detected the malicious code and stopped the rollout. The plugins were then closed.

The advisory does not establish whether any administrator downloaded an affected version, whether the backdoor executed on a production website, or whether the command server received data from a compromised installation.

## Indicators to Review

The supplied advisory identifies the following indicators:

- Backdoor file: `wp-content/plugins/<plugin>/includes/airwp-online.php`
- Remote server: `tascredit-pay[.]com`
- HTTP user agent: `AirWP-Sync/… (compatible; like GoogleBot)`
- WordPress options using the `airwp_` prefix, including `airwp_client_id`, `airwp_api_url`, `airwp_pending_cmd`, `airwp_pending_report`, and `airwp_capture_url`

The published indicator list is truncated at `airwp_capture_url` and `airwp_in`. The complete list should therefore be obtained from the source advisory before conducting a comprehensive option search.

Outbound DNS, proxy, firewall, and HTTP logs provide the most relevant places to look for command-server contact and the reported user agent. Host-level investigation should also cover plugin directories, scheduled tasks, cron jobs, PHP files, and web-accessible content.

## Real-World Risk Assessment

Wordfence tracks the issue as **CVE-2026-135202** with a critical **CVSS score of 9.8**. That rating is technically credible given unauthenticated remote PHP execution, arbitrary shell commands, file manipulation, database access, and credential-hash extraction.

The actual observed impact was lower because the tainted releases were blocked before distribution, and the available report identifies no confirmed compromised websites. Nevertheless, the backdoor’s design leaves little separation between plugin compromise and full server control. Any site that installed and executed an affected release should be treated as potentially compromised rather than merely updated.

This incident illustrates that trusted developer accounts and established release workflows remain valuable attack targets. Automated code review and behavioral monitoring served as important containment layers, but both acted after malicious commits had already entered the publishing pipeline.


#WordPress #SupplyChainSecurity #PluginBackdoor #Malware #Cybersecurity