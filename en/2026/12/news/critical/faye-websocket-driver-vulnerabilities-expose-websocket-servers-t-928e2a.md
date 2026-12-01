# Faye websocket-driver vulnerabilities expose WebSocket servers to message duplication and crashes

![Faye websocket-driver vulnerabilities expose WebSocket servers to message duplication and crashes](http://vulners.com/static/img/cve.png)

Three newly disclosed vulnerabilities affect Faye’s websocket-driver implementations for Node.js and Ruby. CVE-2026-140004 and CVE-2026-140016 are CVSS 9.1 parser flaws in the legacy draft75 and draft76 protocols, allowing unauthenticated clients to duplicate messages or crash affected servers. CVE-2026-140005, rated CVSS 7.5, allows a single crafted pong frame to crash Node.js v22 and earlier by exploiting callback lookup through inherited JavaScript object properties. Fixed versions are available: 0.8.0 for websocket-driver-node and 0.9.0 for websocket-driver-ruby. Exposure is greatest where legacy WebSocket drafts are enabled or reachable.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=faye-websocket-driver-vulnerabilities-expose-websocket-servers-t-928e2a)

#websocket_driver #CVE_2026_140004 #CVE_2026_140005 #CVE_2026_140016 #WebSocketSecurity #DenialOfService