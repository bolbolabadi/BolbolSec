# 13 Malicious NuGet Packages Turn Fake .NET Job Assessments Into Build-Time Malware Traps

![13 Malicious NuGet Packages Turn Fake .NET Job Assessments Into Build-Time Malware Traps](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjt0w3YJQrn6VoUVUTTj46NLfeL_JJE-sDoxKsuBe-_OxBtQ3iX8AZTZ1CEn39-N5TGKYd-0ZKdOT43UwAWUbpIXlFdDwhyphenhyphenEKpkQVVJYJVodQRHyz0pJeKEvJIJgUpAEQqXizajmrriq9Mj1aqioeK1Zug__X26Ra4HwzFg8ImTajGc6b7Ck9LW2OCIpPoa/s1600/dotnet.jpg)

Socket researchers have identified 13 malicious NuGet packages that pose as WinUI 3 and WPF button controls in fake take-home coding assessments. In the analyzed versions, building or running the associated project triggers malicious code, turning a routine .NET restore or build operation into an execution point on developer workstations and CI runners. The campaign targets trust rather than a software vulnerability: there is no CVE, no vulnerable product release, and no conventional patch to deploy. Package provenance, dependency review, locked restores, and isolated build environments are therefore the primary defenses.

[Full story](https://bolbolabadi.ir/en/news-article.php?slug=13-malicious-nuget-packages-turn-fake-net-job-assessments-into-b-41f836)

#NuGet #.NET_Security #SupplyChainSecurity #Malware #CI_CD #Windows_Development