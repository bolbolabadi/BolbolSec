# PolinRider Targets 375 GitHub Repositories Through Blockchain-Backed Loaders

![PolinRider Targets 375 GitHub Repositories Through Blockchain-Backed Loaders](https://cybersecuritynews.com/wp-content/uploads/2026/11/Hackers-Hide-PolinRider-Malware-in-375-GitHub-Repositories-to-Execute-Malicious-Code.webp)

A software-supply-chain campaign attributed to PolinRider inserted a Python loader into 375 public GitHub repositories, expanding the malware’s reach across open-source projects without relying on compromised packages published through PyPI or npm.

SafeDep.io identified the malicious loader on the repositories’ default branches on November 24, 2026, following a report by Jay Maier of Rising Sun Solutions. The affected repositories belonged to 260 accounts, and 370 received a malicious push during November 2026. Those figures describe the reach of the compromised source code rather than the number of infected systems.

## How the loader operates

Researchers found the same 58-line Python loader in every affected repository. In 363 cases, attackers placed it inside a planted package, commonly in a directory named `utils`. The most frequent filename was `session.py`, which appeared 183 times.

The other 12 loaders were inserted into `conftest.py`. Because pytest imports this file while collecting tests, the malicious code may run before an individual test starts. Other repositories could trigger the loader when an application starts and imports the planted module.

Once executed, the Python loader reads the input data of the latest transaction sent by a designated Ethereum wallet to itself. As of November 24, that transaction contained approximately 31 KB of JavaScript. The retrieved script uses a second wallet to locate the command-and-control server and passes additional code to a separate Node.js process.

This arrangement gives the operators an indirect mechanism for redirecting activity. The address of the command-and-control server can change without modifying the loader in every repository. It also means that a simple search for a hard-coded malicious URL may not reveal the infrastructure.

SafeDep did not retrieve the additional code supplied by the server. Its ultimate objective, persistence mechanisms, data-theft capabilities, and any other post-exploitation behavior therefore remain unknown.

## Routine development activity can trigger execution

The relevant risk begins when code runs, not when someone merely opens or clones a repository. Running a test suite may cause pytest to import a malicious `conftest.py`. Starting an application may cause its entry point to import the planted module.

In three applications checked by SafeDep, the documented startup commands failed because Python could not find the planted package. This prevented execution in those tests, but it was an accidental barrier rather than a security control. A developer who corrected the import path or otherwise made the package resolvable could activate the loader without understanding what the change exposed.

The use of Python’s standard library also makes dependency-focused scanning insufficient. The loader does not need to introduce a malicious third-party package because it is embedded directly in repository source files.

## Not every malicious commit was executed

The supplied intelligence distinguishes repository contamination from confirmed execution. SafeDep linked the second wallet to malicious changes in two AsyncAPI Generator pull requests, but maintainers did not merge those changes and no automated build ran them.

Separate PolinRider reporting found that CircuitVerse’s build workflow executed a loader. The contrast illustrates why a malicious commit alone does not establish that a payload ran. Incident responders need to examine which branches were merged, which imports were resolved, which test or startup commands ran, and whether a CI/CD workflow actually processed the affected code.

The context does not establish whether every affected repository received its loader through a merged malicious commit. It also does not provide repository names, affected dependency versions, language versions, operating systems, or release ranges.

## Why clean-looking commits can remain risky

Commit messages are not reliable proof that malware has been removed. SafeDep found two repositories in which commits claiming to remove the malware still contained the loader. Effective triage therefore requires inspecting the current source tree and Git history rather than relying on descriptive commit messages.

The malicious activity also illustrates how open-source collaboration creates a favorable operating environment. A contributor or maintainer may pull a plausible change, execute its tests, or allow CI/CD to process it without treating the repository as a new external dependency. The apparent legitimacy of a familiar project can obscure the risks introduced by source-level modifications.

## Incident scope and assessment

The incident is best understood as a coordinated source-repository compromise rather than a conventional vulnerability affecting a named product version. There is no linked CVE or software release range in the supplied context. The affected surface comprises public GitHub repositories whose default branches contained the PolinRider Python loader.

No confirmed number of compromised machines is available. A host should be considered potentially compromised only where affected code actually ran, particularly when Node.js was installed and able to receive the additional payload. The evidence presented here supports broad distribution and credible execution risk, but it does not reveal the payload’s complete capabilities or establish large-scale exploitation across all 375 repositories.


#PolinRider #GitHubSecurity #SoftwareSupplyChain #PythonMalware #EthereumC2 #Cybersecurity