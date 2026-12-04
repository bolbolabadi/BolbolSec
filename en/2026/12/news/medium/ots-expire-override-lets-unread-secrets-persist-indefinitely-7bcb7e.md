# OTS Expire Override Lets Unread Secrets Persist Indefinitely

![OTS Expire Override Lets Unread Secrets Persist Indefinitely](http://vulners.com/static/img/osv_ghsa.png)

GHSA-6PPQ-9X26-5R92 describes an input-validation weakness in OTS that allows an unauthenticated client to bypass a positive SECRETEXPIRY policy by submitting expire=0 when creating a secret. The request can produce a secret without an automatic expiration in both Redis-backed and in-memory deployments. Although a successfully read secret is still deleted, unread secrets may remain stored indefinitely, weakening retention controls and creating a potential storage-growth condition. The supplied context does not identify affected or fixed versions, a vendor patch, exploitation activity, or a formal CVSS assessment.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ots-expire-override-lets-unread-secrets-persist-indefinitely-7bcb7e)

#OTS #OneTimeSecret #GHSA_6PPQ_9X26_5R92 #InputValidation #SecurityMisconfiguration #DataRetention