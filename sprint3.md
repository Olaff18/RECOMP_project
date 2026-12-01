# Sprint 3

## M1B - Team 3

| Name                  | Student Number | Role / Site Responsibility |
| --------------------- | -------------- | -------------------------- |
| Nuno Cunha            | 1211689        | *Oporto (HQ)*              |
| *João Fernandes*      | *1211681*      | *Warsaw (BR1)*             |
| *Michał Binek*        | *1260224*      | *Munich (BR2)*             |
| *Francisco Magalhães* | *1170589*      | *The Vault*                |


### 1. Vault

#### 1.1 VLAN's configuration and connections

To configure the VLANs in the Vault, we did the following:
- On *SW10*, created *VLAN 40*, used by the internal network, *VLAN 50 (NATIVE)*, used for untagged traffic on the trunk, and *VLAN 99 (BLACKHOLE)*, used for the ports that are not in use.
- On *SW9*, created *VLAN 100 (SERVERS)*, used by the DMZ, as well as *VLAN 50 (NATIVE)* and *VLAN 99 (BLACKHOLE)*.

- Vault-SW10

```
vlan 40
 name SERVERS
!
vlan 50
 name NATIVE
!
vlan 99
 name BLACKHOLE
!
```

- Vault-SW09

```
vlan 100
 name SERVERS
!
vlan 50
 name NATIVE
!
vlan 99
 name BLACKHOLE
!
```

To verify the configuration, we ran the command *show vlan brief* on both switches:

- SW10

![](prints/vault/VLAN-SW10.png)

- SW9

![](prints/vault/VLAN-SW9.png)

The VLANs were created with the intended names on each switch.

#### 1.2 Configure Layer 2 Switch

To configure the ports on both switches, we did the following:
- On *SW10*:
    - Set *FastEthernet0/1–10* to *access* mode in *VLAN 40*, for the hosts of the internal network.
    - Configured *GigabitEthernet0/1*, the uplink towards *RT1*, as a trunk carrying *VLAN 40*, with *VLAN 50* as the native VLAN. On the router side, this VLAN is terminated on the subinterface *GigabitEthernet0/1.40*.
    - Assigned all the remaining ports (*FastEthernet0/11–24* and *GigabitEthernet0/2*) to *VLAN 99 (BLACKHOLE)* and shut them down, so a device plugged into them has no network access.
- On *SW9*:
    - Set *FastEthernet0/1–10* to *access* mode in *VLAN 100*, for the DMZ servers.
    - Configured *GigabitEthernet0/1*, the uplink towards the *Vault* router, and *GigabitEthernet0/2*, the downlink towards *RT1*, as trunks carrying *VLAN 100*, with *VLAN 50* as the native VLAN. This way, both routers have an interface in the DMZ network.

- Vault-SW10

```
interface range FastEthernet0/1-10
 description ACCESS VLAN SERVERS
 switchport mode access
 switchport access vlan 40
 no shutdown
!
interface range GigabitEthernet0/1
 description UPLink to Vault RT1
 switchport mode trunk
 switchport trunk allowed vlan 40
 switchport native vlan 50
!
interface range FastEthernet0/11-24, GigabitEthernet0/2
 description NOT IN USE
 switchport mode access
 switchport access vlan 99
 shutdown
!
```

- Vault-SW09

```
interface range FastEthernet0/1-FastEthernet0/1-10
 description ACCESS VLAN SERVERS
 switchport mode access
 switchport access vlan 100
 no shutdown
!
interface range GigabitEthernet0/1
 description UPLink to Vault (Router with WAN Access)
 switchport mode trunk
 switchport trunk allowed vlan 100
 switchport native vlan 50
!
interface range GigabitEthernet0/2
 description DownLink to RT1-Vault
 switchport mode trunk
 switchport trunk allowed vlan 100
 switchport native vlan 50
!
```

To verify the configuration, we ran the command *show interfaces trunk* on both switches, to confirm the trunk ports and the allowed VLANs:

- SW10

![](prints/vault/Trunk-SW10.png)

- SW9

![](prints/vault/Trunk-SW9.png)

#### 1.3 Configure L3 router IP addresses

To configure the router interfaces, we did the following:
- On the *Vault* router:
    - Enabled IPv6 routing with the command *ipv6 unicast-routing*.
    - Created the subinterface *GigabitEthernet0/1.100*, using *802.1Q* encapsulation for VLAN 100, and assigned it the first address of the DMZ, in IPv4 (*10.31.111.1/24*) and IPv6 (*2001:AAA:1:10::1/64*), with the link-local address *fe80::1*. This is the IPv4 gateway of the DMZ.
- On *RT1*:
    - Enabled IPv6 routing with the command *ipv6 unicast-routing*.
    - Created the subinterface *GigabitEthernet0/2.100*, for VLAN 100, and assigned it its DMZ addresses: *10.31.111.6/24* in IPv4 and *2001:AAA:1:10::6/64* in IPv6, with the link-local address *fe80::6*. This is the IPv6 gateway of the DMZ.
    - Created the subinterface *GigabitEthernet0/1.40*, for VLAN 40, and assigned it the first address of the internal IPv6 network (*2001:DB8:1:10::1/64*), which is the gateway of the internal hosts.
    - Added a default route towards the *Vault* router (*10.31.111.1*), so all IPv4 traffic leaving *RT1* is sent through the Vault's WAN connection.

Manually setting the link-local addresses (*fe80::1* and *fe80::6*) makes them easy to identify, instead of using the ones automatically generated from the MAC address.

- Vault

```
ipv6 unicast-routing
!
interface GigabitEthernet0/1.100
 description GATEWAY for DMZ Network in Vault Location
 encapsulation dot1Q 100
 ip address 10.31.111.1 255.255.255.0
 ipv6 address 2001:AAA:1:10::1/64
 ipv6 address fe80::1 link-local
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
```

- RT1-Vault

```
ipv6 unicast-routing
!
interface GigabitEthernet0/1.40
 description GW Interface for Vault Users network
 encapsulation dot1q 40
 ipv6 address 2001:DB8:1:10::1/64
 no shutdown
!
interface GigabitEthernet0/1
 no shutdown
!
interface GigabitEthernet0/2.100
 description WAN interface (Connection via DMZ)
 encapsulation dot1q 100
 ip address 10.31.111.6 255.255.255.0
 ipv6 address 2001:AAA:1:10::6/64
 ipv6 address fe80::6 link-local
 no shutdown
!
interface GigabitEthernet0/2
 no shutdown
!
ip route 0.0.0.0 0.0.0.0 10.31.111.1
!
```

To verify the configuration, we ran the following commands on both routers:

- *show ip interface brief*, to confirm the IPv4 addresses and the state of the subinterfaces:

![](prints/vault/IPv4-Interfaces.png)

- *show ipv6 interface brief*, to confirm the global and link-local IPv6 addresses:

![](prints/vault/IPv6-Interfaces.png)

#### 1.4 DMZ

To create the DMZ, we did the following:
- Connected the *DNS*, *FTP*, *HTTP* and *Email* servers to *SW9*, in *VLAN 100*.
- Configured each server in dual stack, with static IPv4 and IPv6 addresses from the block assigned to our group:
    - IPv4 network: *10.31.111.0/24*, using the *Vault* router (*10.31.111.1*) as the default gateway;
    - IPv6 network: *2001:AAA:1:10::/64*, using *RT1* (*2001:AAA:1:10::6*) as the default gateway.
- Set a manual link-local address on each server, matching the last value of its global address.

| Server | IPv4 Address | IPv6 Address | Link-Local |
| --- | --- | --- | --- |
| HTTP/HTTPS | 10.31.111.2/24 | 2001:AAA:1:10::2/64 | fe80::2 |
| FTP | 10.31.111.3/24 | 2001:AAA:1:10::3/64 | fe80::3 |
| Email | 10.31.111.4/24 | 2001:AAA:1:10::4/64 | fe80::4 |
| DNS | 10.31.111.5/24 | 2001:AAA:1:10::5/64 | fe80::5 |

| Device | IPv4 Address | IPv6 Address | Link-Local |
| --- | --- | --- | --- |
| Vault Gi0/1.100 (Gateway) | 10.31.111.1/24 | 2001:AAA:1:10::1/64 | fe80::1 |
| RT1 Gi0/2.100 | 10.31.111.6/24 | 2001:AAA:1:10::6/64 | fe80::6 |

To make the DMZ reachable from the other locations, we updated the EIGRP configuration on the *Vault* router, advertising the DMZ network (*10.31.111.0/24*). Through the redistribution configured in *RT Oporto*, this network is also advertised into OSPF.

- Vault

```
router eigrp 1
 network 10.31.111.0 0.0.0.255
!
```

To verify the configuration, the following tests were carried out:

- On one of the servers, we checked the IP configuration to confirm the static IPv4 and IPv6 addresses and gateways:

![](prints/vault/DMZ-Server-Config.png)

- On *RT Oporto*, we ran *show ip route eigrp* to confirm that the DMZ network was being learned:

![](prints/vault/DMZ-EIGRP-Oporto.png)

The network *10.31.111.0/24* appears with the code *D*, meaning it was learned through EIGRP from the *Vault* router.

#### 1.5 Configure DHCP

To configure DHCPv6 on *RT1* for the internal network, we did the following:
- Created a DHCPv6 pool named *USERs-Stateless*, which provides:
    - The *DNS server* address, pointing to the DNS server in the DMZ (*2001:AAA:1:10::5*);
    - The *domain name* *RECOMP2627M1B03.recomp.com*.
- On the interface, enabled the *other-config-flag*, telling the hosts to generate their own IPv6 address through *SLAAC*, from the prefix advertised by the router, and to get the remaining information (DNS and domain name) from the DHCPv6 server. This is known as *stateless DHCPv6*, since the router does not keep track of the addresses given to the hosts.
- Associated the *USERs-Stateless* pool to the interface with the command *ipv6 dhcp server*.

- RT1-Vault

```
ipv6 dhcp pool USERs-Stateless
 dns-server 2001:AAA:1:10::5
 domain-name RECOMP2627M1B03.recomp.com
!
interface GigabitEthernet0/1
 ipv6 nd other-config-flag
 ipv6 dhcp server USERs-Stateless
!
```

To verify the configuration, the following tests were carried out:

- On *RT1*, we ran *show ipv6 dhcp pool* to check the pool settings:

![](prints/vault/DHCPv6-Pool.png)

- On one of the internal hosts, we ran *ipconfig /all* to confirm that it received an IPv6 address from the *2001:DB8:1:10::/64* network, along with the DNS server and domain name:

![](prints/vault/DHCPv6-Host.png)

#### 1.6 ACLs

To protect the *Vault* router from traffic coming from the Internet, we created the extended ACL *Vault-Inbound-ACL* and applied it inbound on *GigabitEthernet0/0/0*, the interface connected to the Internet. From top to bottom, the ACL does the following:
- Line 10 permits DHCP traffic (*bootps*) from the provider's DHCP server (*209.165.200.158*), so the router can keep receiving its public address.
- Lines 20 to 100 block *external spoofing*, denying packets coming from the Internet with source addresses that should never appear there:
    - *0.0.0.0/8*, *127.0.0.0/8* (loopback) and *169.254.0.0/16* (link-local);
    - The private ranges *10.0.0.0/8*, *172.16.0.0/12* and *192.168.0.0/16*;
    - The internal Munich range *192.186.166.0/23*;
    - *224.0.0.0/4* (multicast) and *240.0.0.0/4* (reserved).
- Line 110 denies packets with the router's own public address (*203.0.113.2*) as the source.
- Lines 120 to 140 permit *GRE* traffic from the other sites' tunnel endpoints (*192.0.2.97*, *193.136.60.147* and *209.165.200.129*) to the router. Since OSPF and EIGRP run inside the tunnels, this also allows the routing protocols to work.
- Lines 150 to 170 permit the ICMP *echo-reply*, *ttl-exceeded* and *unreachable* messages, so *ping* and *traceroute* started from the router still work.
- Line 180 permits TCP traffic from *established* sessions, which are replies to connections started by the router.
- Line 190 permits DNS replies from *8.8.8.8*.
- Line 200 denies all other traffic directed to the router's public address.
- Lines 210 to 250 deny traffic directed to the other routers' addresses (*10.42.59.193*, *10.42.59.197*, *10.0.0.1*, *10.0.0.5* and *10.0.0.9*).
- Line 260 permits all remaining traffic, which is the transit traffic going to the hosts and servers.

- Vault

```
ip access-list extended Vault-Inbound-ACL
    10 permit udp host 209.165.200.158 host 203.0.113.1 eq bootps
    20 deny ip 0.0.0.0 0.255.255.255 any
    30 deny ip 10.0.0.0 0.255.255.255 any
    40 deny ip 127.0.0.0 0.255.255.255 any
    50 deny ip 169.254.0.0 0.0.255.255 any
    60 deny ip 172.16.0.0 0.15.255.255 any
    70 deny ip 192.168.0.0 0.0.255.255 any
    80 deny ip 192.186.166.0 0.0.1.255 any
    90 deny ip 224.0.0.0 15.255.255.255 any
    100 deny ip 240.0.0.0 15.255.255.255 any
    110 deny ip host 203.0.113.2 any
    120 permit gre host 192.0.2.97 host 203.0.113.2
    130 permit gre host 193.136.60.147 host 203.0.113.2
    140 permit gre host 209.165.200.129 host 203.0.113.2
    150 permit icmp any host 203.0.113.2 echo-reply
    160 permit icmp any host 203.0.113.2 ttl-exceeded
    170 permit icmp any host 203.0.113.2 unreachable
    180 permit tcp any host 203.0.113.2 established
    190 permit udp host 8.8.8.8 eq domain host 203.0.113.2
    200 deny ip any host 203.0.113.2
    210 deny ip any host 10.42.59.193
    220 deny ip any host 10.42.59.197
    230 deny ip any host 10.0.0.1
    240 deny ip any host 10.0.0.5
    250 deny ip any host 10.0.0.9
    260 permit ip any any
!
interface GigabitEthernet0/0/0
 ip access-group Vault-Inbound-ACL in
!
```

To verify the configuration, the following tests were carried out:

- On the *Vault* router, we ran *show access-lists* to confirm the ACL entries and their match counters:

![](prints/vault/ACL-Matches.png)

- On the *Vault* router, we ran *show ip eigrp neighbors* to confirm that the EIGRP adjacency through the tunnel stayed up with the ACL applied:

![](prints/vault/ACL-EIGRP.png)

#### 1.7 Connectivity Tests

- DMZ server to the Vault gateway (IPv4/IPv6)

![](prints/vault/Server-Gateway-IPv4.png)

- DMZ server to RT1 (IPv4/IPv6)

![](prints/vault/Server-RT1-IPv6.png)

- Internal host to the User Gateway (IPv6)

![](prints/vault/Host-DNS-IPv6.png)

As is presented, connectivity was achieved.

### 1. DNS configuration in the Vault

#### 5.6 DNS configuration

The DNS server in the DMZ (*10.31.111.5* / *2001:AAA:1:10::5*) is responsible for the Vault's domain and its subdomains:
- *vault.recomp2627m1b03.recomp.com*
- *www.vault.recomp2627m1b03.recomp.com*
- *ftp.vault.recomp2627m1b03.recomp.com*
- *mail.vault.recomp2627m1b03.recomp.com*

To make these names resolvable, we did the following on the DNS server:
- Created an *A record* (IPv4) and an *AAAA record* (IPv6) for each name, so it can be resolved over both protocols, matching the dual stack configuration of the servers:
    - *vault* and *www.vault* point to the HTTP/HTTPS server;
    - *ftp.vault* points to the FTP server;
    - *mail.vault* points to the Email server.
- Added an *NS record* for the Oporto domain, pointing to the Oporto DNS server, together with an *A record* for that server. This way, the Vault DNS server knows which server is responsible for Oporto's names and where to send those queries.

| Name | Type | Value |
| --- | --- | --- |
| ftp.vault.recomp2627m1a01.recomp.com | A | 10.31.111.3 |
| ftp.vault.recomp2627m1a01.recomp.com | AAAA | 2001:AAA:1:10::3 |
| mail.vault.recomp2627m1a01.recomp.com | A | 10.31.111.4 |
| mail.vault.recomp2627m1a01.recomp.com | AAAA | 2001:AAA:1:10::3 |
| oporto.recomp2627m1a01.recomp.com | NS | 192.168.3.2 |
| vault.recomp2627m1b03.recomp.com | A | 10.31.111.1 |
| vault.recomp2627m1b03.recomp.com | AAAA | 2001:AAA:1:10::1 |
| www.vault.recomp2627m1a01.recomp.com | A | 10.31.111.2 |
| www.vault.recomp2627m1a01.recomp.com | AAAA | 2001:AAA:1:10::2 |

![](prints/vault/DNS-Records.png)

Since the hosts get their DNS settings from DHCP, the DHCPv6 pool on *RT1* was updated with the Vault's domain name and the address of the Vault DNS server:
- *dns-server* is set to the DMZ DNS server (*2001:AAA:1:10::5*);
- *domain-name* is set to *vault.recomp2627m1b03.recomp.com*, so the hosts can resolve the short names (for example *www*) without typing the full domain.

- RT1-Vault

```
ipv6 dhcp pool USERs-Stateless
 dns-server 2001:AAA:1:10::5
 domain-name vault.recomp2627m1b03.recomp.com
!
```
