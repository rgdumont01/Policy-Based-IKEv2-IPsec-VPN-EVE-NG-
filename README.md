# Policy-Based IKEv2 IPsec VPN Between Two Branch Sites (EVE-NG)

## Topology

<img width="1807" height="895" alt="Screenshot_1-1-2027_144211_192 168 1 140" src="https://github.com/user-attachments/assets/cb4d4365-bd86-41bf-9eca-1b35d043bac3" />


I built this lab around two branch sites, Branch Site 1 (AS 4409) and Branch Site 2 (AS 6764), connected across a simulated service provider (AS 6609). Each site has three access switches (one per floor), a distribution switch, and an edge router.

### VLANs and Endpoints

| Site | Floor | Access Switch | VLAN | Subnet | Endpoints |
|------|-------|---------------|------|--------|-----------|
| 1 | 1 | ASW1-1 | 10 (SalesA) | 192.168.0.0/24 | Node6, VPC7 |
| 1 | 2 | ASW2-1 | 20 (IT) | 192.168.1.0/24 | VPC8, VPC9 |
| 1 | 3 | ASW3-1 | 30 (HR) | 192.168.2.0/24 | VPC10, VPC11 |
| 2 | 1 | ASW1-2 | 40 (SalesB) | 192.168.4.0/24 | VPC15, VPC16 |
| 2 | 2 | ASW2-2 | 50 (Finance) | 192.168.5.0/24 | VPC17, VPC18 |
| 2 | 3 | ASW3-2 | 60 (Exec) | 192.168.6.0/24 | VPC19, VPC20 |

### Switching Layout

Both sites follow the same pattern:

- ASW1 connects to DSW1 over two links (Gi1/0 and Gi1/1).
- ASW1 connects to ASW2 over two links (Gi0/2 and Gi0/3).
- ASW2 (Gi1/0) connects to ASW3 (Gi0/0) over a single link.
- DSW1 (Gi0/0) connects to the edge router (Gi0/0) over a point-to-point link: 192.168.100.0/30 at Site 1 and 192.168.101.0/30 at Site 2.

### Service Provider Transit

The provider core is PE1, P1, P2, PE2, and P3, addressed from 203.0.113.0/24. P3 connects to an INTERNET node (AS 9459).

| Link | Interfaces | Addresses |
|------|------------|-----------|
| R1-1 to PE1 | Gi0/1 to Gi0/1 | 203.0.113.1 / .2 |
| PE1 to P1 | Gi0/2 to Gi0/2 | 203.0.113.5 / .6 |
| PE1 to P2 | Gi0/3 to Gi0/3 | 203.0.113.9 / .10 |
| P1 to PE2 | Gi0/3 to Gi0/3 | 203.0.113.13 / .14 |
| P2 to PE2 | Gi0/0 to Gi0/0 | 203.0.113.17 / .18 |
| PE2 to R1-2 | Gi0/1 to Gi0/1 | 203.0.113.21 / .22 |
| P2 to P3 | Gi0/2 to Gi0/2 | 203.0.113.25 / .26 |
| P3 to INTERNET | Gi0/0 to Gi0/0 | 200.100.0.29 / 200.100.0.30 |

## Technologies Used

**Protocols**
- IKEv2
- IPsec (ESP)
- ICMP (ping) for reachability testing

**IOS VPN Features**
- IKEv2 proposal, policy, keyring (pre-shared key), and profile
- IPsec transform set (`esp-aes 256`, `esp-sha256-hmac`, tunnel mode)
- Crypto map (`CMAP-BRANCH`)
- Extended ACL for interesting traffic (`VPN-TRAFFIC`)

**NAT**
- NAT overload (`ip nat inside source route-map ... overload`)
- NAT exemption using an extended ACL and route-map

**Addressing and Testing**
- VLAN segmentation
- /24 user subnets and /30 distribution-to-edge links
- TEST-NET addressing for the provider core
- Underlay reachability checks and IPsec/NAT counter verification

**Lab Tooling**
- EVE-NG
- Virtual PCs (VPCs) and Node6 as test endpoints

## Architecture & Design Decisions

### Boundary Separation

I kept the edge routers out of the provider's internal IGP. The customer sites and the carrier core are separate domains, so core protocols are not extended into the branches. Transit relies on PE-advertised/connected reachability and routing at the edge.

Edge routing method: OSPF

### Underlay Before Overlay

Before working on crypto, I verified bidirectional reachability between the external interfaces of R1-1 (Gi0/1) and R1-2 (Gi0/1). If the peers cannot reach each other, IKEv2 cannot negotiate, and it is much easier to find that problem before adding VPN configuration on top of it.

<img width="596" height="80" alt="Screenshot 2027-01-01 150306" src="https://github.com/user-attachments/assets/adad7536-39e0-40e8-88d5-a89bdb2bc615" />

### Why Policy-Based Instead of Route-Based

This lab has one pair of VPN peers and a known set of subnets, so a crypto map was a reasonable fit. The ACL states exactly which traffic gets encrypted: Site 1's three subnets to Site 2's three subnets, mirrored on the other side.

The trade-off is maintenance. Every new subnet means updating the VPN ACL on both routers, along with the NAT exemption. If I needed dynamic routing across the tunnel or had to scale to more sites, I would move to a route-based design using VTI or GRE over IPsec.

### VPN Parameters

| Component | Setting |
|-----------|---------|
| IKEv2 encryption | aes-cbc-256 |
| IKEv2 integrity | sha256 |
| DH group | 14 |
| IKEv2 lifetime | 86400 seconds |
| Authentication | Pre-shared key |
| IPsec transform set | esp-aes 256, esp-sha256-hmac |
| IPsec mode | Tunnel |
| Crypto map | CMAP-BRANCH, applied to Gi0/1 |

### Addressing Caveat

Both edge links and the provider core are carved from one TEST-NET block, 203.0.113.0/24. That works in a controlled lab. A production design would typically assign distinct public or loopback peer addresses.

## NAT Coexistence & Verification

The edge needs to do two things: encrypt branch-to-branch traffic and NAT traffic headed to the Internet. Without an exemption, IOS would translate the source address before the crypto map evaluated the packet. The packet would then no longer match `VPN-TRAFFIC` and would not be encrypted.

To handle this, the NAT ACL denies the VPN subnet pairs first and then permits other outbound traffic. A route-map references that ACL, and NAT overload references the route-map. A `deny` here does not drop the packet. It only excludes it from translation, so it keeps its original addresses and matches the IPsec policy.

I confirmed that the IPsec encaps/decaps counters incremented on cross-VLAN pings, while external/Internet traffic showed NAT translations at the same time.

### Redacted Running Configuration

Pre-shared keys are removed from all snippets.

**R1-1**

~~~text
crypto ikev2 proposal PROP-BRANCH
 encryption aes-cbc-256
 integrity sha256
 group 14
!
crypto ikev2 policy POL-BRANCH
 match fvrf any
 proposal PROP-BRANCH
!
crypto ikev2 keyring KR-R1-2
 peer R1-2
  address 203.0.113.22
  pre-shared-key local ************
  pre-shared-key remote ************
 !
crypto ikev2 profile PROF-R1-2
 match identity remote address 203.0.113.22 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR-R1-2
!
crypto ipsec transform-set TS-BRANCH esp-aes 256 esp-sha256-hmac
 mode tunnel
!
crypto map CMAP-BRANCH 10 ipsec-isakmp
 set peer 203.0.113.22
 set transform-set TS-BRANCH
 set ikev2-profile PROF-R1-2
 match address VPN-TRAFFIC
!
interface GigabitEthernet0/0
 ip address 192.168.100.2 255.255.255.252
 ip nat inside
 ip virtual-reassembly in
 duplex auto
 speed auto
 media-type rj45
!
interface GigabitEthernet0/1
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
 ip virtual-reassembly in
 duplex auto
 speed auto
 media-type rj45
 crypto map CMAP-BRANCH
 router ospf 1
 auto-cost reference-bandwidth 100000
 network 192.168.0.0 0.0.255.255 area 0
 default-information originate
!
ip nat inside source route-map RM-NAT interface GigabitEthernet0/1 overload
ip route 0.0.0.0 0.0.0.0 203.0.113.2
!
ip access-list extended NAT-EXEMPT-VPN
 deny   ip 192.168.0.0 0.0.3.255 192.168.4.0 0.0.3.255
 permit ip 192.168.0.0 0.0.3.255 any
 permit ip any any
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.0.0 0.0.3.255 192.168.4.0 0.0.3.255
!
route-map RM-NAT permit 10
 match ip address NAT-EXEMPT-VPN
~~~

**R1-2**

~~~text
crypto ikev2 proposal PROP-BRANCH
 encryption aes-cbc-256
 integrity sha256
 group 14
!
crypto ikev2 policy POL-BRANCH
 match fvrf any
 proposal PROP-BRANCH
!
crypto ikev2 keyring KR-R1-1
 peer R1-1
  address 203.0.113.1
  pre-shared-key local LabVpnKey123
  pre-shared-key remote LabVpnKey123
 !
crypto ikev2 profile PROF-R1-1
 match identity remote address 203.0.113.1 255.255.255.255
 authentication remote pre-share
 authentication local pre-share
 keyring local KR-R1-1
!
crypto ipsec transform-set TS-BRANCH esp-aes 256 esp-sha256-hmac
 mode tunnel
!
crypto map CMAP-BRANCH 10 ipsec-isakmp
 set peer 203.0.113.1
 set transform-set TS-BRANCH
 set ikev2-profile PROF-R1-1
 match address VPN-TRAFFIC
!
interface GigabitEthernet0/0
 ip address 192.168.101.2 255.255.255.252
 ip nat inside
 ip virtual-reassembly in
 duplex auto
 speed auto
 media-type rj45
!
interface GigabitEthernet0/1
 ip address 203.0.113.22 255.255.255.252
 ip nat outside
 ip virtual-reassembly in
 duplex auto
 speed auto
 media-type rj45
 crypto map CMAP-BRANCH
 !
router ospf 1
 auto-cost reference-bandwidth 100000
 network 192.168.0.0 0.0.255.255 area 0
 default-information originate
!
ip nat inside source route-map RM-NAT interface GigabitEthernet0/1 overload
ip route 0.0.0.0 0.0.0.0 203.0.113.21
!
ip access-list extended NAT-EXEMPT-VPN
 deny   ip 192.168.4.0 0.0.3.255 192.168.0.0 0.0.3.255
 permit ip 192.168.4.0 0.0.3.255 any
 permit ip any any
ip access-list extended VPN-TRAFFIC
 permit ip 192.168.4.0 0.0.3.255 192.168.0.0 0.0.3.255
!
route-map RM-NAT permit 10
 match ip address NAT-EXEMPT-VPN

~~~

### Verification Output

**`show crypto ikev2 sa`**

~~~text
IPv4 Crypto IKEv2  SA

Tunnel-id Local                 Remote                fvrf/ivrf            Status
1         203.0.113.1/500       203.0.113.22/500      none/none            READY
      Encr: AES-CBC, keysize: 256, PRF: SHA256, Hash: SHA256, DH Grp:14, Auth sign: PSK, Auth verify: PSK
      Life/Active Time: 86400/492 sec

~~~

**`show crypto ipsec sa`**

~~~text
interface: GigabitEthernet0/1
    Crypto map tag: CMAP-BRANCH, local addr 203.0.113.1

   protected vrf: (none)
   local  ident (addr/mask/prot/port): (192.168.0.0/255.255.252.0/0/0)
   remote ident (addr/mask/prot/port): (192.168.4.0/255.255.252.0/0/0)
   current_peer 203.0.113.22 port 500
     PERMIT, flags={origin_is_acl,}
    #pkts encaps: 23, #pkts encrypt: 23, #pkts digest: 23
    #pkts decaps: 17, #pkts decrypt: 17, #pkts verify: 17
    #pkts compressed: 0, #pkts decompressed: 0

~~~

**`show ip nat translations`**

~~~text
Pro Inside global      Inside local       Outside local      Outside global
icmp 203.0.113.1:32716 192.168.0.10:32716 200.100.0.29:32716 200.100.0.29:32716
icmp 203.0.113.1:32972 192.168.0.10:32972 200.100.0.29:32972 200.100.0.29:32972
icmp 203.0.113.1:33228 192.168.0.10:33228 200.100.0.29:33228 200.100.0.29:33228
icmp 203.0.113.1:33740 192.168.0.10:33740 200.100.0.29:33740 200.100.0.29:33740
icmp 203.0.113.1:33996 192.168.0.10:33996 200.100.0.29:33996 200.100.0.29:33996
icmp 203.0.113.1:35532 192.168.0.10:35532 200.100.0.29:35532 200.100.0.29:35532
icmp 203.0.113.1:35788 192.168.0.10:35788 200.100.0.29:35788 200.100.0.29:35788

~~~

## Repository Contents & AI Transparency Note

**The .unl EVE-NG file can be found attached to this repo**

**Note:** AI assisted in drafting and editing this README. The lab build, topology, and technical details are mine.
