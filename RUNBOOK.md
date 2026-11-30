# Runbook: EX7000 stock → FreshTomato 2026.5

Done from a Linux desktop (Ubuntu-based, `nmap` + `nmrpflash` from the distro
repos), cabled directly to the extender. **Wi-Fi off on the desktop for the
whole session**, so the extender never touched a real network.

## 0. Identify the device

The EX7000 has no model label on mine. With the extender powered and a client
joined to its network, this page needs no login:

```
http://192.168.1.250/currentsetting.htm
```

It returned `Firmware=V1.0.1.80_1.0.144`, `RegionTag=EX7000_NA`. Note that it
discloses the model and firmware to anyone on the network, no login required.

## 1. Get and verify the images

From freshtomato.org → ARM → 2026.5:

- `Netgear initial files/freshtomato-EX7000-K26ARM-2026.5-initial-64K.zip`.
  A small Netgear-format `.chk` the stock firmware will accept.
- `freshtomato-EX7000-K26ARM-2026.5-VPN-64K.zip`. The full `.trx` build. It's
  the only build offered for this model.

Each folder has its own `SHA256SUM`. Both zips matched. FreshTomato publishes
no signatures, so this proves integrity, not authorship.

Also downloaded the **stock rollback**, Netgear `EX7000-V1.0.1.112_1.0.196.zip`
(the last stock release, built 2022-04-12).

## 2. Baseline scan of stock

```
sudo nmap -sS -p- -T4 -Pn -oN stock-tcp.txt 192.168.1.250
sudo nmap -sU --top-ports 100 -T4 -Pn -oN stock-udp.txt 192.168.1.250
sudo nmap -sV -p80,1990,8200,20005,33344 -Pn -oN stock-tcp-versions.txt 192.168.1.250
```

Port lists: **no spaces after commas.** With spaces, nmap treats everything
after the first space as extra *targets*.

## 3. nmrpflash: didn't work (documented so you can skip it)

```
sudo nmrpflash -i <iface> -f freshtomato-EX7000-K26ARM-2026.5-initial-64K.chk -vvv
```

The bootloader answered (`Received configuration request`) and accepted the
temporary IP, then never sent `TFTP_UL_REQ`. Tried six ways: tight power
timing, `nmcli device set <iface> managed no`, link forced to 100 Mb/s,
`-t 60000`, and blind mode `-B -m <mac>`. Blind mode pushed all 15,425 blocks,
but nothing was written; the device rebooted into stock. This was nmrpflash
0.9.14 from the Ubuntu repos, so a newer build may behave differently.

## 4. What worked: the stock web UI

1. Browse to `http://192.168.1.250`, then **New Extender Setup**.
2. Create the account it demands. It's throwaway, since the flash wipes it.
3. On the mode screen, choose **Setup Later**. Don't join any network.
4. ☰ → Settings → **Firmware Update** → upload the *initial* `.chk`.
5. Hands off. It reboots into FreshTomato **still on `192.168.1.250`**, because
   it keeps stock NVRAM, and asks for HTTP Basic auth (`realm="FreshTomato"`).

**Port map after flashing:** physical port **1 = WAN** (it starts asking for
DHCP), ports 2–5 = LAN. If you're cabled into port 1, nothing will answer.

## 5. Wipe NVRAM, then the full build

Leftover stock settings break the GUI. Saving Basic → Network failed with
`The field "wl_auth" is invalid`. And the 2.4 GHz radio came up **open**.

1. Kill the radio now: Tools → System Commands → `wl -i eth1 radio off`.
2. Administration → Configuration → **Erase all data in NVRAM (thorough)**.
3. Reconnect at `http://192.168.1.1`, login `root` / `admin`.
4. Basic → Network: **untick Enable Wireless on both bands**, then Save. Do
   this first, every time.
5. Administration → Admin Access: new username and password.
6. Administration → Upgrade → the `VPN-64K.trx`. Result:
   `2026.5 K26ARM USB VPN-64K`.

## 6. Lock-down

| Where | Setting |
|---|---|
| Admin Access | Local Access **HTTPS**, Allow Wireless Access **off**, Remote Access **off**, Remote Upgrade **off** |
| SSH / Telnet | both off (SSH comes back later, key-only) |
| USB and NAS | Core USB, Samba, Media Server off |
| Port Forwarding → UPnP | UPnP IGD + PCP/NAT-PMP off |

If you ever enable Samba, note the defaults first: SMBv1 on, a read/write
`/jffs` share, and a hidden share of `/`.

Switching to HTTPS triggers Firefox's self-signed-certificate warning. That's
expected; accept the exception for this device.

## 7. After scan

```
sudo nmap -sS -p- -T4 -Pn -oN ft-tcp.txt 192.168.1.1
sudo nmap -sU --top-ports 100 -T4 -Pn -oN ft-udp.txt 192.168.1.1
```

TCP 53, 443. UDP 53, 67. Done.

## 8. Stage 2: segment firewall

Promoting the air-gapped lab router into a firewall between the home network and
the lab.

### Wiring

- 关's **WAN (port 1)** → a free **LAN** port on the home router. 关 pulls a DHCP
  lease from the home router and NATs its own LAN out through it. Double-NAT, and
  it sits *behind* the home gateway — never the internet edge.
- Lab devices join 关's own Wi-Fi (or its LAN ports). 关 is their gateway.

### Re-open admin, carefully

Stage 1 set Admin Access → "Allow Wireless Access" **off**. Once 关 isn't on the
end of the cable you reach it from, its admin is then unreachable over Wi-Fi —
and the only place to flip that setting is the admin page itself, over the cable.
**Turn "Allow Wireless Access" back on before you pull the wired path.** Learn it
from the version where this cost a round trip across the house.

### Key-only SSH

SSH back on, key-only, LAN side only: Administration → Admin Access → enable the
SSH daemon, password login **off**, and paste the client's public key into
Authorized Keys. No password to guess — you hold the key or you don't.

### The one rule

The lab reaches the internet but never the home network. One `FORWARD` drop does
it, in Administration → Scripts → Firewall:

```
iptables -I FORWARD -i br0 -d <home-subnet>/24 -j DROP
```

`br0` is the lab bridge; `<home-subnet>/24` is the home LAN. Internet traffic has
a public destination, so it's untouched; only lab→home is dropped. The reverse
needs no rule — the lab is behind 关's NAT, invisible from the home side.

**Saved is not live.** Scripts → Firewall rules only load when the firewall
restarts. Reboot 关 (or restart the firewall) after saving, or the rule sits
there doing nothing while the wall is still open.

### Verify

From a machine on the lab:

```
ping -c2 <home-router>     # 100% loss — lab can't reach home
ping -c2 1.1.1.1           # replies — lab still reaches the internet
```

Check the lab isn't handed IPv6 too (`ip -6 addr`, `ip -6 route show default`);
if it is, add a matching `ip6tables` drop or the v4 rule is only half the wall.
On this build IPv6 was off, so v4 was the whole job.
