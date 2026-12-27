# 본사–지사 IPsec VPN 구축

[English](README.md)

VMware에 Debian 가상 머신 7대로 본사, 지사, 인터넷 구간을 만들고 두 지점을 IPsec 터널로 연결한 개인 프로젝트입니다. 지사 PC는 본사 서버를 내부 주소로 쓰고, 인터넷 구간을 지나는 통신은 암호화됩니다.

**사용 기술:** Debian 13, strongSwan, nftables, BIND 9, tcpdump, VMware

![네트워크 구성도](images/topology.png)

## 네트워크 구성

R2는 인터넷 역할을 합니다. R2에는 본사 내부 네트워크로 가는 경로가 없어, 터널을 거치지 않으면 지사에서 본사 내부 주소에 닿을 수 없습니다.

| 장비 | 역할 | 주소 |
| --- | --- | --- |
| R1 | 본사 방화벽, VPN | 210.110.10.1, 192.168.10.254 |
| R2 | 인터넷 구간 | 210.110.10.254, 210.110.20.254, 110.28.77.1 |
| R3 | 지사 라우터, VPN | 210.110.20.1, 172.16.10.254 |
| ns | DNS, 웹 서버 | 192.168.10.1 |
| Client1 | 본사 PC | 192.168.10.101 |
| Client2 | 지사 PC | 172.16.10.101 |
| InternetClient | 외부 PC | 110.28.77.101 |

주소는 모두 VMware 가상 네트워크 안에서만 쓰는 테스트용 주소입니다.

## 설정

| 파일 | 하는 일 |
| --- | --- |
| [`configs/R1/ipsec.conf`](configs/R1/ipsec.conf) | 본사 쪽 터널 설정 |
| [`configs/R3/ipsec.conf`](configs/R3/ipsec.conf) | 지사 쪽 터널 설정 |
| [`configs/R1/nftables.conf`](configs/R1/nftables.conf) | 본사 방화벽, NAT, 외부에 여는 서비스 |
| [`configs/R3/nftables.conf`](configs/R3/nftables.conf) | 지사 NAT |
| [`configs/ipsec.secrets.example`](configs/ipsec.secrets.example) | 키 파일 형식 (실제 키는 없음) |

### 터널

R1과 R3가 `192.168.10.0/24`와 `172.16.10.0/24`를 연결합니다. 양쪽 모두 AES-256-GCM과 ECP-384를 쓰고, 끝에 `!`를 붙여 정해 둔 암호 방식만 협상하도록 했습니다.

### 방화벽

R1은 지나가는 통신을 기본으로 차단합니다. 외부에는 웹(80, 443)과 DNS(53)만 열었습니다.

지사 통신에는 따로 규칙을 두었습니다.

```
meta ipsec exists ip saddr 172.16.10.0/24 ip daddr 192.168.10.0/24 accept
```

`meta ipsec exists`는 IPsec에서 복호화된 패킷에만 맞습니다. 암호화되지 않은 패킷은 출발지가 지사 주소여도 이 규칙에 해당하지 않습니다.

### DNS

ns의 BIND 9는 View로 내부와 외부에 다른 주소를 알려 줍니다. 내부 View의 `match-clients`에 `172.16.10.0/24`를 추가해, 지사 PC도 `www.test.com`을 내부 주소로 받습니다.

```
추가 전  www.test.com → 210.110.10.1
추가 후  www.test.com → 192.168.10.1
```

## 확인

**터널이 연결됐습니다.** R1에서 `ESTABLISHED`와 `INSTALLED, TUNNEL`, AES-256-GCM과 ECP-384를 확인했습니다.

```
root@R1:~# ipsec statusall
Security Associations (1 up, 0 connecting):
  IPSec[1]: ESTABLISHED 21 seconds ago, 210.110.10.1[210.110.10.1]...210.110.20.1[210.110.20.1]
  IPSec[1]: IKE proposal: AES_GCM_16_256/PRF_HMAC_SHA2_384/ECP_384
  IPSec{1}:  INSTALLED, TUNNEL, reqid 1, ESP SPIs: cb06b5ff_i c0650b40_o
  IPSec{1}:   192.168.10.0/24 === 172.16.10.0/24
```

**통신이 암호화됩니다.** Client2에서 본사 서버로 핑을 보내는 동안 R2에서는 양방향 모두 ESP 패킷으로 보였습니다. SPI(`cb06b5ff`, `c0650b40`)도 R1의 터널 정보와 같습니다.

```
root@R2:~# tcpdump -i any -n -c 10 esp
03:27:25.110990 ens34 In  IP 210.110.20.1 > 210.110.10.1: ESP(spi=0xcb06b5ff,seq=0x1a), length 120
03:27:25.111015 ens33 Out IP 210.110.20.1 > 210.110.10.1: ESP(spi=0xcb06b5ff,seq=0x1a), length 120
03:27:25.113265 ens33 In  IP 210.110.10.1 > 210.110.20.1: ESP(spi=0xc0650b40,seq=0x16), length 120
03:27:25.113278 ens34 Out IP 210.110.10.1 > 210.110.20.1: ESP(spi=0xc0650b40,seq=0x16), length 120
```

R2에서 ICMP만 골라 캡처했을 때는 한 건도 잡히지 않았습니다.

```
root@R2:~# tcpdump -i any -n icmp
0 packets captured
0 packets received by filter
0 packets dropped by kernel
```

## 문제 해결

### 1. 터널은 연결됐지만 핑이 가지 않는 문제

**문제:** 터널은 `ESTABLISHED`였지만, Client2에서 본사 서버로 보낸 핑에 R2가 응답했습니다.

```
root@Client2:~# ping -c 4 192.168.10.1
From 210.110.20.254 icmp_seq=1 Destination Net Unreachable
4 packets transmitted, 0 received, +4 errors, 100% packet loss
```

**원인:** R3의 SNAT 규칙이 출발지 주소를 `210.110.20.1`로 먼저 바꿨습니다. 터널은 출발지가 `172.16.10.0/24`인 패킷만 받기 때문에, 핑이 인터넷 구간으로 나갔습니다.

**해결:** R3의 SNAT 규칙 위에 예외를 추가하고, 반대 방향을 위해 R1에도 같은 예외를 넣었습니다.

```
ip saddr 172.16.10.0/24 ip daddr 192.168.10.0/24 accept
oifname "ens33" ip saddr 172.16.10.0/24 snat to 210.110.20.1
```

### 2. 터널로 들어온 패킷이 본사에서 사라지는 문제

**문제:** R2의 오류 응답은 사라졌지만 핑의 응답이 돌아오지 않았습니다.

**원인:** R1의 터널 카운터에 들어온 패킷은 4개, 나간 양은 0바이트로 표시됐습니다.

```
IPSec{1}:  AES_GCM_16_256, 336 bytes_i (4 pkts, 101s ago), 0 bytes_o, rekeying in 36 minutes
```

패킷이 R1까지는 왔고, `FORWARD`의 기본 차단 정책에 막혔다는 뜻이었습니다.

**해결:** 방화벽을 모두 여는 대신, IPsec에서 복호화된 지사 통신만 허용했습니다. 그 뒤 Client2와 본사 서버 사이에 핑이 오갔습니다.

## 설정 적용

주소, 라우팅, IP 포워딩을 먼저 설정한 뒤 R1과 R3에서 실행합니다.

```sh
apt install -y strongswan strongswan-charon nftables

# 라우터에 맞는 ipsec.conf와 nftables.conf를 /etc에 복사하고,
# 공유 키를 /etc/ipsec.secrets에 넣습니다.

nft -c -f /etc/nftables.conf      # 문법이 맞으면 아무것도 나오지 않습니다
systemctl restart nftables
systemctl restart strongswan-starter
ipsec statusall
```

Debian 13에서는 `ipsec` 명령이 `strongswan-charon`에 들어 있고, `strongswan`만 설치하면 깔리지 않습니다.
