# 关 (Guān) — EX7000 → FreshTomato

Turning an end-of-life Netgear Nighthawk EX7000 range extender into a small,
hardened Linux router for a home lab.

**关 (Guān)** is a fortified mountain pass, the checkpoint between two
territories: 一夫当关，万夫莫开, "one man holds the pass, ten thousand cannot
force it." That's this box's eventual job, standing between a home network and a lab.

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
(DNS, DHCP, admin over HTTPS).

## Plan

1. **Stage 1 (current):** air-gapped lab. Own LAN, no uplink. A place to learn
   FreshTomato and practice Wi-Fi security on a network I own.
2. **Stage 2:** a segment firewall behind the main router, walling a lab
   network off from home devices.
3. **Never:** the internet-facing edge. The firmware runs an old Broadcom SDK
   kernel (2.6.36). That's fine for a lab, not for the front door.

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
