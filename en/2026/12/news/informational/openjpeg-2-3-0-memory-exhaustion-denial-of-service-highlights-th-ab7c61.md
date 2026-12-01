# OpenJPEG 2.3.0 Memory-Exhaustion Denial of Service Highlights the Importance of Decoder Resource Controls

![OpenJPEG 2.3.0 Memory-Exhaustion Denial of Service Highlights the Importance of Decoder Resource Controls](http://vulners.com/static/img/osv_dhi.png)

A reported issue in OpenJPEG 2.3.0 can trigger excessive memory allocation through the `opjcalloc` allocation path during tile initialization, potentially causing elevated resource consumption and denial of service. The available information confirms a 64-bit `opjdecompress` demonstration but does not identify a network-facing application, a complete input sequence, a vendor patch, or additional affected versions. Because the context provides no evidence of code execution, data compromise, widespread exploitation, or exploitation activity, the real-world severity is assessed as informational.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=openjpeg-2-3-0-memory-exhaustion-denial-of-service-highlights-th-ab7c61)

#OpenJPEG #JPEG2000 #DenialOfService #MemoryExhaustion #VulnerabilityManagement