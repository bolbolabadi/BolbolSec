# nstat Command Guide: Reading Linux Kernel Network Counters Without Packet Capture

![nstat Command Guide: Reading Linux Kernel Network Counters Without Packet Capture](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjOQ0Ky88T6de1zuqufnE9FmvFeylMtpfwDWZRa8Ism8TJRpcQsFX1JMqZMlavmakuB4WTYOEfCb6Kq6Qvm8bEnILQzrZVdZtvgrP35EzqqPt3XmJFQGWXc80_9xjJom_Myxuw9tnaS-c0d6E5AkMvQ_iVgKTHO0k_BVVUTWdmWewdxWJ8gT2fITdA9tppb/s1600/Gemini%203%20Pro%20Vision%20Unlocks%20New%20Vision%20AI%20Capabilities.webp)

## What nstat is

`nstat` is a command-line reader for the network statistics the Linux kernel keeps internally: TCP segments, retransmissions, failed connection attempts, UDP datagram errors and comparable per-protocol tallies. Because the kernel is already counting, `nstat` needs no packet capture, no elevated privileges and no background daemon to display them — according to the source, reading these counters does not require root.

The source positions the tool for Kali Linux users and new administrators who are troubleshooting slow or unreliable networking, which is the natural fit: the counters answer "did something unusual happen?" far more cheaply than a capture-based workflow.

### Quick reference

| Command | Behaviour |
| --- | --- |
| `nstat` | Shows changes since the previous run, then saves a new starting point |
| `nstat -a` | Shows running totals and ignores the saved history |
| `nstat -s` | Shows changes without moving the starting point |
| `nstat -n` | Saves a starting point and prints no counters |
| `nstat -z` | Includes counters whose value is zero |
| `nstat -r` | Resets the saved history |
| `nstat -j` | Prints JSON for scripts |

## Installation

`nstat` ships inside the `iproute2` package alongside `ip` and `ss`, so most Kali Linux installations already have it. The source suggests confirming the binary first:

```bash
nstat -V
```

If the command is missing, install the package:

```bash
sudo apt update
sudo apt install iproute2
```

No version number or kernel release range is established by the provided material, so the behaviour described below should be treated as the documented default rather than a version-specific guarantee.

## How nstat counts, and why the numbers drop

Two independent state machines sit behind every reading, and conflating them is the most common source of confusion.

- **Kernel counters** accumulate as traffic moves and restart from zero after a reboot.
- **The tool's own history** is a small per-user file recording what the previous invocation observed.

A plain `nstat` therefore reports only the *difference* since the last run. On the very first invocation there is no stored baseline, so the output reflects totals since boot — and the second invocation can appear to show counters collapsing to near zero. The same mechanism means `sudo nstat` and an unprivileged `nstat` keep separate histories; alternating between the two produces deltas that cannot be compared directly.

## Reading the output

Each line carries a counter name, a numeric value and a rate. The rate column stays at `0.0` unless a background sampler is running, so in practice the middle column is the one to read. Counter names are prefixed by protocol:

- `Ip` and `Ip6` — IPv4 and IPv6 packets
- `Tcp` and `TcpExt` — TCP connections and extended TCP details
- `Udp` and `Icmp` — UDP datagrams and ICMP messages

## Usage patterns

### Filtering by pattern

Add a pattern to narrow the list, and quote it so the shell does not expand the asterisk as a filename glob:

```bash
nstat -asz 'Tcp*'
```

Here `-a` shows totals, `-s` leaves the saved history untouched and `-z` keeps zero-valued counters visible.

### Measuring a single action

The most reliable method is to bracket the action with an explicit baseline. Assign the variable in your shell to a host you are permitted to reach:

```bash
nstat -n
curl -s -o /dev/null "$TARGET"
nstat
```

Other processes contribute to the same counters, so expect some background noise in the delta.

### Watching counters live

To follow changes continuously, re-run the tool on an interval with `watch` and stop it with `Ctrl+C`:

```bash
watch -n 2 "nstat -s 'TcpRetrans*' 'Udp*Errors'"
```

Because `-s` never advances the starting point, the figures accumulate across the observation window instead of resetting each cycle.

## Counters worth checking

| Counter | What a rise may indicate |
| --- | --- |
| `TcpRetransSegs` | Data was sent again, often due to loss or delay |
| `TcpAttemptFails` | Connection attempts failed |
| `TcpInErrs` | Malformed TCP segments arrived |
| `UdpNoPorts` | Datagrams hit a port with no listener |
| `UdpRcvbufErrors` | A receive buffer was full |
| `TcpExtListenDrops` | A listening service dropped incoming connections |

A single number rarely proves a fault. The source recommends trending counters over time and weighing retransmissions against `TcpOutSegs` so the ratio, not the raw count, is judged. UDP has no built-in resend mechanism, which is why the source treats its error counters differently from TCP retransmission figures when interpreting results.

## A local lab exercise

The source outlines a loopback-only exercise that keeps all traffic on the machine. In one terminal, start a small web server in an empty directory:

```bash
mkdir nstat-lab && cd nstat-lab
python3 -m http.server 8000 --bind 127.0.0.1
```

In a second terminal, save a baseline, make one request and read three counters:

```bash
nstat -n
curl -s -o /dev/null http://127.0.0.1:8000/
nstat -z TcpActiveOpens TcpPassiveOpens TcpRetransSegs
```

A representative result shown in the source is:

```text
#kernel
TcpActiveOpens 1 0.0
TcpPassiveOpens 1 0.0
TcpRetransSegs 0 0.0
```

The client opened one connection and the server accepted one; higher values simply mean other programs were active at the same time. Stop the server with `Ctrl+C` in the first terminal when finished.

## Where nstat stops

Counters establish *that* something happened, not *why*. The source's guidance on choosing an alternative tool is truncated in the available material at exactly that point, so no specific alternative is attributed to it here. What can be said is that `nstat` occupies the same `iproute2` package as `ip` and `ss`, and that the source frames it as a first-pass diagnostic that points the administrator toward deeper inspection when a counter alone is inconclusive.

## Practical notes

- Use `-n` deliberately before a change and `nstat` after it whenever a clean delta matters.
- Prefer `-s` for accumulating over an observation window and `-a` when the absolute since-boot totals are wanted.
- Keep privilege level consistent between compared runs.
- Use `-j` when feeding counters into scripts or dashboards, and `-z` when the absence of a counter is itself informative.
- Expect background traffic from other processes to contaminate any before/after measurement.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=nstat-command-guide-reading-linux-kernel-network-counters-withou-de933f)

#nstat #iproute2 #Linux_networking #network_troubleshooting #observability #command_line