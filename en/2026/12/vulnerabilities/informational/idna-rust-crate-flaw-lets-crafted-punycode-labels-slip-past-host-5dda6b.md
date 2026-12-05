# IDNA Rust Crate Flaw Lets Crafted Punycode Labels Slip Past Hostname Checks (CVE-2024-12224)

![IDNA Rust Crate Flaw Lets Crafted Punycode Labels Slip Past Hostname Checks CVE-2024-12224](http://vulners.com/static/img/redhat.png)

A defect in the `idna` Rust crate allows Punycode labels whose decoded form contains no non-ASCII characters (or empty labels) to be accepted as valid input, opening a path to hostname spoofing and possible privilege escalation during hostname-equality comparisons. Red Hat tracks the fix under advisory RHSA-2026:105008.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=idna-rust-crate-flaw-lets-crafted-punycode-labels-slip-past-host-5dda6b)

#CVE-2024-12224 #idna #punycode #hostname_spoofing #rust #redhat