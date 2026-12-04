# OTS Redis Backend Breaks One-Time Secret Semantics Under Concurrent Reads

![OTS Redis Backend Breaks One-Time Secret Semantics Under Concurrent Reads](http://vulners.com/static/img/osv_ghsa.png)

The OTS Redis storage backend retrieves and deletes secrets through separate `GET` and `DEL` operations. Under tightly coordinated concurrent requests for the same known secret URL or ID, more than one request may receive the payload before deletion completes. The advisory identifies this as an informational concurrency defect rather than a practical remote disclosure vulnerability because it does not enable secret discovery and exploitation requires substantial preconditions. The provided source does not identify affected versions, a fixed release, a vendor patch, or a configuration workaround.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=ots-redis-backend-breaks-one-time-secret-semantics-under-concurr-5f1aa8)

#OTS #Redis #RaceCondition #OneTimeSecret #Concurrency