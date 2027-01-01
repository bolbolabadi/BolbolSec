# Loopayeh Host: The Single-File Server That Delivers the ElNino PS5 WebKit Chain

![Loopayeh Host: The Single-File Server That Delivers the ElNino PS5 WebKit Chain](loopayeh-host-the-single-file-server-that-delivers-the-elnino-ps-543b4f.png)

## What Loopayeh Host is

Loopayeh Host is a packaged delivery server for the **ElNino** PlayStation 5 WebKit jailbreak chain. According to the README supplied with the release, it ships as a single-file Windows program, `loopayeh-host.exe`, with the exploit chain, the page assets and the installer payload all embedded inside the executable. At run time it needs no internet connection, no Node.js and no Python installation — the whole bundle is self-contained.

The tool does not contain a novel exploit of its own. Its contribution is the delivery layer: it turns a chain that would otherwise need to be hosted somewhere reachable by the console into a local, offline, one-click operation on the operator's own LAN.

## The delivery mechanism

The architecture is the interesting part, and the README is explicit about it:

- The host answers DNS queries so that `manuals.playstation.net` resolves to the PC's LAN address instead of Sony's infrastructure.
- HTTPS on port **443** serves the bundled WebKit page to the console's help browser, which is reached through **Settings → User's Guide**.
- HTTP on port **80** serves the installer ELF to `elfldr` on the console.

In other words, the tool hijacks a first-party hostname that the console trusts by design and impersonates it on the local network. The README instructs the operator to accept a certificate warning if one appears, which is consistent with the host presenting a certificate the console does not trust; a `--cert PATH` option exists for supplying an alternative certificate.

## Supported firmware and what gets installed

The README enumerates supported PS5 firmware as **14.00, 14.10, 14.20, 14.22, 14.23, 14.40 and 14.42**, described as "14.00 and above." No CVE identifier, patch level or fixed-version information accompanies the release, and the material does not establish whether firmware above 14.42 remains affected or whether any specific system update remediates the chain.

When the chain completes, the Loopayeh installer loads and installs the **Loopayeh Autoloader** as a homescreen application. The README states that after installation the operator restores DNS to **Automatic**, reboots the console, and the Autoloader then runs fully offline from cache.

## What ships in the release

| File | Description (per the README) |
| --- | --- |
| `release/loopayeh-host_v1.00.exe` | Windows host — run it directly |
| `release/loopayeh-host_v1.00.py` | Python source of the host (same as `host.py`) |
| `release/loopayeh-host_v1.00.elf` | Installer ELF for installing the Loopayeh Autoloader on an already-jailbroken PS5 (sent with elfldr / Payload Manager) |

The README states the same files are attached to the GitHub release. The Python source being published alongside the binary is a useful detail: it gives analysts something to read even though the packaged executable is what most operators will actually run.

## Documented setup workflow

The README describes a linear, operator-driven procedure:

1. Close any other PS5 host that is using ports **53 / 443 / 80**.
2. Run `loopayeh-host_v1.00.exe`, and allow access if Windows Firewall prompts.
3. The console window displays the PC's LAN address, for example:

```
PC LAN IP : 192.168.100.3
```

4. On the console, open **Settings → Network → Set Up Internet Connection**, select the connection, then **Advanced Settings → DNS Settings → Manual**. The primary DNS is set to the PC IP shown in the window; the secondary DNS is set to `0.0.0.0`.
5. On the console, open **Settings → User's Guide**. The bundled page loads and the chain starts automatically; progress is visible in the on-screen **Logs** panel. The README notes that if the page does not load the User's Guide should be reopened, and that a certificate warning should be accepted if it appears.
6. When the chain completes, the Loopayeh installer loads and installs the Loopayeh Autoloader homescreen app. DNS is then returned to **Automatic** and the console is rebooted.
7. The Loopayeh Autoloader is launched from the homescreen and runs fully offline from cache.

## Console UI

The host ships with a terminal interface rather than a browser dashboard. Per the README it clears the terminal at startup so the layout fits one screen, keeps a compact header with the Loopayeh icon pinned while the page is running, and streams activity into a `LIVE LOG` box. Accent colours are selectable through `--theme cyan|violet|green|amber|pink` (default `cyan`, or the `LOOPAYEH_THEME` environment variable), with `--no-color` and `--no-animation` available for restrained or scripted environments.

## Command-line reference

The documented invocation surface, reproduced from the README:

```
loopayeh-host.exe [--ip IP] [--bind 0.0.0.0]
                  [--dns-port 53] [--https-port 443] [--http-port 80]
                  [--upstream auto|IP[,IP]|none] [--payload local|github]
                  [--no-dns] [--no-https] [--no-http] [--cert PATH]
                  [--theme cyan|violet|green|amber|pink] [--no-color]
                  [--no-animation] [--add-firewall] [--version] [--help]
```

Flags the README explains in detail:

- `--ip 192.168.x.y` — selects the PC address to advertise when the machine has several adapters.
- `--theme ...` — sets the console accent colour.
- `--add-firewall` — requires Administrator rights and adds Windows Firewall rules for UDP 53, TCP 80 and TCP 443.
- `--no-dns --no-https --http-port 8123` — runs a local HTTP preview that can be opened in a PC browser, useful for inspecting the served page without a console in the loop.

Example invocations composed from those documented flags:

```
loopayeh-host_v1.00.exe --ip 192.168.x.y --theme violet
loopayeh-host_v1.00.exe --add-firewall
loopayeh-host_v1.00.exe --no-dns --no-https --http-port 8123
```

The supplied excerpt lists `--bind`, `--dns-port`, `--https-port`, `--http-port`, `--upstream`, `--payload`, `--no-dns`, `--no-https`, `--no-http`, `--cert`, `--version` and `--help` in the usage block but does not elaborate on their semantics beyond the cases above. In particular, the `--payload local|github` selector implies a choice between an embedded payload and one retrieved from GitHub, but the material provided does not describe that behaviour, so it should not be assumed.

## Operational constraints worth knowing

The README documents a Windows-specific conflict: **Internet Connection Sharing (ICS) permanently holds UDP 53** while it is running, which will collide with the host's DNS listener. The supplied excerpt is truncated mid-sentence at exactly this point ("Loopayeh Host de"), so the recommended workaround is not visible in the available material.

The broader constraint set follows from the design: the tool binds privileged ports, offers a firewall-rule helper that must run elevated, and must be reachable from the console over the LAN. In practice the operator is running a binary with administrative rights and exposing services on the local network.

## How it compares to alternatives

The README credits **itsPLK's PS5 WebKit Autoloader** (https://github.com/itsPLK/ps5-webkit-autoloader) as the origin of the PC-host / User's Guide concept, so the two tools occupy the same design space: a local server that redirects the console's help browser to a hosted chain. What Loopayeh Host adds, according to its own documentation, is packaging rather than exploitation — a single self-contained executable with the chain and payload embedded, a console UI with themes and live logs, a firewall helper, and a separate installer ELF for consoles that are already jailbroken.

Compared with hosting the underlying **ElNino** chain (https://github.com/BreadJS/elnino, GPL-3.0, credited to BreadJS, Ascend and GK1899) directly, Loopayeh Host is a wrapper: the exploit credit belongs entirely to the chain's authors, and the README attributes userland read/write to SSN (Jaden Miller), a "NaN subscription for GLM 5.3" to TFujiwara, 14.00 support fixes to n13ldo, and 14.40 / 14.42 support to siddhi ^^. Anyone assessing the tool therefore has to assess two separate things: the chain, and the distribution wrapper around it.

## Security analysis for defenders

The tool is not a scored vulnerability and should not be tracked as one. Its security significance is twofold.

First, on the console side, a successful run produces a persistent bypass of the platform's code-signing and integrity model on the affected firmware — arbitrary unsigned code execution and a homescreen-resident loader that survives offline. The barrier to entry is user cooperation, not technical sophistication: the console must be pointed at a manual DNS resolver and the help browser opened deliberately.

Second, and more relevant to most enterprises, the host side inverts the usual trust question. A user is asked to run an unsigned executable as Administrator, punch holes in Windows Firewall for UDP 53, TCP 80 and TCP 443, and answer DNS for a Sony hostname on the corporate LAN. Because the binary embeds the chain and installer, its contents cannot be verified from the README alone against the credited GPL-3.0 sources — a supply-chain consideration the documentation does not address.

The delivery pattern also leaves network-visible artefacts that are straightforward to reason about: an internal host answering DNS on UDP 53, TLS on 443 for `manuals.playstation.net` being served from a LAN address rather than Sony infrastructure, a workstation listening simultaneously on 53, 80 and 443, and firewall-rule creation events matching those ports. Consoles configured with a manual resolver pointing at an internal address are another observable state.

## What the sources do not establish

The material is self-reported project documentation, and it is incomplete: the excerpt truncates in the ICS discussion, several command-line flags are listed without explanation, and there is no technical detail on the underlying WebKit flaw, no reliability or success-rate data, no crash analysis and no independent validation. No in-the-wild exploitation is reported. The aggregator listing carrying the release shows a publication timestamp of 2026-12-31, which sits oddly against the firmware versions discussed and should be treated as unverified metadata rather than a reliable date. Claims about stability, success rate or the existence of a fix are not supported by anything in the available context.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=loopayeh-host-the-single-file-server-that-delivers-the-elnino-ps-543b4f)

#Loopayeh_Host #PS5_Jailbreak #ElNino #Exploit_Delivery #WebKit #Network_Defense