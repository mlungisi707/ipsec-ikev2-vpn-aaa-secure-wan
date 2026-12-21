<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6EE7B7,50:0F4C81,100:1E3A8A&height=230&section=header&text=IPsec%20IKEv2%20VPN%20%2B%20AAA&fontSize=50&fontColor=ffffff&fontAlignY=38&desc=Secure%20Site-to-Site%20WAN%20with%20RADIUS%20Authentication%2C%20Authorization%20and%20Accounting&descSize=17&descAlignY=60&animation=fadeIn" width="100%" alt="IPsec IKEv2 VPN and AAA banner"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3500&pause=900&color=6EE7B7&center=true&vCenter=true&width=780&lines=Route-based+IKEv2%2FIPsec+tunnel+across+a+simulated+internet;FreeRADIUS+AAA%3A+login%2C+privilege+levels+and+accounting;Tested+with+server+failure%2C+tunnel+failure+and+recovery" alt="Typing animation"/>

<br/>

![Cisco CML](https://img.shields.io/badge/Cisco-CML-34D399?style=for-the-badge&logo=cisco&logoColor=white)
![IOSv](https://img.shields.io/badge/Cisco-IOSv-10B981?style=for-the-badge&logo=cisco&logoColor=white)
![IKEv2](https://img.shields.io/badge/IKEv2-IPsec%20VTI-1D4ED8?style=for-the-badge)
![AAA](https://img.shields.io/badge/AAA-RADIUS-1E40AF?style=for-the-badge)
![FreeRADIUS](https://img.shields.io/badge/FreeRADIUS-3.x-059669?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-1E3A8A?style=for-the-badge&logo=ubuntu&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-0F4C81?style=for-the-badge)

</div>

---

## 📌 Overview

This lab connects an **HQ site** and a **Branch site** across a simulated internet using a **route-based IPsec/IKEv2 VPN** (a VTI tunnel), then secures management access to both gateways with **AAA backed by a FreeRADIUS server**.

The ISP router knows nothing about the private LANs. Every packet between the two sites, including the RADIUS requests that the Branch router sends to the HQ server, must travel inside the encrypted tunnel. The design is then tested the way real networks fail: **AAA server down**, **tunnel down**, and **recovery**.

**Highlights**

- Route-based site-to-site VPN: IKEv2, AES-256, SHA-256, DH group 14, pre-shared key
- Proof that the ISP sees only ESP, with no ping, SSH or RADIUS in clear text
- RADIUS authentication, exec authorization (privilege level sent by the server) and exec accounting
- Two server-side roles: `netadmin` (level 15) and `netops` (level 1)
- Local fallback so a dead AAA server or a dead tunnel never locks engineers out
- Failure and recovery tests with debug output as evidence

---

## 01 · 🧭 Network design

![bar](https://img.shields.io/badge/01-NETWORK%20DESIGN-1E3A8A?style=for-the-badge&labelColor=10B981)

<p align="center">
  <img src="images/01-topology.png" alt="Topology" width="95%">
</p>
<p align="center"><em>Figure 01 · Full lab topology in Cisco CML, all nodes running.</em></p>

### Addressing

| Link / network | Side A | Side B |
|---|---|---|
| HQ-Router Gi0/0 ↔ ISP-Router Gi0/0 | `203.0.113.1/30` | `203.0.113.2/30` |
| Branch-Router Gi0/0 ↔ ISP-Router Gi0/1 | `198.51.100.1/30` | `198.51.100.2/30` |
| HQ LAN | HQ-Router Gi0/1 `10.10.10.1/24` | AAA-Server `10.10.10.10` |
| Branch LAN | Branch-Router Gi0/1 `10.20.20.1/24` | Branch-PC `10.20.20.10` |
| VPN tunnel (Tunnel0) | HQ `172.16.0.1/30` | Branch `172.16.0.2/30` |

### Lab environment

| Component | Platform |
|---|---|
| Simulator | Cisco Modeling Labs (CML) |
| Gateways and ISP | 3 × Cisco IOSv routers |
| HQ switch | Cisco IOSvL2 |
| AAA server | Ubuntu 24.04 with FreeRADIUS 3.x |
| Branch client | Linux node used for ping and SSH tests |

---

## 02 · 🔐 Design summary

![bar](https://img.shields.io/badge/02-DESIGN%20CHOICES%20AND%20KEY%20CONFIG-1E3A8A?style=for-the-badge&labelColor=10B981)

| Area | Choice |
|---|---|
| VPN type | Route-based IPsec using a VTI (`Tunnel0`, `tunnel mode ipsec ipv4`) |
| IKE | IKEv2, AES-CBC-256, SHA-256, DH group 14, PSK authentication, 86400 s lifetime |
| IPsec | ESP with AES-256 and SHA-256 HMAC, tunnel mode |
| Routing | Static default route to the ISP on each gateway, static route to the remote LAN via the tunnel |
| MTU | Tunnel MTU 1400 and TCP MSS 1360 |
| Authentication | RADIUS first, then local (`VTY-LOGIN group RAD-GRP local`); console is local only |
| Authorization | Privilege level returned by the server (`Cisco-AVPair shell:priv-lvl=N`) |
| Accounting | Exec accounting, start-stop, sent to the RADIUS server |
| Roles | `netadmin` = level 15, `netops` = level 1, local `admin` = emergency fallback |
| Resilience | `dead-criteria time 5 tries 2` and `deadtime 2` so a dead server is skipped quickly |
| Scope | ISP-Router stays on local login only; it is not part of the customer network |

<details>
<summary><b>Key configuration (secrets removed)</b></summary>

**HQ-Router: IKEv2 and IPsec**
```text
crypto ikev2 proposal IKE-PROP
 encryption aes-cbc-256
 integrity sha256
 group 14
crypto ikev2 policy IKE-POL
 proposal IKE-PROP
crypto ikev2 keyring KEYRING
 peer BRANCH
  address 198.51.100.1
  pre-shared-key <PSK>
crypto ikev2 profile IKE-PROF
 match identity remote address 198.51.100.1 255.255.255.255
 identity local address 203.0.113.1
 authentication remote pre-share
 authentication local pre-share
 keyring local KEYRING
crypto ipsec transform-set TSET esp-aes 256 esp-sha256-hmac
 mode tunnel
crypto ipsec profile IPSEC-PROF
 set transform-set TSET
 set ikev2-profile IKE-PROF
interface Tunnel0
 ip address 172.16.0.1 255.255.255.252
 ip mtu 1400
 ip tcp adjust-mss 1360
 tunnel source GigabitEthernet0/0
 tunnel destination 198.51.100.1
 tunnel mode ipsec ipv4
 tunnel protection ipsec profile IPSEC-PROF
ip route 10.20.20.0 255.255.255.0 172.16.0.2
```

**HQ-Router: AAA** (the Branch-Router is the same, with its own LAN interface as the RADIUS source)
```text
aaa new-model
radius server AAA-SERVER
 address ipv4 10.10.10.10 auth-port 1812 acct-port 1813
 key <RADIUS_SECRET>
 timeout 3
 retransmit 1
aaa group server radius RAD-GRP
 server name AAA-SERVER
ip radius source-interface GigabitEthernet0/1
radius-server dead-criteria time 5 tries 2
radius-server deadtime 2
aaa authentication login VTY-LOGIN group RAD-GRP local
aaa authentication login CON-LOGIN local
aaa authorization exec VTY-EXEC group RAD-GRP local
aaa accounting exec default start-stop group RAD-GRP
line vty 0 4
 login authentication VTY-LOGIN
 authorization exec VTY-EXEC
line con 0
 login authentication CON-LOGIN
```

**AAA-Server: FreeRADIUS**
```text
# /etc/freeradius/3.0/clients.conf
client HQ-Router     { ipaddr = 10.10.10.1   secret = <RADIUS_SECRET> }
client Branch-Router { ipaddr = 10.20.20.1   secret = <RADIUS_SECRET> }

# /etc/freeradius/3.0/mods-config/files/authorize
netadmin  Cleartext-Password := "<password>"
          Cisco-AVPair = "shell:priv-lvl=15"
netops    Cleartext-Password := "<password>"
          Cisco-AVPair = "shell:priv-lvl=1"
```
</details>

> **Note:** all usernames, passwords, the pre-shared key and the RADIUS secret in this repository are throwaway values for an isolated lab. Some appear in the screenshots.

---

## 03 · 🧱 Underlay: the ISP knows no private networks

![bar](https://img.shields.io/badge/03-UNDERLAY-1E3A8A?style=for-the-badge&labelColor=10B981)

<p align="center">
  <img src="images/02-isp-route-table.png" alt="ISP route table" width="95%">
</p>
<p align="center"><em>Figure 02 · ISP-Router holds only its two connected /30 links. There is no route to 10.10.10.0/24 or 10.20.20.0/24, so the sites can only talk through the VPN.</em></p>

---

## 04 · 🔒 IKEv2 and IPsec tunnel

![bar](https://img.shields.io/badge/04-IKEV2%20AND%20IPSEC%20TUNNEL-1E3A8A?style=for-the-badge&labelColor=10B981)

<p align="center">
  <img src="images/03-ikev2-sa-hq.png" alt="IKEv2 SA on HQ" width="95%">
</p>
<p align="center"><em>Figure 03 · HQ-Router: IKEv2 SA is <code>READY</code> (AES-CBC-256, SHA-256, DH group 14, PSK).</em></p>

<p align="center">
  <img src="images/04-ikev2-sa-branch.png" alt="IKEv2 SA on Branch" width="95%">
</p>
<p align="center"><em>Figure 04 · Branch-Router: the same SA seen from the other side (local and remote addresses swapped).</em></p>

<p align="center">
  <img src="images/05-ipsec-counters.png" alt="IPsec counters" width="95%">
</p>
<p align="center"><em>Figure 05 · Packets are being encrypted and decrypted by the tunnel peer <code>198.51.100.1</code> (more than 23,000 in each direction).</em></p>

<p align="center">
  <img src="images/06-isp-acl-counters.png" alt="ISP ACL counters" width="95%">
</p>
<p align="center"><em>Figure 06 · A counting ACL on the ISP-Router. Only ESP matches. The ICMP, SSH (TCP 22) and RADIUS (UDP 1812) counters stay at zero while ping, SSH logins and RADIUS traffic are running, which proves they all travel inside the tunnel.</em></p>

---

## 05 · 🛡️ AAA with FreeRADIUS

![bar](https://img.shields.io/badge/05-AAA%20WITH%20FREERADIUS-1E3A8A?style=for-the-badge&labelColor=10B981)

### Server and router configuration

<p align="center">
  <img src="images/07-radius-service-radtest.png" alt="radtest" width="95%">
</p>
<p align="center"><em>Figure 07 · The server is active. A valid user gets <code>Access-Accept</code> with <code>shell:priv-lvl=15</code>. A wrong password gets <code>Access-Reject</code>.</em></p>

<p align="center">
  <img src="images/08-aaa-config-hq.png" alt="AAA configuration" width="95%">
</p>
<p align="center"><em>Figure 08 · HQ-Router AAA configuration: method lists for authentication, authorization and accounting, the RADIUS source interface, and dead-server timers.</em></p>

<p align="center">
  <img src="images/09-test-aaa-hq.png" alt="test aaa" width="95%">
</p>
<p align="center"><em>Figure 09 · <code>test aaa</code> from the router: correct password is authenticated (privilege 15 returned), wrong password is rejected.</em></p>

### Privilege levels

<p align="center">
  <img src="images/10-netadmin-level15.png" alt="netadmin level 15" width="95%">
</p>
<p align="center"><em>Figure 10 · SSH from Branch-PC through the tunnel as <code>netadmin</code>. The router places the user at privilege level 15.</em></p>

<p align="center">
  <img src="images/11-netops-level1.png" alt="netops level 1" width="95%">
</p>
<p align="center"><em>Figure 11 · SSH as <code>netops</code>. The server returns level 1, so the user stays in user EXEC mode and configuration commands are not available.</em></p>

### Logging and accounting

<p align="center">
  <img src="images/12-radius-log.png" alt="RADIUS log" width="95%">
</p>
<p align="center"><em>Figure 12 · Server log: successful logins from both <code>HQ-Router</code> and <code>Branch-Router</code> (the Branch request crosses the VPN), plus rejected attempts.</em></p>

<p align="center">
  <img src="images/13-accounting-records.png" alt="Accounting records" width="95%">
</p>
<p align="center"><em>Figure 13 · Accounting records on the server: a Start and a Stop record for each login session with user name.</em></p>

---

## 06 · 💥 Failure and recovery tests

![bar](https://img.shields.io/badge/06-FAILURE%20AND%20RECOVERY%20TESTS-1E3A8A?style=for-the-badge&labelColor=10B981)

### Test A · The RADIUS server stops

<p align="center">
  <img src="images/14-server-stopped.png" alt="Server stopped" width="95%">
</p>
<p align="center"><em>Figure 14 · FreeRADIUS is stopped (<code>inactive</code>).</em></p>

<p align="center">
  <img src="images/15-admin-login-fallback.png" alt="Fallback login" width="95%">
</p>
<p align="center"><em>Figure 15 · The local <code>admin</code> user still logs in to HQ-Router over SSH.</em></p>

<p align="center">
  <img src="images/16-aaa-debug-fallback.png" alt="AAA debug" width="95%">
</p>
<p align="center"><em>Figure 16 · Debug output: the router declares the server dead, finds no active RADIUS servers, uses the local method, and authorization succeeds at level 15.</em></p>

### Test B · The tunnel goes down

<p align="center">
  <img src="images/17-tunnel-shutdown.png" alt="Tunnel shutdown" width="95%">
</p>
<p align="center"><em>Figure 17 · <code>Tunnel0</code> is shut down: ISAKMP goes off and the line protocol drops.</em></p>

<p align="center">
  <img src="images/18-ping-fails-tunnel-down.png" alt="Ping fails" width="95%">
</p>
<p align="center"><em>Figure 18 · With the tunnel down, Branch-PC cannot reach the HQ LAN (100% packet loss). The ISP has no route to it.</em></p>

<p align="center">
  <img src="images/19-admin-login-tunnel-down.png" alt="Local login with tunnel down" width="95%">
</p>
<p align="center"><em>Figure 19 · The Branch-Router is still manageable: the RADIUS server is unreachable, so it falls back to the local <code>admin</code> user.</em></p>

### Recovery

<p align="center">
  <img src="images/20-tunnel-restored-ikev2.png" alt="Tunnel restored" width="95%">
</p>
<p align="center"><em>Figure 20 · <code>no shutdown</code>: ISAKMP comes back and a new IKEv2 SA (tunnel-id 2) reaches <code>READY</code> by itself.</em></p>

<p align="center">
  <img src="images/21-ping-restored.png" alt="Ping restored" width="95%">
</p>
<p align="center"><em>Figure 21 · Branch-PC reaches the AAA-Server again through the tunnel (0% loss).</em></p>

<p align="center">
  <img src="images/22-aaa-server-stats.png" alt="AAA server statistics" width="95%">
</p>
<p align="center"><em>Figure 22 · RADIUS server statistics on HQ-Router: the server is <code>UP</code> again, and the dead-server count and request timeouts show that the router noticed the outages.</em></p>

---

## 07 · ✅ Test results

![bar](https://img.shields.io/badge/07-TEST%20RESULTS-1E3A8A?style=for-the-badge&labelColor=10B981)

| # | Test | Expected | Result | Evidence |
|---|---|---|---|---|
| 1 | ISP route table | No private networks on the ISP | ✅ Pass | Fig. 2 |
| 2 | IKEv2 SA on both gateways | `READY` | ✅ Pass | Fig. 3, 4 |
| 3 | Traffic through the tunnel | Encaps and decaps counters rise | ✅ Pass | Fig. 5 |
| 4 | What the ISP sees | Only ESP, no ICMP, SSH or RADIUS | ✅ Pass | Fig. 6 |
| 5 | RADIUS accept and reject | Valid user accepted, wrong password rejected | ✅ Pass | Fig. 7, 9 |
| 6 | Privilege from the server | `netadmin` = 15, `netops` = 1 | ✅ Pass | Fig. 10, 11 |
| 7 | Logging and accounting | Login result and Start/Stop records on the server | ✅ Pass | Fig. 12, 13 |
| 8 | RADIUS server down | Local `admin` still logs in | ✅ Pass | Fig. 14–16 |
| 9 | Tunnel down | Sites isolated, Branch still manageable locally | ✅ Pass | Fig. 17–19 |
| 10 | Recovery | New IKEv2 SA and full reachability without manual clearing | ✅ Pass | Fig. 20–22 |

---

## 08 · 🧰 Troubleshooting log

![bar](https://img.shields.io/badge/08-TROUBLESHOOTING%20LOG-1E3A8A?style=for-the-badge&labelColor=10B981)

| Problem | Cause | Fix |
|---|---|---|
| `radius server` command rejected | The command only exists after `aaa new-model` | Enter `aaa new-model` first, then the RADIUS block |
| AAA server could not install packages | The lab has no internet access | Attached a temporary NAT External Connector, installed the packages, then removed it |
| `apt` name lookups timed out | DNS settings forced on the NAT interface | Went back to the DNS handed out by the NAT gateway |
| TACACS+ server package not available | It was not found in the Ubuntu 24.04 repositories on this node | Used FreeRADIUS, which gives the same AAA functions for device login |
| SSH to IOSv failed with "no matching key exchange method" | IOSv offers only older SSH algorithms | Added `KexAlgorithms +diffie-hellman-group14-sha1` and `HostKeyAlgorithms +ssh-rsa` to the client SSH config |
| Logins hung and the router log flapped DEAD/ALIVE | Default dead-server timers made every login wait for the full timeout | Added `radius-server dead-criteria time 5 tries 2` and `deadtime 2` |
| `netops` showed privilege 15 | The tester typed `enable`, and the enable secret raised the level | Verified level 1 before using `enable` (see limitations) |

---

## 09 · ⚠️ Known limitations and next steps

![bar](https://img.shields.io/badge/09-LIMITS%20AND%20NEXT%20STEPS-1E3A8A?style=for-the-badge&labelColor=10B981)

- **BlastRADIUS warnings:** the FreeRADIUS log warns that IOSv does not send a `Message-Authenticator`. This is acceptable in an isolated lab, but production devices should run software that supports it.
- **Enable secret is local:** anyone who knows it can raise a level-1 session to level 15. A production design would use `aaa authentication enable` with the AAA server.
- **RADIUS has no per-command control:** command authorization and command accounting need TACACS+.
- **Single AAA server:** a second server would remove the single point of failure (local fallback is the safety net here).
- **Pre-shared key:** certificates (PKI) would scale better and avoid shared secrets.
- **Static routing over the VTI:** a dynamic routing protocol would be the next step for more than two sites.
- **Planned follow-ups:** a dedicated AAA lab (TACACS+ and RADIUS) and an Active Directory integration lab.

---

## 10 · 🎯 Skills demonstrated

![bar](https://img.shields.io/badge/10-SKILLS%20DEMONSTRATED-1E3A8A?style=for-the-badge&labelColor=10B981)

`IPsec` · `IKEv2` · `Route-based VPN (VTI)` · `AAA` · `RADIUS` · `FreeRADIUS` · `Privilege levels` · `Cisco IOS` · `SSH hardening` · `Failover testing` · `Troubleshooting` · `Linux administration` · `Cisco CML`

---

## 11 · 📂 Repository structure

![bar](https://img.shields.io/badge/11-REPOSITORY%20STRUCTURE-1E3A8A?style=for-the-badge&labelColor=10B981)

```text
.
├── README.md
└── images/
    ├── 01-topology.png
    ├── 02-isp-route-table.png
    ├── ...
    └── 22-aaa-server-stats.png
```

The configurations live inside the CML lab and are summarised above with secrets removed, so this repository holds the documentation and evidence only.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E3A8A,50:0F4C81,100:6EE7B7&height=180&section=footer&text=Built%20and%20tested%20by%20Mlungisi&fontSize=28&fontColor=ffffff&fontAlignY=58&desc=Network%20Engineer%20%7C%20Johannesburg%2C%20South%20Africa%20%7C%20IPsec%20IKEv2%20VPN%20and%20AAA%20Lab&descSize=14&descAlignY=78" width="100%" alt="footer banner"/>

</div>
