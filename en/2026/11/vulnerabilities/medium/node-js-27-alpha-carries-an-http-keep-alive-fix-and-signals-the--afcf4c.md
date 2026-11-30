# Node.js 27 Alpha Carries an HTTP Keep-Alive Fix and Signals the End of TLS 1.2 Renegotiation

![Node.js 27 Alpha Carries an HTTP Keep-Alive Fix and Signals the End of TLS 1.2 Renegotiation](https://gbhackers.com/wp-content/uploads/2026/11/e4eb4aa9-aa26-41c6-8904-95859dd993cb-1.webp)

Node.js 27.0.0-alpha.0.2.0, released on November 26, 2026, carries the correction for CVE-2026-105481, a medium-severity weakness in HTTP keep-alive connection reuse that could cause a client to associate buffered data with the wrong request. The preview separately deprecates TLS 1.2 renegotiation under DEP0213 and introduces allowRenegotiation for compatibility testing. These are distinct changes: production remediation belongs on a patched supported branch, while the alpha is best suited to validating future TLS behavior and HTTP/2 compatibility.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=node-js-27-alpha-carries-an-http-keep-alive-fix-and-signals-the--afcf4c)

#Node.js #CVE-2026-105481 #TLS_1.2 #KeepAlive #ApplicationSecurity #Cybersecurity