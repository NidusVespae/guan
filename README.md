# 关 (Guān) — EX7000 → FreshTomato

Turning an end-of-life Netgear Nighthawk EX7000 range extender into a small,
hardened Linux router for a home lab.

**关 (Guān)** is a fortified mountain pass, the checkpoint between two
territories: 一夫当关，万夫莫开, "one man holds the pass, ten thousand cannot
force it." That's this box's job now: it stands between a home network and a lab.

## Why

The EX7000's stock firmware was last updated in **April 2022** (V1.0.1.112).
The unit I had was on **V1.0.1.80**, below the fixes for several Netgear
advisories, including a pre-auth command injection rated CVSS 9.6
(PSV-2020-0562, fixed in 1.0.1.104). Out of the box it broadcast an **open**
Wi-Fi network and exposed a kernel-level USB-sharing service (KCodes NetUSB)
to anyone who joined.

**FreshTomato** is maintained open-source router firmware for Broadcom ARM
devices. It replaces Netgear's closed, extender-only firmware with a full
router OS. You control the radios, the firewall, and every listening port.

## Result: attack surface before vs. after

Scanned over a direct cable from a Linux box (`nmap -sS -p-` and
`nmap -sU --top-ports 100`). Full output is in [`scans/`](scans/).

| | Stock Netgear V1.0.1.80 | FreshTomato 2026.5 |
|---|---|---|
| **TCP** | 80, 1990, 8200, 20005, 33344 | **53, 443** |
| **UDP** | 137, 1900, 5353 | **53, 67** |
| **Admin UI** | plain HTTP, reachable over Wi-Fi | HTTPS only, wired only |
| **Wi-Fi** | open, default SSID | radios off until configured |
| **NetUSB (no auth)** | 20005 + 33344 (`NetUSB 1.02.64`) | gone |
| **UPnP / DLNA / NetBIOS / mDNS** | on | gone |

Before: nine exposed services. After: three, all of which a router needs
(DNS, DHCP, admin over HTTPS). Stage 2 later added a fourth — key-only SSH on
the LAN — for headless admin.

## Stages

1. **Stage 1 — done.** Air-gapped lab router: own LAN, no uplink. A clean place
   to learn FreshTomato and practice Wi-Fi security on a network I own.
2. **Stage 2 — done.** A segment firewall behind the main router: a lab network
   that reaches the internet but is walled off from the home network, both ways.
   See [Stage 2 — segment firewall](#stage-2--segment-firewall) below.
3. **Never:** the internet-facing edge. The firmware runs an old Broadcom SDK
   kernel (2.6.36). That's fine for a lab, not for the front door — it sits
   *behind* the home's real router, never in front of it.

## Stage 2 — segment firewall

关 now sits between two networks. Its **WAN port cables into a LAN port on the
home router** — so it's double-NAT, behind the home's real gateway, never the
edge. Its own LAN and Wi-Fi are the lab segment, and 关 is the lab's gateway.

One firewall rule makes it a **one-way membrane**: the lab reaches the internet,
but never the home network.

```
iptables -I FORWARD -i br0 -d <home-subnet>/24 -j DROP
```

The reverse is closed for free — the lab lives behind 关's NAT, so home devices
have no route into it. Verified from a lab machine: a ping to the home router is
100% loss, a ping to the internet still replies. (IPv6 wasn't active on the lab,
so there was no v6 path to wall off.)

Two things bit, both written up in [`RUNBOOK.md` §8](RUNBOOK.md):

- **"Allow Wireless Access" was off** from Stage 1, so once 关 moved to its
  permanent spot its admin was unreachable over Wi-Fi — and the only way to turn
  wireless access back on is *through* that admin page. Flip it on before you
  pull the wired path.
- **A Scripts → Firewall rule is saved, not live, until the firewall restarts.**
  "Saved" is not "running." Test the wall itself, never the confirmation.

## Contents

- [`RUNBOOK.md`](RUNBOOK.md): the full flash, including what *didn't* work.
- [`hashes/SHA256SUMS`](hashes/SHA256SUMS): every image used, verified.
- [`scans/`](scans/): before/after nmap output (MACs redacted).

Firmware images aren't in the repo. Download them from
[freshtomato.org](https://freshtomato.org) and Netgear, then check them against
`hashes/SHA256SUMS`.

## Disclaimer

Flashing third-party firmware can brick a device and voids any warranty. This
documents what worked on one unit. Only flash hardware you own.
