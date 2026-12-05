# Hidden File Attachments in xdg-email Create a Local Information-Disclosure Risk

![Hidden File Attachments in xdg-email Create a Local Information-Disclosure Risk](http://vulners.com/static/img/osv_dhi.png)

A reported flaw in the xdg-email component of xdg-utils-1.1.0-rc1 and newer can carry a local-file attachment through a crafted mailto: URI when the URI is handed to Thunderbird. The issue is rooted in xdg-email rather than Thunderbird and requires a victim to process the URI and send the resulting message without noticing the attachment. The available report does not identify a CVE, fixed release, exact payload syntax, or whether the attachment is visible in every Thunderbird workflow.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=hidden-file-attachments-in-xdg-email-create-a-local-information--73d852)

#xdg_utils #xdg_email #Thunderbird #mailto_URI #information_disclosure #Linux_security