# strongSwan on Ubuntu 24.04: Building a Site-to-Site IPsec VPN With swanctl

![strongSwan on Ubuntu 24.04: Building a Site-to-Site IPsec VPN With swanctl](strongswan-on-ubuntu-24-04-building-a-site-to-site-ipsec-vpn-wit-5a8479.png)

## Overview

strongSwan is an open-source IPsec implementation used to build encrypted tunnels between Linux hosts and gateways. A published walkthrough at [kalilinuxtutorials.com](https://kalilinuxtutorials.com/strongswan-ipsec-vpn-ubuntu/) demonstrates a specific, current deployment pattern: an IPv4 site-to-site VPN between two Ubuntu Server 24.04 LTS gateways, negotiated with IKEv2 and authenticated with a randomly generated pre-shared key, configured entirely through `swanctl.conf`.

The choice of `swanctl.conf` is the editorial point of the piece. The guide deliberately avoids the older `ipsec.conf` format and the `starter`-based service layout that most legacy tutorials still teach, and instead installs `charon-systemd` plus `strongswan-swanctl`. The author cites the official strongSwan installation documentation as distinguishing this package set from the legacy installation — a distinction that matters because the two service families are not meant to run concurrently.

## What a site-to-site tunnel buys you

A site-to-site VPN connects two private networks through an encrypted gateway-to-gateway link. The scenario the source uses is the classic one: a branch office reaching services on a headquarters network without those services being exposed directly to the internet. Only the two gateways hold public addresses; the protected subnets stay private and are identified on the wire by IPsec traffic selectors.

| Setting | Site A | Site B |
|---|---|---|
| Gateway public IP | 203.0.113.10 | 198.51.100.20 |
| Gateway LAN IP | 10.10.0.1 | 10.20.0.1 |
| Private network | 10.10.0.0/24 | 10.20.0.0/24 |
| IKE identity | vpn-a.example.com | vpn-b.example.com |

The source states explicitly that the public addresses are documentation placeholders and must be replaced with real ones. The IKE identity strings are configuration identifiers only and do not require public DNS records. Prerequisites are sudo access on both gateways, non-overlapping private networks, and control over both the host firewalls and any upstream firewall. The example also assumes each public IP is assigned directly to its gateway; cloud instances sitting behind public-IP translation need the local address configuration adjusted.

## Installation

The package installation is deliberately minimal. On both gateways:

```bash
sudo apt update
sudo apt install charon-systemd strongswan-swanctl openssl
```

OpenSSL is installed purely as a random-number source for key generation. The source warns against running `strongswan.service` and `strongswan-starter.service` at the same time, and advises reviewing the existing configuration before changing packages on a gateway that is already serving VPN traffic.

The installed build can be checked with the swanctl CLI:

```bash
swanctl --version
```

## Generating the pre-shared key

A single 256-bit secret is produced once, on a trusted administrative machine, and copied securely to both gateways:

```bash
openssl rand -hex 32
```

The guide is specific about secret hygiene: use a different secret for every gateway pair, transfer it out of band, and keep it away from tickets, public repositories, screenshots, and shared documents. In the configuration that follows, the literal token `REPLACE_WITH_RANDOM_SECRET` stands in for the generated value.

## Configuring Site A

The guide backs up any pre-existing `swanctl.conf` before touching it, then creates the new file with restrictive permissions *before* the secret is written into it:

```bash
sudo test ! -f /etc/swanctl/swanctl.conf || \
sudo cp -a /etc/swanctl/swanctl.conf /etc/swanctl/swanctl.conf.backup

sudo install -m 600 /dev/null /etc/swanctl/site-to-site.conf
sudo nano /etc/swanctl/site-to-site.conf
```

The connection definition for Site A, as published:

```text
connections {
  office-vpn {
    version = 2
    local_addrs = 203.0.113.10
    remote_addrs = 198.51.100.20
    encap = yes
    proposals = aes256-sha256-modp2048
    local {
      auth = psk
      id = vpn-a.example.com
    }
    remote {
      auth = psk
      id = vpn-b.example.com
    }
    children {
      office-lans {
        local_ts = 10.10.0.0/24
        remote_ts = 10.20.0.0/24
        esp_proposals = aes256-sha256-modp2048
        start_action = trap
      }
    }
  }
}

secrets {
  ike-office {
    id-a = vpn-a.example.com
    id-b = vpn-b.example.com
    secret = "REPLACE_WITH_RANDOM_SECRET"
  }
}
```

Site B is configured symmetrically, with the local and remote addresses and identities swapped. Once the file is correct, it is promoted to the default configuration path with the same restrictive mode:

```bash
sudo install -m 600 /etc/swanctl/site-to-site.conf /etc/swanctl/swanctl.conf
```

The source is explicit that this copy step applies to a fresh, dedicated gateway. If `swanctl.conf` already contains other VPN connections, the `connections` and `secrets` sections are merged into the existing file rather than replacing it.

## Reading the configuration

Four directives carry most of the operational meaning:

- **`local_ts` / `remote_ts`** are the traffic selectors — the source and destination networks the IPsec policy protects. Everything else in the tunnel definition exists to negotiate how those prefixes are encrypted.
- **`start_action = trap`** installs a trap policy, so the tunnel is established on demand when traffic matches the selectors rather than being held up permanently. The source presents this as a deliberate design choice; the practical consequence is that tunnel state is traffic-dependent, which affects both first-packet latency and how you monitor the link.
- **`encap = yes`** forces ESP into UDP encapsulation. The stated rationale is firewalling simplicity: the tunnel then uses UDP ports 500 and 4500 and does not require a separate native-ESP rule. NAT-T is therefore always in effect rather than negotiated on demand.
- **`proposals` / `esp_proposals`** are both set to `aes256-sha256-modp2048` — AES-256 with SHA-256 and a 2048-bit finite-field Diffie-Hellman group, applied identically to the IKE exchange and the child SA.

## Verification and the parts the excerpt does not show

The article's introduction promises firewall rules and a packet-level verification step confirming that traffic crosses the encrypted tunnel. The available excerpt is truncated mid-sentence in the section about integrating the connection and secret blocks into an existing file, so the firewall-rule specifics and the exact verification procedure are not visible. No verification command is reproduced here because the source material does not expose it.

## How it compares

The comparison the source actually makes is internal to strongSwan: the `charon-systemd` / `strongswan-swanctl` / `swanctl.conf` stack versus the legacy `starter`-based installation with `ipsec.conf`. The guide positions the former as the current path and treats the latter as the subject of older tutorials, while cautioning that both service families must not run simultaneously.

A comparison against other VPN technologies — WireGuard, OpenVPN, or other IPsec implementations — is not present in the provided material and is therefore not asserted here.

## Limitations of the source

No strongSwan release number is pinned anywhere in the guide, so no version-specific statement can be made. There is no CVE, advisory, or vulnerability content in the material; it is prescriptive deployment guidance. The published timestamp (2026-12-29) postdates the Ubuntu 24.04 LTS platform the guide targets, which is an editorial metadata inconsistency rather than a technical finding.

[Full story](https://bolbolabadi.ir/en/tool.php?slug=strongswan-on-ubuntu-24-04-building-a-site-to-site-ipsec-vpn-wit-5a8479)

#strongSwan #IPsec #swanctl #IKEv2 #VPN #LinuxSecurity