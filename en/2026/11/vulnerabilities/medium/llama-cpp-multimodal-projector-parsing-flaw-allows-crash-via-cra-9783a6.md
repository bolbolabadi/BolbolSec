# llama.cpp Multimodal Projector Parsing Flaw Allows Crash via Crafted GGUF File

![llama.cpp Multimodal Projector Parsing Flaw Allows Crash via Crafted GGUF File](llama-cpp-multimodal-projector-parsing-flaw-allows-crash-via-cra-9783a6.png)

ZDI advisory ZDI-26-1073 (CVE-2026-131831) documents an out-of-bounds read in llama.cpp's MTMD multimodal GGUF parsing path. The flaw stems from insufficient validation of file-supplied data and can cause a denial of service when the library opens a malicious multimodal projector file. The vendor has published a corrective update, and the advisory carries a CVSS score of 5.5 with availability-only impact.

[Full story](https://bolbolabadi.ir/en/writeup.php?slug=llama-cpp-multimodal-projector-parsing-flaw-allows-crash-via-cra-9783a6)

#llama.cpp #CVE-2026-131831 #OutOfBoundsRead #GGUF #MultimodalAI #DenialOfService