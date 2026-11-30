# Alert Queue Silence Is Not Safety: A Ransomware Crew's Streamer Test Exposes a Defender Visibility Gap

![Alert Queue Silence Is Not Safety: A Ransomware Crew's Streamer Test Exposes a Defender Visibility Gap](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Test-Malware-Against-Microsoft-Defender-Until-It-Runs-Without-Triggering-an-Alert.webp)

A Russian-speaking ransomware crew iteratively tested its Rust-based Windows implant, Streamer, against Microsoft Defender for Endpoint in a controlled lab. On October 16, 2026, Defender raised a high-severity incident with 10 alerts — four tied to an executable loading an unexpected library, a DLL side-loading pattern — and automatically isolated the machine. Five days later, a revised build that presented itself as a security-product component connected to the crew's command-and-control server and generated no alert at all. Defender still collected 659 timeline events, including the outbound connection, data preparation and account discovery, but not one carried an alert ID. The episode is not a demonstrated protection bypass; it is a documented gap between telemetry collection and alert escalation, and it reinforces why defenders must hunt on correlated endpoint behaviour rather than on alert counts alone.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=alert-queue-silence-is-not-safety-a-ransomware-crew-s-streamer-t-1ffc3f)

#MicrosoftDefender #DLL_Side_Loading #Ransomware #EndpointDetection #ThreatHunting #CyberSecurity