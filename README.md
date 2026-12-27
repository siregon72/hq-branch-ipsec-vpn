# HQ–Branch IPsec VPN

[한국어](README.ko.md)

A personal project that connects a headquarters network and a branch network with a site-to-site IPsec tunnel, built on seven Debian virtual machines in VMware. The branch PC reaches the HQ server at its internal address, and the traffic stays encrypted on the internet segment.

**Tools:** Debian 13, strongSwan, nftables, BIND 9, tcpdump, VMware

![Network topology](images/topology.png)

## Network

R2 plays the role of the internet. It has no route to the internal HQ network, so the branch cannot reach HQ addresses without the tunnel.

| Device | Role | Address |
| --- | --- | --- |
| R1 | HQ firewall, VPN | 210.110.10.1, 192.168.10.254 |
| R2 | Internet segment | 210.110.10.254, 210.110.20.254, 110.28.77.1 |
| R3 | Branch router, VPN | 210.110.20.1, 172.16.10.254 |
| ns | DNS, web server | 192.168.10.1 |
| Client1 | HQ PC | 192.168.10.101 |
| Client2 | Branch PC | 172.16.10.101 |
| InternetClient | External PC | 110.28.77.101 |

All addresses are used only inside the VMware virtual networks.

## Configuration

| File | What it does |
| --- | --- |
| [`configs/R1/ipsec.conf`](configs/R1/ipsec.conf) | HQ side of the tunnel |
| [`configs/R3/ipsec.conf`](configs/R3/ipsec.conf) | Branch side of the tunnel |
| [`configs/R1/nftables.conf`](configs/R1/nftables.conf) | HQ firewall, NAT and published services |
| [`configs/R3/nftables.conf`](configs/R3/nftables.conf) | Branch NAT |
| [`configs/ipsec.secrets.example`](configs/ipsec.secrets.example) | Format of the key file, without a real key |

### Tunnel

R1 and R3 connect `192.168.10.0/24` and `172.16.10.0/24`. Both sides use AES-256-GCM and ECP-384. The `!` at the end of each proposal stops them from negotiating anything else.

### Firewall

R1 drops forwarded traffic by default. From outside, only web (80, 443) and DNS (53) are open.

Branch traffic has its own rule:

```
meta ipsec exists ip saddr 172.16.10.0/24 ip daddr 192.168.10.0/24 accept
```

`meta ipsec exists` matches only packets that IPsec has decrypted. A packet that arrives unencrypted does not match, even if its source address looks like the branch.

### DNS

BIND 9 on ns uses views to give internal and external clients different answers. I added `172.16.10.0/24` to `match-clients` in the internal view, so the branch PC now gets the internal address of `www.test.com`.

```
Before  www.test.com → 210.110.10.1
After   www.test.com → 192.168.10.1
```

## Verification

**The tunnel is up.** R1 shows `ESTABLISHED` and `INSTALLED, TUNNEL` with AES-256-GCM and ECP-384.

```
root@R1:~# ipsec statusall
Security Associations (1 up, 0 connecting):
  IPSec[1]: ESTABLISHED 21 seconds ago, 210.110.10.1[210.110.10.1]...210.110.20.1[210.110.20.1]
  IPSec[1]: IKE proposal: AES_GCM_16_256/PRF_HMAC_SHA2_384/ECP_384
  IPSec{1}:  INSTALLED, TUNNEL, reqid 1, ESP SPIs: cb06b5ff_i c0650b40_o
  IPSec{1}:   192.168.10.0/24 === 172.16.10.0/24
```

**The traffic is encrypted.** While Client2 was pinging the HQ server, the packets crossed R2 as ESP in both directions. The SPIs (`cb06b5ff`, `c0650b40`) match the ones on R1.

```
root@R2:~# tcpdump -i any -n -c 10 esp
03:27:25.110990 ens34 In  IP 210.110.20.1 > 210.110.10.1: ESP(spi=0xcb06b5ff,seq=0x1a), length 120
03:27:25.111015 ens33 Out IP 210.110.20.1 > 210.110.10.1: ESP(spi=0xcb06b5ff,seq=0x1a), length 120
03:27:25.113265 ens33 In  IP 210.110.10.1 > 210.110.20.1: ESP(spi=0xc0650b40,seq=0x16), length 120
03:27:25.113278 ens34 Out IP 210.110.10.1 > 210.110.20.1: ESP(spi=0xc0650b40,seq=0x16), length 120
```

A capture on R2 filtered to ICMP found nothing.

```
root@R2:~# tcpdump -i any -n icmp
0 packets captured
0 packets received by filter
0 packets dropped by kernel
```

## Troubleshooting

### 1. The tunnel was up, but pings did not get through

**Problem:** The tunnel was `ESTABLISHED`, but R2 answered Client2's pings to the HQ server.

```
root@Client2:~# ping -c 4 192.168.10.1
From 210.110.20.254 icmp_seq=1 Destination Net Unreachable
4 packets transmitted, 0 received, +4 errors, 100% packet loss
```

**Cause:** R3's SNAT rule changed the source address to `210.110.20.1` first. The tunnel only takes packets from `172.16.10.0/24`, so the pings went out to the internet segment instead.

**Fix:** I added an exception above the SNAT rule on R3, and the matching one on R1 for the other direction.

```
ip saddr 172.16.10.0/24 ip daddr 192.168.10.0/24 accept
oifname "ens33" ip saddr 172.16.10.0/24 snat to 210.110.20.1
```

### 2. Packets came out of the tunnel but never reached the server

**Problem:** The error from R2 was gone, but the pings still got no reply.

**Cause:** R1's tunnel counters showed 4 packets in and 0 bytes out.

```
IPSec{1}:  AES_GCM_16_256, 336 bytes_i (4 pkts, 101s ago), 0 bytes_o, rekeying in 36 minutes
```

The packets had reached R1, and the default drop policy of the `FORWARD` chain discarded them.

**Fix:** Instead of opening the firewall, I allowed only branch traffic that IPsec had decrypted. Pings between Client2 and the HQ server then worked.

## Applying the files

Set up the addresses, routes and IP forwarding first. Then, on R1 and R3:

```sh
apt install -y strongswan strongswan-charon nftables

# Copy ipsec.conf and nftables.conf for this router to /etc,
# and put the shared key in /etc/ipsec.secrets.

nft -c -f /etc/nftables.conf      # prints nothing when the syntax is fine
systemctl restart nftables
systemctl restart strongswan-starter
ipsec statusall
```

On Debian 13, the `ipsec` command comes from `strongswan-charon`, which `strongswan` alone does not install.
