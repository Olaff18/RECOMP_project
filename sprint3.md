# Sprint 3

## M1B - Team 3

| Name                  | Student Number | Role / Site Responsibility |
| --------------------- | -------------- | -------------------------- |
| Nuno Cunha            | 1211689        |  *The Vault*  |
| *João Fernandes*      | *1211681*      | *Warsaw (BR1)*  *Munich (BR2)*           |
| *Michał Binek*        | *1260224*      | *QoS (all sites) and Security Issues (shared section)* |
| *Francisco Magalhães* | *1170589*      |  *Oporto (HQ)* |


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

### 2. Warsaw and Munich

In this sprint, the Warsaw and Munich branches received:
- a new server, connected to the branch router, that works as the *DNS*, *Email* and *Web* server of the site;
- an access point for *IoT* devices in *VLAN 101*, protected with *WPA2-PSK*;
- the IoT equipment requested by each branch: temperature control at *25 ºC* in Munich, and an alarm with at least two conditions in Warsaw.

The routing protocols, PAT, DHCP and ACLs of both sites were updated to include the new networks.

#### 2.1 Addressing

Our group number is *G = 3*, so the blocks used are *192.168.103.0/27* (Warsaw servers), *192.168.103.32/27* (Warsaw IoT), *192.168.203.0/27* (Munich servers) and *192.168.203.32/27* (Munich IoT).

| Network | Block | Gateway | Static addresses | DHCP range |
| --- | --- | --- | --- | --- |
| Warsaw servers | 192.168.103.0/27 | 192.168.103.30 (*BR1* Gi0/1) | Server: 192.168.103.1 | — |
| Warsaw IoT (VLAN 101) | 192.168.103.32/27 | 192.168.103.33 (HSRP virtual IP) | *MLS4*: .34, *MLS5*: .35 | .36 – .62 |
| Munich servers | 192.168.203.0/27 | 192.168.203.30 (*BR2* Gi0/2) | Server: 192.168.203.1 | — |
| Munich IoT (VLAN 101) | 192.168.203.32/27 | 192.168.203.62 (*BR2* Gi0/1.101) | — | .33 – .61 |

The address conventions are the following:
- In both server networks, the server uses the first host address and the router uses the last one.
- In Munich, the IoT gateway is the last host address, the same convention used by the other gateways of *BR2* since Sprint 1.
- In Warsaw, the IoT network follows the convention of the other Warsaw VLANs: the first host address is the HSRP virtual IP, the second is *MLS4* and the third is *MLS5*.

#### 2.2 Munich: server, routing and PAT

To connect the Munich server, we did the following on *BR2*:
- Configured *GigabitEthernet0/2* with the last address of the server network (*192.168.203.30/27*), marked it as *ip nat inside* and applied the ACL *SERVER-IN* inbound (see 2.8).
- Added the server network and the IoT network to *EIGRP*. Both interfaces were made passive, since there are no routers behind them and EIGRP hellos should not be sent to the server or the IoT devices.
- Added the line *permit 192.168.203.0 0.0.0.63* to *access-list 10*, which is used by PAT. A single /26 entry covers the server network (*.0/27*) and the IoT network (*.32/27*), so both can reach the Internet.

The server was configured with the static address *192.168.203.1/27*, gateway *192.168.203.30* and DNS server *192.168.203.1* (itself).

- BR2

```
interface GigabitEthernet0/2
 description Munich server (DNS, Email, Web)
 ip address 192.168.203.30 255.255.255.224
 ip nat inside
 ip access-group SERVER-IN in
 no shutdown
!
router eigrp 1
 network 192.168.203.0 0.0.0.31
 network 192.168.203.32 0.0.0.31
 passive-interface GigabitEthernet0/2
 passive-interface GigabitEthernet0/1.101
!
access-list 10 permit 192.168.203.0 0.0.0.63
!
```

To verify the configuration, the following tests were carried out:

- On *BR2*, we ran *show ip interface brief* to confirm that *GigabitEthernet0/2* (server) and *GigabitEthernet0/1.101* (IoT) are *up/up* with the correct addresses:

![](prints/sprint3_joao/01-BR2-int-brief.png)

- On *BR1 (Warsaw)*, we ran *show ip route* to confirm that the two new Munich networks are learned through the tunnel. They appear as *O E2* because *RT Oporto* redistributes the EIGRP routes into OSPF:

![](prints/sprint3_joao/02-BR1-route.png)

- From the Munich server, we sent a *ping* to *8.8.8.8* and ran *show ip nat translations* on *BR2*. The server address *192.168.203.1* is translated to the public address of *BR2* (*193.136.60.147*):

![](prints/sprint3_joao/03-PAT.png)

#### 2.3 Warsaw: server, routing and PAT

To connect the Warsaw server, we did the following on *BR1 (Warsaw)*:
- Enabled *GigabitEthernet0/1*, which was shut down and unused since Sprint 1, and configured it with the last address of the server network (*192.168.103.30/27*). It was marked as *ip nat inside* and the ACL *SERVER-IN* was applied inbound (see 2.8).
- Added the server network to *OSPF area 0*. *GigabitEthernet0/1* was already configured as a passive interface, so no OSPF hellos are sent to the server.
- Added the line *permit 192.168.103.0 0.0.0.63* to *access-list 1*, used by PAT. As in Munich, a single /26 entry covers the server network and the IoT network.

The server was configured with the static address *192.168.103.1/27*, gateway *192.168.103.30* and DNS server *192.168.103.1*. It is connected directly to the router with a cross-over cable.

- BR1 (Warsaw)

```
interface GigabitEthernet0/1
 description Warsaw server (DNS, Email, Web)
 ip address 192.168.103.30 255.255.255.224
 ip nat inside
 ip access-group SERVER-IN in
 no shutdown
!
router ospf 1
 network 192.168.103.0 0.0.0.31 area 0
!
access-list 1 permit 192.168.103.0 0.0.0.63
!
```

To verify the configuration, the following tests were carried out:

- On *BR1*, we ran *show ip interface brief* to confirm that *GigabitEthernet0/1* is *up/up* with *192.168.103.30*. On *MLS5*, we ran *show standby brief* to confirm the gateway of the IoT network (see 2.7.2):

![](prints/sprint3_joao/W01-BR1-MLS5.png)

- On *BR2 (Munich)*, we ran *show ip route* to confirm that the two Warsaw networks are learned through the tunnel. They appear as *D EX* because *RT Oporto* redistributes the OSPF routes into EIGRP:

![](prints/sprint3_joao/W02-BR2-route.png)

- From the Warsaw server, we sent a *ping* to *8.8.8.8* and ran *show ip nat translations* on *BR1*. The server address *192.168.103.1* is translated to the public address of *BR1* (*192.0.2.97*):

![](prints/sprint3_joao/W03-PAT.png)

#### 2.4 Server configuration (HTTP and Email)

On both servers, we did the following:
- **HTTP:** turned on the *HTTP* and *HTTPS* services and edited *index.html* so the page shows the name of the city:
  - Munich: *&lt;h1&gt;Munich&lt;/h1&gt;&lt;p&gt;RECOMP M1B03 - Munich branch web server&lt;/p&gt;*
  - Warsaw: *&lt;h1&gt;Warsaw&lt;/h1&gt;&lt;p&gt;RECOMP M1B03 - Warsaw branch web server&lt;/p&gt;*
- **Email:** turned on the *SMTP* and *POP3* services, set the domain name to *mail.munich.recomp2627m1b03.recomp.com* or *mail.warsaw.recomp2627m1b03.recomp.com*, and created three user accounts on each site: *user1*, *user2* and *user3*.

To verify the configuration, the following tests were carried out:

- Munich server, *HTTP* and *HTTPS* services turned on:

![](prints/sprint3_joao/04-Server-HTTP.png)

- On a Munich PC, the web page was opened by name (*www.munich.recomp2627m1b03.recomp.com*):

![](prints/sprint3_joao/05-Munich-web.png)

- Munich server, *Email* service with the domain and the three users:

![](prints/sprint3_joao/06-Server-EMAIL.png)

- An email was sent between two Munich users and received by the destination:

![](prints/sprint3_joao/07-Munich-email.png)

- Warsaw server, *HTTP* and *HTTPS* services turned on:

![](prints/sprint3_joao/W04-Server-HTTP.png)

- On *Warsaw-STAFF*, the web page was opened by name (*www.warsaw.recomp2627m1b03.recomp.com*):

![](prints/sprint3_joao/W05-Warsaw-web.png)

- Warsaw server, *Email* service with the domain and the three users:

![](prints/sprint3_joao/W06-Server-EMAIL.png)

- *user1* (on *Warsaw-STAFF*) sent an email to *user2* (on *Warsaw-ACCOUNTING*). The mail client resolved *mail.warsaw.recomp2627m1b03.recomp.com* through the Warsaw DNS server (*192.168.103.1*), and the message was received:

![](prints/sprint3_joao/W07-Warsaw-email.png)

#### 2.5 DNS configuration in Warsaw and Munich

The statement uses *recomp2627m1a01.recomp.com* as an example. For our class and group (*m1b*, group 3), the domain is *recomp2627m1b03.recomp.com*.

The DNS hierarchy of the group follows the model of the *DNS glue records* lab. The Oporto DNS server (*dns.oporto*, *192.168.3.2*) is the root (*.*) and the top-level server for *recomp2627m1b03.recomp.com*. It delegates each site subdomain to that site's DNS server:
- *warsaw.recomp2627m1b03.recomp.com* to *dns.warsaw* (*192.168.103.1*);
- *munich.recomp2627m1b03.recomp.com* to *dns.munich* (*192.168.203.1*).

Each site server's DNS service was turned on with the following records (*&lt;city&gt;* is *warsaw* or *munich*):

| Name | Type | Value (Munich) | Value (Warsaw) |
| --- | --- | --- | --- |
| . | NS | dns.oporto.recomp2627m1b03.recomp.com | dns.oporto.recomp2627m1b03.recomp.com |
| dns.oporto.recomp2627m1b03.recomp.com | A | 192.168.3.2 | 192.168.3.2 |
| recomp2627m1b03.recomp.com | NS | dns.oporto.recomp2627m1b03.recomp.com | dns.oporto.recomp2627m1b03.recomp.com |
| *&lt;city&gt;*.recomp2627m1b03.recomp.com | NS | dns.munich.recomp2627m1b03.recomp.com | dns.warsaw.recomp2627m1b03.recomp.com |
| dns.*&lt;city&gt;*.recomp2627m1b03.recomp.com | A | 192.168.203.1 | 192.168.103.1 |
| *&lt;city&gt;*.recomp2627m1b03.recomp.com | A | 192.168.203.1 | 192.168.103.1 |
| www.*&lt;city&gt;*.recomp2627m1b03.recomp.com | A | 192.168.203.1 | 192.168.103.1 |
| mail.*&lt;city&gt;*.recomp2627m1b03.recomp.com | A | 192.168.203.1 | 192.168.103.1 |

The records have the following roles:
- **Root and Oporto (first three lines).** This is how the server "knows the Oporto DNS Server", as the statement asks.
  - The *NS* record for *.* tells the server that the root is *dns.oporto*.
  - The *A* record is the glue record with its address.
  - The *NS* record for the group domain points to the same server, since Oporto is also the top-level server for *recomp2627m1b03.recomp.com*.

  When a host asks for a name that the site server does not know, the server sends the query to the root in Oporto. Oporto either answers it (for example *www.porto*) or refers the server to the DNS server of the site that owns the name (for example *dns.munich* for *www.munich*).
- **Own subdomain (next two lines).** The *NS* record and the *A* record of *dns.&lt;city&gt;* declare the site server as the name server of its own subdomain. This matches the delegation configured in Oporto.
- **Site names (last three lines).** These *A* records point the site's own names to the site server, which hosts the Web and Email services.

The statement also asks for a *DNS Forward to 8.8.8.8*. The DNS service of the *Server-PT* in Packet Tracer 8.2.2 has no option to configure a forwarder. Following the professor's indication, unknown names are instead sent to the root in Oporto through the *NS* record for *.* (see 2.9).

To verify the configuration, the following tests were carried out:

- Munich server, DNS records:

![](prints/sprint3_joao/08-Server-DNS.png)

- On a Munich PC, *nslookup www.munich.recomp2627m1b03.recomp.com* is answered by *192.168.203.1*:

![](prints/sprint3_joao/09-Munich-nslookup.png)

- Warsaw server, DNS records:

![](prints/sprint3_joao/W08-Server-DNS.png)

- On *Warsaw-STAFF*, *nslookup www.warsaw.recomp2627m1b03.recomp.com* is answered by *192.168.103.1*:

![](prints/sprint3_joao/W09-Warsaw-nslookup.png)

- Resolution between sites, using the root in Oporto:
  - On a Munich PC, *nslookup* resolved *www.munich* to *192.168.203.1*, *www.warsaw* to *192.168.103.1* and *www.porto* to *192.168.3.4*.
  - On *Warsaw-STAFF*, *www.porto* was resolved to *192.168.3.4*.

  The first query from a PC may show *DNS request timed out* before the answer. This happens while the server follows the chain of name servers, and the next attempt answers normally.

#### 2.6 DHCP: domain name and DNS server

The hosts get their DNS settings from DHCP, so every DHCP pool of both sites was updated with:
- *dns-server*: the site's DNS server;
- *domain-name*: the site's subdomain.

The statement does not say which domain name the DHCP should give. We used the site subdomain (*munich.recomp2627m1b03.recomp.com* and *warsaw.recomp2627m1b03.recomp.com*), the same approach used for the Vault (*vault.recomp2627m1b03.recomp.com*). This way, a host can reach a local service by its short name (for example *www*), and the group domain stays the parent of all sites.

| Site | Device | Pools | DNS server | Domain name |
| --- | --- | --- | --- | --- |
| Munich | *BR2* | POOL_STAFF, POOL_ACCOUNTING, POOL_HR, POOL_IOT | 192.168.203.1 | munich.recomp2627m1b03.recomp.com |
| Munich | *Campus1* | POOL_USERS | 192.168.203.1 | munich.recomp2627m1b03.recomp.com |
| Warsaw | *MLS4* and *MLS5* | STAFF, ACCOUNTING, HR, USERS, IOT | 192.168.103.1 | warsaw.recomp2627m1b03.recomp.com |

The Warsaw pools are duplicated on *MLS4* and *MLS5* since Sprint 1, so the same change was made on both switches.

- BR2 (the same two lines were added to POOL_STAFF, POOL_ACCOUNTING and POOL_HR, and to POOL_USERS on *Campus1*)

```
ip dhcp pool POOL_STAFF
 dns-server 192.168.203.1
 domain-name munich.recomp2627m1b03.recomp.com
!
```

- MLS4 and MLS5 (the same two lines were added to ACCOUNTING, HR and USERS)

```
ip dhcp pool STAFF
 dns-server 192.168.103.1
 domain-name warsaw.recomp2627m1b03.recomp.com
!
```

To verify the configuration, the DHCP lease was renewed on one PC of each site and *ipconfig /all* was run:

- Munich PC, with DNS server *192.168.203.1* and the Munich domain:

![](prints/sprint3_joao/10-Munich-ipconfig.png)

- *Warsaw-STAFF*, with DNS server *192.168.103.1*, DNS suffix *warsaw.recomp2627m1b03.recomp.com* and the HSRP gateway *172.23.69.1*:

![](prints/sprint3_joao/W10-Warsaw-ipconfig.png)

#### 2.7 IoT

##### 2.7.1 Munich: VLAN 101, access point and gateway

To connect the IoT devices in Munich, we did the following:
- On *SW7*:
  - Created *VLAN 101 (IOT)* and added it to the trunk towards *BR2* (*GigabitEthernet0/1*).
  - Moved *FastEthernet0/16*, which was a blackhole port, to *VLAN 101*, enabled it with *portfast*, and connected the access point to it.
- On *BR2*:
  - Created the subinterface *GigabitEthernet0/1.101* (802.1Q, VLAN 101) with the gateway address *192.168.203.62/27*. It is marked as *ip nat inside* and has the ACL *IOT-IN* applied inbound (see 2.8).
  - Created the DHCP pool *POOL_IOT*, excluding the gateway address.
- On the access point, configured the SSID *MUNICH_IOT* with *WPA2-PSK* authentication, *AES* encryption and a passphrase.

- SW7

```
vlan 101
 name IOT
!
interface GigabitEthernet0/1
 switchport trunk allowed vlan add 101
!
interface FastEthernet0/16
 description AP - IOT
 switchport mode access
 switchport access vlan 101
 spanning-tree portfast
 no shutdown
!
```

- BR2

```
interface GigabitEthernet0/1.101
 description Gateway IOT (VLAN 101)
 encapsulation dot1Q 101
 ip address 192.168.203.62 255.255.255.224
 ip nat inside
 ip access-group IOT-IN in
!
ip dhcp excluded-address 192.168.203.62
!
ip dhcp pool POOL_IOT
 network 192.168.203.32 255.255.255.224
 default-router 192.168.203.62
 dns-server 192.168.203.1
 domain-name munich.recomp2627m1b03.recomp.com
!
```

##### 2.7.2 Warsaw: VLAN 101, access point and gateway

In Warsaw, *VLAN 101* was already in use since Sprint 1, as the transit VLAN between *MLS3* and *MLS5* (*TRANSIT-MLS3-MLS5*). Since the statement requires *VLAN 101* for IoT, we first moved the transit link to a new *VLAN 102*:
- Created *VLAN 102 (TRANSIT-MLS3-MLS5)* on *MLS4*. It is propagated to the other switches by VTP.
- On *MLS3* and *MLS5*, created the SVI *Vlan102* with the same /30 addresses (*172.23.69.89* and *172.23.69.90*), made it non-passive in OSPF, and removed the old *Vlan101* SVI. *MLS5* is the STP root for *VLAN 102*, as it was for *VLAN 101*.
- Renamed *VLAN 101* to *IOT*.

The trunks between the MLSs already allowed VLANs 1–98 and 100–1005, so nothing had to change on them.

- MLS3 (MLS5 is the same, with *172.23.69.90* and the description *Transito para MLS3*)

```
interface Vlan102
 description Transito para MLS5
 ip address 172.23.69.89 255.255.255.252
 ip ospf authentication-key <key>
 no shutdown
!
router ospf 1
 no passive-interface Vlan102
!
no interface Vlan101
!
```

Then, to connect the IoT devices, we did the following:
- On *SW6*:
  - Added *VLAN 101* to the trunks towards *MLS4* and *MLS5* (*FastEthernet0/1–2*).
  - Moved *FastEthernet0/21*, which was a blackhole port, to *VLAN 101*, enabled it with *portfast*, and connected the access point to it.
- On *MLS4* and *MLS5*:
  - Created the SVI *Vlan101* (*.34* and *.35*) with *HSRP group 101* and the virtual IP *192.168.103.33*. *MLS5* is the active router (priority 110), because it is also the STP root of *VLAN 101*, so the active gateway sits on the root bridge. *MLS4* is active for VLANs 10 and 20 and *MLS5* for VLANs 30, 40 and 101, which spreads the load between the two switches.
  - Added the IoT network to *OSPF area 2*, the same area as the other Warsaw LANs. *BR1* learns it as an inter-area route (*O IA*).
  - Created the DHCP pool *IOT*, excluding *.33–.35*. As with the other Warsaw pools, the pool exists on both switches.
- On the access point, configured the SSID *WARSAW_IOT* with *WPA2-PSK* authentication, *AES* encryption and a passphrase.

- SW6

```
interface range FastEthernet0/1 - 2
 switchport trunk allowed vlan add 101
!
interface FastEthernet0/21
 description AP - IOT
 switchport mode access
 switchport access vlan 101
 spanning-tree portfast
 no shutdown
!
```

- MLS5 (on *MLS4*, the address is *192.168.103.34* and there is no *priority* line)

```
interface Vlan101
 description Gateway IOT
 ip address 192.168.103.35 255.255.255.224
 standby 101 ip 192.168.103.33
 standby 101 priority 110
 standby 101 preempt
!
router ospf 1
 network 192.168.103.32 0.0.0.31 area 2
!
ip dhcp excluded-address 192.168.103.33 192.168.103.35
!
ip dhcp pool IOT
 network 192.168.103.32 255.255.255.224
 default-router 192.168.103.33
 dns-server 192.168.103.1
 domain-name warsaw.recomp2627m1b03.recomp.com
!
```

##### 2.7.3 IoT server

The statement only defines one IoT server: the one in the Oporto DMZ (*192.168.3.6*). The IoT devices of Warsaw and Munich are registered on that server (*Remote Server* option, address *192.168.3.6*). Each site has its own account (*warsaw* and *munich*), so each site only sees its own devices and conditions. No router or switch configuration in Oporto had to be changed.

At first, we turned on the IoT service on the Warsaw and Munich servers. However, in Packet Tracer, when the IoT service is turned on in a *Server-PT*, every HTTP request to that server returns the IoT login page, including requests for *index.html* or for any other file. The site's web page stopped working, so the IoT service was turned off on the site servers and the devices were moved to the Oporto IoT server.

No ACL changes were needed for this:
- In Munich, *IOT-IN* permits the IoT network as the source towards any destination that is not a router.
- In Warsaw, line 185 of *MLS3-IN* permits the IoT network (see 2.8).
- In Oporto, the *DMZ-IN* ACL permits the replies from the DMZ servers (*tcp established*).

##### 2.7.4 Munich: temperature kept at 25 ºC

Munich requested environment equipment that keeps the branch at *25 ºC*. The following devices were connected to *MUNICH_IOT*, all with addresses from *192.168.203.32/27* given by DHCP:

| Device (Packet Tracer) | Name | Role |
| --- | --- | --- |
| Temperature Monitor | TempMonitor | Sensor, measures the temperature |
| Air Conditioner | AC | Cools the room |
| Furnace | Heater | Heats the room |
| Thermostat | IoT_Munich | Connected to the network; not used in the conditions |

Three conditions were created on the IoT server, with the *munich* account:

| Name | Condition | Actions |
| --- | --- | --- |
| Too_Hot | TempMonitor Temperature > 25.0 ºC | AC On = true, Heater On = false |
| Too_Cold | TempMonitor Temperature < 25.0 ºC | Heater On = true, AC On = false |
| Target | TempMonitor Temperature = 25.0 ºC | AC On = false, Heater On = false |

To verify the configuration, the following tests were carried out:

- On *SW7*, *show vlan brief* shows *FastEthernet0/16* in *VLAN 101 (IOT)*:

![](prints/sprint3_joao/11-SW7-vlan.png)

- Access point with the SSID *MUNICH_IOT*, *WPA2-PSK* and *AES*:

![](prints/sprint3_joao/12-AP-WPA2.png)

- IoT device connected to *MUNICH_IOT* with *WPA2-PSK*, with the address *192.168.203.33/27* received by DHCP:

![](prints/sprint3_joao/13-IoT-Thermostat.png)

- The three conditions, with *Enabled: Yes*:

![](prints/sprint3_joao/14-IoT-conditions.png)

- With the temperature at *1.5 ºC*, the *Too_Cold* condition turned the *Heater* on and kept the *AC* off:

![](prints/sprint3_joao/15-IoT-devices.png)

The last two screenshots were taken while the IoT service was still running on the Munich server (*192.168.203.1*, visible in the URL). After the move described in 2.7.3, the same three conditions were created on the Oporto IoT server with the *munich* account.

##### 2.7.5 Warsaw: alarm with two conditions

Warsaw requested surveillance or alarm equipment with at least two conditions. The following devices were connected to *WARSAW_IOT*, all with addresses from *192.168.103.32/27* given by DHCP:

| Device (Packet Tracer) | Name | Role |
| --- | --- | --- |
| Motion Detector | Motion_Detector_Warsaw | Sensor, detects movement |
| Siren | Siren_Warsaw | Alarm |
| Webcam | WebCam_Warsaw | Surveillance, records an image when there is an intrusion |

Two conditions were created on the IoT server, with the *warsaw* account:

| Name | Condition | Actions |
| --- | --- | --- |
| Intrusion | Motion_Detector_Warsaw On is true | Siren_Warsaw On = true, WebCam_Warsaw On = true |
| Clear | Motion_Detector_Warsaw On is false | Siren_Warsaw On = false, WebCam_Warsaw On = false |

To verify the configuration, the following tests were carried out:

- On *SW6*, *show vlan brief* shows *FastEthernet0/21* in *VLAN 101 (IOT)*. The other free ports are still in the blackhole VLAN, and the transit link is now *VLAN 102*:

![](prints/sprint3_joao/W11-SW6-vlan.png)

- Access point with the SSID *WARSAW_IOT*, *WPA2-PSK* and *AES*:

![](prints/sprint3_joao/W12-AP-WPA2.png)

- *Motion_Detector_Warsaw* connected to *WARSAW_IOT* with *WPA2-PSK*, with the address *192.168.103.36/27* received by DHCP:

![](prints/sprint3_joao/W13-IoT-MotionDetector.png)

- The two conditions on the Oporto IoT server (*192.168.3.6*), with *Enabled: Yes*:

![](prints/sprint3_joao/W14-IoT-conditions.png)

- When movement is detected, the *Intrusion* condition turns on the siren and the webcam, which shows the captured image:

![](prints/sprint3_joao/W15-IoT-alarm.png)

#### 2.8 ACL adjustments

The ACLs created in Sprint 2 follow two rules:
- Traffic from the LANs to any router address is blocked.
- Each LAN only accepts its own addresses as the source (anti-spoofing). Each ACL ends with a *permit* for the LAN's network and a *deny ip any any*.

The new interfaces and networks required the following changes.

**New router addresses.** *192.168.103.30* (*BR1* Gi0/1), *192.168.203.30* (*BR2* Gi0/2) and *192.168.203.62* (*BR2* Gi0/1.101) are router addresses, so they were blocked in the inbound ACLs of all LANs:

| Router | ACLs | Lines added |
| --- | --- | --- |
| *BR1 (Warsaw)* | MLS3-IN | deny to 192.168.103.30, 192.168.203.30 and 192.168.203.62 |
| *BR1 (Warsaw)* | OUTSIDE-IN | deny to 192.168.103.30 |
| *BR2 (Munich)* | STAFF-IN, ACCOUNTING-IN, HR-IN, CAMPUS1-IN | deny to 192.168.103.30, 192.168.203.30 and 192.168.203.62 |
| *BR2 (Munich)* | SERVER-IN, IOT-IN | deny to 192.168.103.30 |
| *BR2 (Munich)* | OUTSIDE-IN | deny to 192.168.203.30 and 192.168.203.62 |
| *Campus1* | USERS-IN | deny to 192.168.103.30, 192.168.203.30 and 192.168.203.62 |
| *RT Oporto* | MLS1-IN, MLS2-IN | deny to 192.168.103.30, 192.168.203.30 and 192.168.203.62 |

The lines were inserted with sequence numbers *7*, *8* and *9*, so they stay above the existing line 10 without rewriting the ACLs. When the file is reopened, Packet Tracer renumbers the ACLs in steps of 10. This is why some ACLs on *BR2* show these lines as 10 and 20.

- Example (*Campus1*; the same three lines were added to *MLS3-IN*, *MLS1-IN* and *MLS2-IN*)

```
ip access-list extended USERS-IN
 7 deny ip any host 192.168.103.30
 8 deny ip any host 192.168.203.30
 9 deny ip any host 192.168.203.62
!
```

**Warsaw IoT network.** The Warsaw IoT traffic enters *BR1* through *MLS3*. *MLS3-IN* only permitted *172.23.68.0/23* as the source, so line *185* was added to also permit the IoT network, just before the final *deny ip any any*:

- BR1 (Warsaw)

```
ip access-list extended MLS3-IN
 185 permit ip 192.168.103.32 0.0.0.31 any
!
```

The Warsaw IoT devices get their addresses from *MLS4* and *MLS5*, inside the site, so no DHCP lines were needed on *BR1*.

**New ACLs for the servers and the Munich IoT network.** The new interfaces received ACLs that follow the same rules: block the router addresses, then permit only the network's own addresses as the source.

- BR1 (Warsaw), applied inbound on *GigabitEthernet0/1*. The *SERVER-IN* of *BR2* is the same, applied inbound on *GigabitEthernet0/2*, with *permit ip 192.168.203.0 0.0.0.31 any*:

```
ip access-list extended SERVER-IN
 remark Block traffic addressed to any router
 deny ip any 10.0.0.0 0.0.0.7
 deny ip any host 10.0.0.9
 deny ip any host 209.165.200.129
 deny ip any host 10.42.59.193
 deny ip any host 10.42.59.197
 deny ip any host 192.0.2.97
 deny ip any host 172.23.69.82
 deny ip any host 193.136.60.147
 deny ip any 192.186.167.64 0.0.0.3
 deny ip any host 192.186.167.30
 deny ip any host 192.186.167.46
 deny ip any host 192.186.167.62
 deny ip any host 192.186.166.254
 deny ip any host 192.168.3.1
 deny ip any host 10.31.111.1
 deny ip any host 10.31.111.6
 deny ip any host 192.168.103.30
 deny ip any host 192.168.203.30
 deny ip any host 192.168.203.62
 remark Anti-spoofing: only server sources may enter
 permit ip 192.168.103.0 0.0.0.31 any
 deny ip any any
!
interface GigabitEthernet0/1
 ip access-group SERVER-IN in
!
```

- BR2 (Munich), applied inbound on *GigabitEthernet0/1.101*. The first two lines permit the DHCP requests and renewals of the IoT devices, since *BR2* is their DHCP server:

```
ip access-list extended IOT-IN
 permit udp host 0.0.0.0 eq bootpc host 255.255.255.255 eq bootps
 permit udp 192.168.203.32 0.0.0.31 eq bootpc host 192.168.203.62 eq bootps
 deny ip any 10.0.0.0 0.0.0.7
 deny ip any host 10.0.0.9
 deny ip any host 209.165.200.129
 deny ip any host 10.42.59.193
 deny ip any host 10.42.59.197
 deny ip any host 192.0.2.97
 deny ip any host 172.23.69.82
 deny ip any host 193.136.60.147
 deny ip any 192.186.167.64 0.0.0.3
 deny ip any host 192.186.167.30
 deny ip any host 192.186.167.46
 deny ip any host 192.186.167.62
 deny ip any host 192.186.166.254
 deny ip any host 192.168.3.1
 deny ip any host 10.31.111.1
 deny ip any host 10.31.111.6
 deny ip any host 192.168.103.30
 deny ip any host 192.168.203.30
 deny ip any host 192.168.203.62
 permit ip 192.168.203.32 0.0.0.31 any
 deny ip any any
!
```

The ACLs were tested with *ping* from PCs in Warsaw, Munich and Oporto:
- the new router addresses (*192.168.103.30*, *192.168.203.30*) answer *Destination host unreachable*;
- the servers (*192.168.103.1* and *192.168.203.1*) answer the *ping*;
- *show access-lists* shows matches on the new *deny* lines.

These tests are not shown as screenshots, because the ACL changes are an adjustment of the Sprint 2 work.

#### 2.9 Design decisions and known limitations

This section lists the design decisions of both sites. The security weak spots of Warsaw and Munich that the statement does not cover, and their countermeasures, are analysed in section 5.3.

- **VLAN 101 in Warsaw.** The transit VLAN between *MLS3* and *MLS5* used *VLAN 101* since Sprint 1. It was moved to *VLAN 102* so *VLAN 101* could be used for IoT, as the statement requires (2.7.2).
- **DHCP domain name.** The statement does not define the domain the DHCP should give. We used the site subdomain (*warsaw.* and *munich.recomp2627m1b03.recomp.com*), the same approach used for the Vault (2.6).
- **IoT server.** In Packet Tracer, the IoT service of a *Server-PT* takes over its whole web service. For this reason, the Warsaw and Munich devices are registered on the Oporto IoT server, and the site servers only run DNS, Email and Web (2.7.3). As a consequence, the IoT traffic of both sites crosses the WAN tunnels to Oporto (see 5.3, weak spots 1 and 5).
- **DNS forwarding.** The DNS service of the *Server-PT* in Packet Tracer 8.2.2 has no forwarder option, so the forward to *8.8.8.8* is not configured. Following the professor's indication and the glue records lab (TP10), each site server has an *NS* record for the root (*.*) pointing to the Oporto DNS server, so the names of all sites can be resolved from any site (2.5). Internet names are only resolved if the Oporto DNS server can resolve them.

### 3. Oporto (HQ)

#### 3.1 Topology and addressing plan

For Sprint 3 we added a DMZ, an internal server network for the Syslog server, and an IoT network to the Oporto site. The DMZ hangs off the Oporto router through SW11. SW12 connects to both multilayer switches and gives access ports to the Syslog server and the wireless Access Point. The IoT devices join the network through that Access Point.

Oporto topology after the Sprint 3 changes:

![Oporto Sprint 3 topology](prints/Francisco_Porto_Sprint3/Topology/Oporto_Topology.png)

Our group number is G = 3, so the brief gives us `192.168.3.0/27` for the DMZ. The two extra `/28` networks came out of the address space Oporto had left: VLAN 100 for the internal Syslog server and VLAN 101 for IoT.

| Purpose | VLAN | Network | Subnet mask | Default gateway |
|---|---:|---|---|---|
| DMZ | 110 | `192.168.3.0/27` | `255.255.255.224` | `192.168.3.1` |
| Internal servers / Syslog | 100 | `10.42.59.208/28` | `255.255.255.240` | `10.42.59.222` (HSRP) |
| IoT | 101 | `10.42.59.224/28` | `255.255.255.240` | `10.42.59.238` (HSRP) |

Static addressing in the DMZ:

| Device | IPv4 address | Subnet mask | Default gateway |
|---|---|---|---|
| Oporto router, `GigabitEthernet0/2` | `192.168.3.1` | `/27` | — |
| DNS server | `192.168.3.2` | `/27` | `192.168.3.1` |
| FTP server | `192.168.3.3` | `/27` | `192.168.3.1` |
| HTTP server | `192.168.3.4` | `/27` | `192.168.3.1` |
| Email server | `192.168.3.5` | `/27` | `192.168.3.1` |
| IoT server | `192.168.3.6` | `/27` | `192.168.3.1` |

Addressing for the internal servers and IoT:

| Device | VLAN | IPv4 address | Subnet mask | Gateway |
|---|---:|---|---|---|
| MLS1 SVI | 100 | `10.42.59.209` | `/28` | — |
| MLS2 SVI | 100 | `10.42.59.210` | `/28` | — |
| Syslog server | 100 | `10.42.59.211` | `/28` | `10.42.59.222` |
| HSRP virtual IP | 100 | `10.42.59.222` | — | — |
| MLS1 SVI | 101 | `10.42.59.225` | `/28` | — |
| MLS2 SVI | 101 | `10.42.59.226` | `/28` | — |
| Webcam | 101 | `10.42.59.228` | `/28` | `10.42.59.238` |
| Siren | 101 | `10.42.59.229` | `/28` | `10.42.59.238` |
| Motion Detector | 101 | `10.42.59.230` | `/28` | `10.42.59.238` |
| Light | 101 | `10.42.59.231` | `/28` | `10.42.59.238` |
| HSRP virtual IP | 101 | `10.42.59.238` | — | — |

The IoT devices use `192.168.3.2` for DNS. Their gateway and DNS settings are in the shared wireless/global settings screenshot. The AccessPoint-PT bridges the wireless devices into VLAN 101, and the screenshots don't show a separate management IP for it.

#### 3.2 DMZ switch SW11 and blackhole VLAN

SW11 is a new Layer 2 switch we added for the DMZ. VLAN 110, named `DMZ`, covers the five server ports and the uplink to the Oporto router. The connections are:

| SW11 port | Connected device | VLAN |
|---|---|---:|
| FastEthernet0/1 | DNS server | 110 |
| FastEthernet0/2 | FTP server | 110 |
| FastEthernet0/3 | HTTP server | 110 |
| FastEthernet0/4 | Email server | 110 |
| FastEthernet0/5 | IoT server | 110 |
| GigabitEthernet0/1 | Oporto router `GigabitEthernet0/2` | 110 |

The router's `GigabitEthernet0/2` has the address `192.168.3.1/27` and is up/up. In our tests it pinged all five DMZ servers (`192.168.3.2` to `192.168.3.6`) with a 100% success rate.

SW11 VLAN membership and interface status:

![SW11 VLANs and interface status](prints/Francisco_Porto_Sprint3/Batch1_Network%20infrastructure/SW11.png)

Oporto router interface status and the pings to the five DMZ servers:

![Oporto router interfaces and DMZ reachability](prints/Francisco_Porto_Sprint3/Batch1_Network%20infrastructure/Oporto_Router.png)

Like the other switches in the project, SW11 puts unused ports in **VLAN 99 (BLACKHOLE)**. `FastEthernet0/6` to `FastEthernet0/24` and `GigabitEthernet0/2` are in VLAN 99 with the description `NOT IN USE`, and they are administratively shut down. The `show vlan brief` and `show interfaces status` output shows both the VLAN membership and the disabled state.

#### 3.3 SW12, VLANs 100 and 101, and HSRP

SW12 is a second Layer 2 switch, connected to both multilayer switches:

- SW12 `GigabitEthernet0/1` connects to MLS1 `GigabitEthernet0/2`.
- SW12 `GigabitEthernet0/2` connects to MLS2 `GigabitEthernet0/2`.
- SW12 `FastEthernet0/1` connects to the Syslog server in VLAN 100.
- SW12 `FastEthernet0/2` connects to the Access Point in VLAN 101.

Both uplinks are trunks with native VLAN 50, and they allow VLANs 50, 100 and 101. The output shows all three VLANs allowed, active and forwarding in spanning tree on both uplinks.

VLAN 100 (`SERVERS`) uses `10.42.59.208/28`. MLS1 has `10.42.59.209`, MLS2 has `10.42.59.210` and the Syslog server has the static address `10.42.59.211`. HSRP group 100 uses the virtual IP `10.42.59.222`, with MLS1 at priority 150 (Active) and MLS2 at priority 100 (Standby).

VLAN 101 (`IoT`) uses `10.42.59.224/28`. MLS1 has `10.42.59.225`, MLS2 has `10.42.59.226` and HSRP group 101 uses the virtual IP `10.42.59.238`. MLS1 is Active and MLS2 is Standby here as well.

SW12 VLAN membership and trunk status:

![SW12 VLANs and trunk status](prints/Francisco_Porto_Sprint3/Batch1_Network%20infrastructure/SW12.png)

MLS1 VLANs, trunks and HSRP state:

![MLS1 VLANs, trunks and HSRP](prints/Francisco_Porto_Sprint3/Batch1_Network%20infrastructure/MLS1.png)

MLS2 VLANs, trunks and HSRP state:

![MLS2 VLANs, trunks and HSRP](prints/Francisco_Porto_Sprint3/Batch1_Network%20infrastructure/MLS2.png)

We also added VLAN 99 (`BLACKHOLE`) to SW12. Its unused access ports, `FastEthernet0/3` to `FastEthernet0/24`, are in VLAN 99 with the description `NOT IN USE`, and they are administratively shut down. The updated `show vlan brief` and `show interfaces status` output shows the VLAN membership and the disabled state. The two uplinks to MLS1 and MLS2 are still connected trunk ports.

#### 3.4 Syslog server

The Syslog server sits on SW12 in VLAN 100. It has the static address `10.42.59.211/28`, the default gateway `10.42.59.222` and the DNS server `192.168.3.2`, and the Syslog service is turned on.

Syslog server IP configuration:

![Syslog server IP configuration](prints/Francisco_Porto_Sprint3/Batch2_ServeraddressingandSyslog/Oporto-Syslog_IP_Configuration.png)

Syslog service enabled and messages received:

![Syslog service and received messages](prints/Francisco_Porto_Sprint3/Batch2_ServeraddressingandSyslog/Oporto-Syslog_Services.png)

The event list we captured has messages from `10.42.59.209` and `10.42.59.210`, which are the VLAN 100 addresses of MLS1 and MLS2. `logging 10.42.59.211` is also in the running configuration of the Oporto router, MLS1, MLS2, SW1, SW2, SW11 and SW12:

Oporto router:

![Oporto router logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-Router-Logging_configuration.png)

MLS1:

![MLS1 logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-MLS1-Logging_configuration.png)

MLS2:

![MLS2 logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-MLS2-Logging_configuration.png)

SW1:

![SW1 logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-SW1-Logging_configuration.png)

SW2:

![SW2 logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-SW2-Logging_configuration.png)

SW11:

![SW11 logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-SW11-Logging_configuration.png)

SW12:

![SW12 logging configuration](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto-SW12-Logging_configuration.png)

So all seven devices have the logging destination set. The list of received messages is only an example showing that the server gets messages from the devices. The report doesn't need one from every configured device.

#### 3.5 Oporto IoT network

The Access Point is plugged into SW12 in VLAN 101. Its wireless network is set up like this:

| Setting | Value |
|---|---|
| SSID | `Oporto-IoT` |
| Authentication | WPA2-PSK |
| Encryption | AES |
| Channel | 6 |

Access Point wireless configuration:

![Oporto Access Point wireless configuration](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-AP.png)

We configured four IoT devices and registered them with the IoT server:

| IoT device | IPv4 address | Subnet mask |
|---|---|---|
| Webcam (`Oporto-Cam`) | `10.42.59.228` | `255.255.255.240` |
| Siren (`Oporto-Siren`) | `10.42.59.229` | `255.255.255.240` |
| Motion Detector (`Oporto-Motion`) | `10.42.59.230` | `255.255.255.240` |
| Light (`Oporto-Light`) | `10.42.59.231` | `255.255.255.240` |

The shared wireless/global settings give the default gateway `10.42.59.238`, the DNS server `192.168.3.2`, the IoT registration server `192.168.3.6` and the username `iotPorto`.

IoT registration/global settings:

![IoT global network and registration settings](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-IoT-Devices_Global_Settings.png)

Individual IoT device configurations:

Webcam:

![Webcam wireless and IP configuration](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-Webcam.png)

Motion Detector:

![Motion Detector wireless and IP configuration](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-Motion_Detector.png)

Siren:

![Siren wireless and IP configuration](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-Siren.png)

Light:

![Light wireless and IP configuration](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-Light.png)

The IoT registration service is turned on at the Oporto IoT server, and the device list shows all four devices registered.

IoT registration service and registered devices:

![IoT registration service and accounts](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-IoT_Services_Username_Password.png)

![Registered Oporto IoT devices](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-IoT_Registered_devices_list.png)

We set up two automation conditions:

| Condition | Trigger | Actions |
|---|---|---|
| `Oporto-Intrusion` | `Oporto-Motion` On is true | Set `Oporto-Cam` On to true; set `Oporto-Siren` On to true |
| `Oporto-Clear-Intrusion` | `Oporto-Motion` On is false | Set `Oporto-Siren` On to false; set `Oporto-Cam` On to false |

Both rules are enabled on the conditions page. The two state screenshots show the behaviour we wanted: when motion is detected the Webcam and Siren turn On, and when the motion stops they both turn Off. The Light is registered but neither rule touches it.

IoT automation conditions and the two states:

![Oporto IoT automation conditions](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-IoT-Device_Conditions.png)

![IoT devices when motion is detected](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-IoT-Devices_When_Motion_Detected.png)

![IoT devices when motion is no longer detected](prints/Francisco_Porto_Sprint3/Batch3_IoT/Oporto-IoT-Devices_When_Motion_Is_No_Longer_Detected.png)

#### 3.6 OSPF routing

The Oporto router and the two multilayer switches run OSPF process 1. The router advertises the DMZ network `192.168.3.0/27` in area 1, and its existing point-to-point networks stay in area 0. MLS1 and MLS2 advertise the new VLAN 100 and VLAN 101 networks.

On the router, `show ip ospf neighbor` lists its adjacencies in the FULL state. MLS1 and MLS2 also show their OSPF neighbours, including the ones across VLAN 100 and VLAN 101. As for the routing tables, the router has the DMZ as a connected network and learns the two `/28` networks through OSPF. The MLSs have the new VLANs as connected networks, along with the routes to the remote sites.

Oporto router OSPF neighbours and routing table:

![Oporto router OSPF neighbours and routes](prints/Francisco_Porto_Sprint3/Batch4_RoutingandPAT/Oporto-Router_showipospfneighbor_showiproute.png)

MLS1 OSPF neighbours and routing table:

![MLS1 OSPF neighbours and routes](prints/Francisco_Porto_Sprint3/Batch4_RoutingandPAT/MLS1.png)

MLS2 OSPF neighbours and routing table:

![MLS2 OSPF neighbours and routes](prints/Francisco_Porto_Sprint3/Batch4_RoutingandPAT/MLS2.png)

`show ip protocols` on the router lists OSPF process 1, the area 0 point-to-point networks and `192.168.3.0/27` in area 1. It also lists `GigabitEthernet0/2` as a passive interface, so no OSPF neighbours form on the link facing the DMZ.

Oporto router routing protocols:

![Oporto router routing protocols](prints/Francisco_Porto_Sprint3/Batch4_RoutingandPAT/Oporto-Router_showipprotocols.png)

#### 3.7 PAT update and Internet connectivity

The existing Oporto PAT access list allowed the original internal network `10.42.56.0/22`. We added the DMZ network `192.168.3.0/27` to it as a second source network. In the NAT statistics, `GigabitEthernet0/0/0` is the Internet-facing interface, and `GigabitEthernet0/0`, `GigabitEthernet0/1` and `GigabitEthernet0/2` are the inside interfaces.

The translations we captured include connections from DMZ and IoT addresses, so the new networks do get translated. A DMZ server also pinged `8.8.8.8` and got all four replies.

PAT access list, NAT statistics and translations:

![Oporto PAT ACL, statistics and translations](prints/Francisco_Porto_Sprint3/Batch4_RoutingandPAT/Oporto-Router_showaccess-lists1_showipnatstatistics_showipnattranslations.png)

Successful Internet ping from a DMZ server:

![Successful ping to 8.8.8.8 from the DMZ](prints/Francisco_Porto_Sprint3/Batch4_RoutingandPAT/successful_ping_to_8-8-8-8_from_a_DMZ_server.png)

#### 3.8 DNS and DHCP

The Oporto DNS server has the static address `192.168.3.2/27` and the default gateway `192.168.3.1`, and DNS is turned on. Its records are:

- The root (`.`) NS record and the Oporto DNS A record.
- The `recomp2627m1b03.recomp.com` NS record and the Oporto A record.
- A records for the Oporto web, FTP, Email and IoT services.
- NS records and matching A records for the Warsaw, Munich and Vault DNS servers.

The service records point to these addresses:

| DNS name | Type | Address / target |
|---|---|---|
| `dns.oporto.recomp2627m1b03.recomp.com` | A | `192.168.3.2` |
| `www.porto.recomp2627m1b03.recomp.com` | A | `192.168.3.4` |
| `ftp.porto.recomp2627m1b03.recomp.com` | A | `192.168.3.3` |
| `mail.porto.recomp2627m1b03.recomp.com` | A | `192.168.3.5` |
| `www.iot.recomp2627m1b03.recomp.com` | A | `192.168.3.6` |

The Warsaw, Munich and Vault subdomains are delegated to their own DNS servers. The resource-record list is below.

DNS server IP configuration and resource records:

![Oporto DNS server IP configuration](prints/Francisco_Porto_Sprint3/Batch2_ServeraddressingandSyslog/Oporto-DNS.png)

![Oporto DNS resource records](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_DNS_Records.png)

From a client we resolved and pinged the Oporto web, FTP and Email names, and got replies from `192.168.3.4`, `192.168.3.3` and `192.168.3.5`.

Client DNS resolution tests:

![Successful DNS resolution and ping tests](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_DNS_Resolution.png)

We couldn't configure the DNS forwarding to `8.8.8.8`, because the graphical DNS service of the Packet Tracer Server-PT has no forwarding option. Instead, the DNS hierarchy is built from NS records and the matching A records (glue records). This is a Packet Tracer limitation, so forwarding of unresolved queries is not implemented.

In all four existing Oporto DHCP pools on both MLS1 and MLS2 (`STAFF_POOL`, `ACCOUNTING_POOL`, `HR_POOL` and `USERS_POOL`) we changed the DNS option to `192.168.3.2`. The pool networks, default gateways and domain-name settings are the same as before.

MLS1 DHCP pool configuration:

![MLS1 DHCP pools using the Oporto DNS server](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto_DHCP_MLS1.png)

MLS2 DHCP pool configuration:

![MLS2 DHCP pools using the Oporto DNS server](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto_DHCP_MLS2.png)

`ipconfig /all` on a DHCP client shows it gets `192.168.3.2` as its DNS server.

DHCP client configuration:

![DHCP client showing DNS server 192.168.3.2](prints/Francisco_Porto_Sprint3/Batch6_DHCPandSyslogverification/Oporto_DHCP_Client.png)

#### 3.9 Application services

##### HTTP and HTTPS

The HTTP server has the address `192.168.3.4/27`, the default gateway `192.168.3.1` and the DNS server `192.168.3.2`. HTTP and HTTPS are both turned on. We edited its `index.html` so the page says "Welcome to Porto." A client browser opened `http://www.porto.recomp2627m1b03.recomp.com` and showed that page.

![HTTP server IP configuration](prints/Francisco_Porto_Sprint3/Batch2_ServeraddressingandSyslog/Oporto-HTTP.png)

![HTTP and HTTPS services enabled](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto-HTTP_servicesenabled.png)

![HTTP server index.html content](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto-HTTP_indexhtml.png)

![Browser displaying the Porto webpage](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Browser_displaying_the_Porto_webpage.png)

##### FTP

The FTP server has the address `192.168.3.3/27`, the default gateway `192.168.3.1` and the DNS server `192.168.3.2`. FTP is turned on, and the `recomp3` account has the permissions shown in the service screen. A client connected to the server, logged in as `recomp3` and listed the FTP directory.

![FTP server IP configuration](prints/Francisco_Porto_Sprint3/Batch2_ServeraddressingandSyslog/Oporto-FTP.png)

![FTP service and recomp3 account](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_FTP_Service.png)

![Successful FTP login and directory listing](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_FTP_Login.png)

##### Email

The Email server has the address `192.168.3.5/27`, the default gateway `192.168.3.1` and the DNS server `192.168.3.2`. SMTP and POP3 are turned on and the domain is `mail.porto.recomp2627m1b03.recomp.com`. The accounts `porto`, `warsaw` and `munich` exist. The screenshots show a test message being sent and then received from the POP3 server.

![Email server IP configuration](prints/Francisco_Porto_Sprint3/Batch2_ServeraddressingandSyslog/Oporto-Email.png)

![Email domain, SMTP/POP3 and user accounts](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_Email_Service_Accounts.png)

![Email test message sent](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_Email_Sent.png)

![Email test message received successfully](prints/Francisco_Porto_Sprint3/Batch5_Applicationservices/Oporto_Email_Received.png)

#### 3.10 VLAN 99 (BLACKHOLE) on the new switches

We followed the convention already used on SW1 and added **VLAN 99 (BLACKHOLE)** to both new access switches. Unused ports go in VLAN 99 with the description `NOT IN USE` and are shut down. The ports in use (servers, AP and uplinks) stay in their own VLANs or in trunk mode.

| Switch | Active ports retained | Unused ports assigned to VLAN 99 and shut down |
|---|---|---|
| SW11 | Fa0/1–Fa0/5 and Gi0/1 in VLAN 110 | Fa0/6–Fa0/24 and Gi0/2 |
| SW12 | Fa0/1 in VLAN 100; Fa0/2 in VLAN 101; Gi0/1 and Gi0/2 as trunks | Fa0/3–Fa0/24 |

The SW11 output shows VLAN 99 membership and the unused ports in the `disabled` state. The SW12 output shows the same: Fa0/3–Fa0/24 are in VLAN 99 and in the `disabled` state.

#### 3.11 Oporto implementation summary and evidence

What the screenshots cover for Oporto in Sprint 3:

- The DMZ is connected through SW11, and all five DMZ servers answer pings from the Oporto router.
- VLANs 100 and 101 exist on the multilayer switches and on SW12, and the SW12 uplinks carry VLANs 50, 100 and 101.
- HSRP works on both new VLANs, with MLS1 Active and MLS2 Standby.
- VLAN 99 (BLACKHOLE) is on SW11 and SW12 for the unused ports.
- The Syslog service is on and receives messages from MLS1 and MLS2.
- Four IoT devices are registered, and the two automation conditions show the intrusion and the clear states.
- The OSPF adjacencies are FULL and the routing tables have the new networks.
- PAT includes the DMZ network, and a DMZ server reaches `8.8.8.8`.
- DNS resolves the Oporto web, FTP and Email hostnames, and DHCP clients get `192.168.3.2` as their DNS server.
- HTTP/HTTPS, FTP and Email are turned on, with a client test for each.

The DNS forwarding limitation from section 3.8 still applies. The Syslog screenshot is just an example of the messages the server receives.

---

### 4. QoS - Quality of Service (Michał Binek)

#### 4.1 Traffic analysis and classification

QoS decides which traffic is treated first when a link is busy. We identified the traffic generated at the four sites and grouped it into five categories. Each category is recognised by protocol and port number (access lists) and marked with a DSCP value, so that the next router knows how to treat it.

| Category | Traffic (how it is recognised) | DSCP | Needs preferential treatment? | Reason |
| --- | --- | --- | --- | --- |
| Control | Routing protocols of the routers themselves (EIGRP, OSPF) | CS6 | Yes, highest | If routing packets are lost the network reconverges and users lose connectivity |
| IoT | IoT devices and IoT servers (by address: Oporto *10.42.59.224/28* and DMZ IoT server *192.168.3.6*, Warsaw *192.168.103.32/27*, Munich *192.168.203.32/27*) | AF41 | Yes | Small packets, sensors and alarms (smoke, motion, siren) must arrive with low delay and loss |
| Business | DNS (udp 53), HTTP (80), HTTPS (443), SMTP (25), POP3 (110) | AF21 | Yes, medium | The services users depend on every day |
| Management | Syslog (udp 514) and ICMP (ping) | CS2 | Low | Needed for monitoring, but small and not time sensitive |
| Bulk | FTP (tcp 20/21) | AF11 | No (lowest) | Large transfers that tolerate delay and must not hurt the other classes |
| Everything else | - | default (0) | No | Best effort, shares the remaining bandwidth with *fair-queue* |

The categories are the same on all sites, but the bandwidth shares are different, because each site has different traffic (see 4.2).

#### 4.2 Policy design and justification

The policy has two steps, as is usual in QoS design:

1. **Mark where traffic enters the router** (policy *MARK-IN*, applied *input* on the LAN-facing interfaces). The traffic is classified by the access lists and a DSCP value is written in its IP header. The IoT class is checked first, so IoT traffic is not taken by a more general rule.
2. **Queue where traffic leaves to the WAN** (policy *WAN-OUT*, designed for the *output* of the WAN interface *Gi0/0/0*). Each class gets a guaranteed share of the link. The WAN is set to *bandwidth 2000* (2 Mbps), the speed of the service provider link, because the percentages are calculated from this value.

The guaranteed shares per site (Cisco IOS only allows 75% of the link to be reserved, so the rest stays free for *class-default*):

| Class | Oporto | Warsaw | Munich | Vault |
| --- | --- | --- | --- | --- |
| Control (CS6) | 10% | 10% | 10% | 10% |
| IoT (AF41) | 10% | 25% | 15% | - |
| Business (AF21) | 35% | 25% | 30% | 35% |
| Management (CS2) | 5% | 5% | 5% | 5% |
| Bulk (AF11) | 10% | 5% | 10% | 15% |
| Total guaranteed | 70% | 70% | 70% | 65% |
| Rest | fair-queue | fair-queue | fair-queue | fair-queue |

Why these values:
- **Oporto (HQ)** has the most users and the servers (DNS, Web, Email, FTP), so Business gets the biggest share. IoT is smaller because the IoT devices send few packets.
- **Warsaw** has an IoT network with alarm devices (motion detector, siren, webcam), so IoT gets a larger share (25%) and Bulk a small one (5%).
- **Munich** has IoT (temperature, heater, AC) and users, so it is in between.
- **The Vault** has no IoT devices, only servers in the DMZ and internal hosts, so it has no IoT class, and Bulk gets more (15%) because of the FTP server.
- **Delay, jitter and loss:** Control and IoT are small packets that need low delay, so they are separate and guaranteed. Bulk transfers create queues and delay, so they get the lowest share and cannot take bandwidth from the others. Because bandwidth is *guaranteed* and not capped, a class can use unused bandwidth of the others when the link is free.

#### 4.3 Implementation

Main commands and what they do:

| Command | Purpose |
| --- | --- |
| *ip access-list extended QOS-...* | Describes which traffic belongs to a category (protocol and port, or address) |
| *class-map match-any CM-...* | Creates a class for ingress: "traffic that matches this access list" |
| *class-map match-any EG-...* + *match ip dscp ...* | Creates a class for egress: "traffic that arrives with this DSCP mark" |
| *policy-map MARK-IN* + *set ip dscp ...* | Writes the DSCP value in the packets of each class |
| *policy-map WAN-OUT* + *bandwidth percent N* | Guarantees N% of the link to a class |
| *class class-default* + *fair-queue* | Shares what is left fairly between the remaining flows |
| *service-policy input MARK-IN* | Activates the marking on a LAN-facing interface |
| *service-policy output WAN-OUT* | Activates the queuing on the WAN interface |
| *bandwidth 2000* | Tells the router the WAN speed (2 Mbps), so percentages become kbps |

The complete commands per router are in *ConfigFIles_Sprint3/QoS.txt*. As an example, this is the QoS configuration of the Oporto router (the other routers use the same structure, with their own IoT addresses and bandwidth shares):

```
ip access-list extended QOS-BUSINESS
 permit udp any any eq domain
 permit udp any eq domain any
 permit tcp any any eq www
 permit tcp any eq www any
 permit tcp any any eq 443
 permit tcp any eq 443 any
 permit tcp any any eq smtp
 permit tcp any any eq pop3
ip access-list extended QOS-MGMT
 permit udp any any eq 514
 permit icmp any any
ip access-list extended QOS-BULK
 permit tcp any any eq 20
 permit tcp any any eq ftp
 permit tcp any eq 20 any
 permit tcp any eq ftp any
ip access-list extended QOS-IOT
 permit ip 10.42.59.224 0.0.0.15 any
 permit ip any 10.42.59.224 0.0.0.15
 permit ip host 192.168.3.6 any
 permit ip any host 192.168.3.6
!
class-map match-any CM-IOT
 match access-group name QOS-IOT
class-map match-any CM-BUSINESS
 match access-group name QOS-BUSINESS
class-map match-any CM-MGMT
 match access-group name QOS-MGMT
class-map match-any CM-BULK
 match access-group name QOS-BULK
class-map match-any EG-CONTROL
 match ip dscp cs6
class-map match-any EG-IOT
 match ip dscp af41
class-map match-any EG-BUSINESS
 match ip dscp af21
class-map match-any EG-MGMT
 match ip dscp cs2
class-map match-any EG-BULK
 match ip dscp af11
!
policy-map MARK-IN
 class CM-IOT
  set ip dscp af41
 class CM-BUSINESS
  set ip dscp af21
 class CM-MGMT
  set ip dscp cs2
 class CM-BULK
  set ip dscp af11
policy-map WAN-OUT
 class EG-CONTROL
  bandwidth percent 10
 class EG-IOT
  bandwidth percent 10
 class EG-BUSINESS
  bandwidth percent 35
 class EG-MGMT
  bandwidth percent 5
 class EG-BULK
  bandwidth percent 10
 class class-default
  fair-queue
!
interface GigabitEthernet0/0
 service-policy input MARK-IN
interface GigabitEthernet0/1
 service-policy input MARK-IN
interface GigabitEthernet0/2
 service-policy input MARK-IN
interface GigabitEthernet0/0/0
 bandwidth 2000
! service-policy output WAN-OUT  -> defined but not attached (see 4.4)
```

*MARK-IN* is applied on Oporto *Gi0/0*, *Gi0/1*, *Gi0/2*, on Warsaw *Gi0/0* and *Gi0/1* (servers), on Munich *Gi0/0*, *Gi0/1* and *Gi0/2* (servers), and on the Vault *Gi0/1*.

Evidence:

- Policy design on Oporto (*show policy-map WAN-OUT*):

![](prints/qos/Oporto-WAN-OUT.png)

- Marking counters on a LAN interface (*show policy-map interface ...*), showing the traffic matched by each class:

![](prints/qos/MARK-IN-counters.png)

#### 4.4 Packet Tracer limitations and a problem we found

| Limitation | What happened | What we did |
| --- | --- | --- |
| *service-policy* on sub-interfaces | Rejected (*Invalid input*) on *Gi0/1.100* and similar | Applied the policy on the physical interface (*Gi0/1*), which covers all the sub-interfaces |
| Tunnel interfaces | Accept only *ip address* | Policy applied on the physical WAN interface instead |
| DSCP inside GRE | The GRE tunnels do not carry the DSCP mark, so tunnel traffic is not matched by the egress classes (counters stayed at 0 for tunnel traffic; non-tunnel traffic was matched) | Documented. On real routers *qos pre-classify* is used |
| No real congestion | Packet Tracer does not simulate a full link, so queue behaviour cannot be shown with load | Shown through the class counters and the policy design |
| *show running-config interface X* and *logging trap informational* | Not supported | Used *show running-config \| begin interface X* and the default log level |
| **WAN-OUT on the WAN interface made the tunnels flap** | After attaching *WAN-OUT* to *Gi0/0/0*, the EIGRP neighbours on the tunnels went down and up every ~18 s (*retry limit exceeded*) and the OSPF neighbour of Warsaw stayed in EXSTART/EXCHANGE | See below |

**The problem.** Our first version of *WAN-OUT* had a strict-priority class for control traffic (*priority percent 5*, which on a 2 Mbps link is limited to 100 kbps). The routers of all four sites began to lose their EIGRP/OSPF neighbours on the GRE tunnels. We checked that the WAN ACLs (*OUTSIDE-IN*, *Vault-Inbound-ACL*) permit GRE correctly, that the tunnels have the same MTU on both ends and that no hello/hold timer was changed, so the QoS policy was the only change on the WAN path. Removing the policy from *Gi0/0/0* on all four routers made the tunnels stable at once (EIGRP uptime kept growing and OSPF reached FULL).

We tried a softer version, replacing *priority percent 5* by *bandwidth percent 10* (a guaranteed share without a hard limit). It was stable in our running session, but the flapping returned when the project was reopened, and stopped only when the policy was removed again from **both ends** of the link. We could not prove which packets Packet Tracer was dropping (the *EG-CONTROL* counter stayed at 0, so the routing packets were not even matched by that class), so we report it as an observed limitation and not as a proven cause.

**Final state.** The classification and marking (*MARK-IN*) are active on all sites. The queuing policy *WAN-OUT* is configured and verified with *show policy-map*, but it is **not attached** to the WAN interface of the routers in the delivered project, to keep the WAN stable. On real equipment the only step missing is *service-policy output WAN-OUT* on *Gi0/0/0*. The lesson for a real network is to test a QoS policy on a WAN link in a lab before the production deployment, and to keep control traffic in a guaranteed class.

---

### 5. Security Issues

#### 5.1 General analysis

Because of the new equipment, services and networks introduced in this sprint (the Vault, the DMZ servers, the IoT networks and the servers of Warsaw and Munich), the existing ACLs had to be adjusted. The assignment also asks the team to analyse the entire RECOMP WAN, find the potential weak spots in terms of security, and implement the countermeasures where possible. The analysis was carried out only inside the scope of the RECOMP discipline, on the Packet Tracer network.

**Method.** Each member reviewed the configuration of the devices of their area (running configuration of the routers and multilayer switches, the ACLs and where they are applied, the tunnels and routing protocols, and the services of the servers), and tested what the network allows and what it blocks. Every problem found is registered with the same fields: the problem, where it is, the risk it creates, the countermeasure applied, and its status.

**Areas analysed.**

| Area | What was checked |
| --- | --- |
| Device access | Passwords, remote access (Telnet or SSH), warning banner, privileged mode |
| Logging and monitoring | Central syslog server, time stamps on the log messages |
| Segmentation | DMZ separated from the internal networks, access between sites and to the gateways of the new networks |
| WAN edge | Anti-spoofing and ACLs on the WAN interfaces, GRE tunnels only from the known peers |
| Routing | Authentication of the routing protocols, default routes |
| Availability | Effect of the configuration (for example QoS) on the stability of the tunnels |
| Switching | Port security, DHCP snooping and the unused ports (Sprint 2 work, reviewed again) |

**Status values used in the tables:** *Solved* (countermeasure applied and verified), *Open* (problem identified, countermeasure not applied), *Proposed* (configuration written in the report but not applied in the delivered project), *Limitation* (cannot be done in Packet Tracer, documented).

**Overview of all the weak spots found.** The table groups the problems of the whole network by area, whoever found them. The last column says where the explanation, the risk and the configuration are: 5.3 (Warsaw and Munich), 5.4 (Oporto), 5.5 (hardening, DMZ and gateway protection, Vault and QoS). The Vault is covered by 5.5 #7 and by the ACL section of the Vault (section 1).

| Area | Weak spot | Where | Status | Details |
| --- | --- | --- | --- | --- |
| Device access | No passwords or plain-text passwords; Telnet as remote access; no warning banner | All routers, Campus1, R1, MLS1-5 | Solved | 5.5 #1-3 |
| Device access | Access switches without hardening (no *enable secret*, no banner) | SW1-SW12 (detailed for SW6, SW7, SW11, SW12) | Open | 5.3 #6, 5.4 #9 |
| Logging | No central logs | All routers and MLS | Solved | 5.5 #4 |
| Logging | Syslog messages of the DMZ switch blocked by *DMZ-IN* | Oporto (SW11) | Solved | 5.4 #7 |
| Segmentation | DMZ servers could start connections to the internal networks | Oporto | Solved | 5.5 #5 |
| Segmentation | Internal LANs could reach the new gateways (DMZ and Vault) | Oporto, Warsaw, Munich | Solved | 5.5 #6 |
| Segmentation | User VLANs could reach the Syslog and IoT networks | Oporto (MLS1, MLS2) | Solved | 5.4 #1 |
| Segmentation | Other sites could reach the Syslog and IoT networks | Oporto router | Solved | 5.4 #2 |
| Segmentation | The site servers can start connections to any internal network | Warsaw, Munich | Proposed | 5.3 #2 |
| IoT | IoT devices can reach any network | Oporto | Solved | 5.4 #3 |
| IoT | IoT devices can reach the internal networks of their site and of other sites | Warsaw, Munich | Proposed | 5.3 #1 |
| IoT / wireless | One shared WPA2 key for all IoT devices (the statement asks for WPA2-PSK) | All access points | Limitation | 5.3 #9, 5.4 #8 |
| WAN edge | Vault WAN ACL written but not applied | Vault | Solved | 5.5 #7 |
| WAN edge | GRE traffic crosses the Internet without encryption | Warsaw, Munich (tunnels to Oporto) | Proposed (needs the team's agreement) | 5.3 #5 |
| Routing | Routing messages not authenticated on the GRE tunnels (EIGRP and OSPF) | All tunnels; only the Munich-Campus1 link uses MD5 | Open | 5.5 #8, 5.4 #10 |
| Routing | Routing hellos sent on server, IoT and user VLANs | Oporto: solved. Warsaw (OSPF) and Munich (EIGRP): proposed | Solved / Proposed | 5.4 #4, 5.3 #3-4 |
| Switching | Server and AP ports without port security or BPDU guard | Oporto: solved. Warsaw and Munich AP ports: proposed | Solved / Proposed | 5.4 #5, 5.3 #8 |
| Switching | DTP active on the trunks | Oporto (SW12, MLS1, MLS2) | Solved | 5.4 #6 |
| Switching | Rogue DHCP server in the IoT VLAN | Warsaw, Munich | Proposed | 5.3 #7 |
| Availability | WAN queuing policy made the tunnels unstable | All routers | Solved (limitation documented) | 5.5 #9, 4.4 |

Each member's subsection below keeps the full analysis of their own area (what is already protected, the risk of each weak spot, the countermeasure and the configuration). The Oporto DMZ ACL (*DMZ-IN*) and the *deny* lines that protect the new gateways were configured by Michał Binek and are in 5.5.

#### 5.2 The Vault (Nuno Cunha)

#### 5.3 Warsaw and Munich (João Fernandes)

**Scope.** Warsaw (*BR1*, *MLS3*, *MLS4*, *MLS5*, *SW6*) and Munich (*BR2*, *Campus1*, *SW7*), the two site servers and the two IoT access points. The analysis was made on the running configurations exported at the end of the sprint (*ConfigFIles_Sprint3*) and on the ACL tests of section 2.8. The device hardening of the routers and multilayer switches (passwords, SSH, banner and syslog) was done by Michał Binek (5.5) and is present in the configurations of *BR1*, *BR2*, *Campus1*, *MLS3*, *MLS4* and *MLS5*, so it is not repeated here.

**What is already protected.**

- **Servers are not reachable from the Internet.** Both routers use PAT (*overload*) and no static NAT, so no connection can be opened from the Internet to the servers. *OUTSIDE-IN* also drops private, reserved and internal source addresses on the WAN interface.
- **Router addresses and anti-spoofing.** All LAN ACLs block traffic to every router address, including the new ones (*192.168.103.30*, *192.168.203.30*, *192.168.203.62*), and only accept the LAN's own source addresses. The new server and IoT interfaces received ACLs that follow the same rules (*SERVER-IN* and *IOT-IN*, 2.8).
- **IoT separated from the users.** The IoT devices are in their own VLAN (*VLAN 101*) and network, the access points use *WPA2-PSK* with *AES*, and each site has its own account on the IoT server, so one site cannot see or control the devices of the other (2.7.3).
- **Access ports.** Since Sprint 2, the user ports have port security (*sticky*, maximum 2 MAC addresses) and BPDU guard, and the unused ports are in *VLAN 99* and shut down.
- **EIGRP between BR2 and Campus1.** This link is authenticated with EIGRP MD5. The key chain *EIGRP* exists on both routers with the same key.

**Weak spots outside the statement.** The statement defines what each site must have (servers, IoT, routing, PAT and the ACL adjustments), and these configurations work as specified. It does not say how the new elements should be protected against the cases below, so they are weak spots the statement did not cover, and not errors in the configuration.

| # | Weak spot | Where | Risk | Countermeasure |
| --- | --- | --- | --- | --- |
| 1 | IoT devices can reach the internal networks of their site and of the other sites | Warsaw: SVI *Vlan101* of *MLS4*/*MLS5* and the IoT line of *MLS3-IN* (*permit ip 192.168.103.32 0.0.0.31 any*). Munich: last *permit* of *IOT-IN* | IoT devices are simple equipment with weak security. A compromised device can be used to attack the staff PCs | Only allow the IoT networks to reach the IoT server (*192.168.3.6*) and the DHCP server. The router addresses are already blocked (2.8) |
| 2 | The site servers can start connections to any internal network | *SERVER-IN* on *BR1* Gi0/1 and *BR2* Gi0/2 (*permit <server network> any*) | A compromised server becomes an entry point to the internal LANs (the same case as the Oporto DMZ, 5.5 #5) | Same model as *DMZ-IN*: allow DNS answers, DNS queries to Oporto (*192.168.3.2*), replies (*established*) and *echo-reply*; deny the internal networks |
| 3 | OSPF hellos are sent on the user and IoT VLANs in Warsaw | *MLS4* and *MLS5*: *Vlan10*, *20*, *30*, *40* and *101* are not passive | Any PC or IoT device can form an OSPF adjacency and redirect the traffic | *passive-interface* on these SVIs. The networks are still advertised, and *MLS4* and *MLS5* stay connected through *MLS3* (*Vlan100* and *Vlan102*) |
| 4 | EIGRP hellos are sent on the Munich user LANs, without authentication | *BR2* Gi0/1.10, .20 and .30, *Campus1* Gi0/1 (only the BR2–Campus1 link uses MD5) | A device on a user LAN can form an EIGRP adjacency and inject routes | *passive-interface* on the user interfaces |
| 5 | The branch traffic crosses the Internet in GRE without encryption | *Tunnel0* of *BR1* and *BR2* to Oporto | The IoT traffic to *192.168.3.6*, the DNS queries to Oporto and the traffic between sites can be read or changed on the provider network | GRE protected with IPsec (GRE over IPsec). It involves the four routers and must be agreed by the team. The authentication of the routing over the tunnels is in 5.5 #8 |
| 6 | The access switches have no device hardening | *SW6* and *SW7*: console without password, no *enable secret*, no banner. Remote access is already refused: the *vty* lines have *login* without a password, and the switches have no management IP | Anyone with physical access controls the switch (for example, moves the AP port or disables port security) | Same template as 5.5 #1, without SSH |
| 7 | Rogue DHCP server in the IoT VLAN | Munich: *SW7* has DHCP snooping and DAI only on VLANs 10, 20 and 30. Warsaw: DHCP snooping and DAI are disabled on *SW3*–*SW6* since Sprint 2 | A fake DHCP server gives the IoT devices a false gateway or DNS server | Munich: *ip dhcp snooping vlan 10,20,30,101* (the trunk to *BR2* is already trusted). Warsaw: not possible in Packet Tracer, where DAI dropped legitimate ARP on these switches (Sprint 2) |
| 8 | The AP ports have no port security and no BPDU guard | *SW6* Fa0/21 and *SW7* Fa0/16 (only *portfast*) | Someone can replace the AP by a PC or a switch and enter the IoT VLAN, or send BPDUs and change the STP topology | *spanning-tree bpduguard enable* and port security with a maximum that fits the AP and its devices |
| 9 | One shared WPA2 key for all IoT devices | Access points *WARSAW_IOT* and *MUNICH_IOT* | If the key leaks, the whole IoT VLAN is open, and changing it means reconfiguring every device | The statement requires *WPA2-PSK*. A strong passphrase, *AES* only, one SSID and VLAN per site, and weak spot 1 limit the damage. *WPA2-Enterprise* (802.1X with a RADIUS server) would give each device its own credentials |

**Proposed configuration** (not applied in the delivered project):

The ACL lines that change are replaced with the same sequence number (shown by *show access-lists*), so they stay above the final *deny ip any any*.

- Weak spot 1, Warsaw. On *MLS4* and *MLS5*. The HSRP line keeps the hellos between the two switches. On *BR1*, the IoT line of *MLS3-IN* (added as line 185, 2.8) changes to *permit ip 192.168.103.32 0.0.0.31 host 192.168.3.6*:

```
ip access-list extended IOT-IN
 permit udp any any eq bootps
 permit udp 192.168.103.32 0.0.0.31 host 224.0.0.2 eq 1985
 permit ip 192.168.103.32 0.0.0.31 host 192.168.3.6
 deny ip any any
!
interface Vlan101
 ip access-group IOT-IN in
!
```

- Weak spot 1, Munich. On *BR2*, the last *permit* of *IOT-IN* changes to:

```
ip access-list extended IOT-IN
 no <seq>
 <seq> permit ip 192.168.203.32 0.0.0.31 host 192.168.3.6
!
```

- Weak spot 3. On *MLS4* and *MLS5*:

```
router ospf 1
 passive-interface Vlan10
 passive-interface Vlan20
 passive-interface Vlan30
 passive-interface Vlan40
 passive-interface Vlan101
!
```

- Weak spot 4. On *BR2* (on *Campus1*, *passive-interface GigabitEthernet0/1*):

```
router eigrp 1
 passive-interface GigabitEthernet0/1.10
 passive-interface GigabitEthernet0/1.20
 passive-interface GigabitEthernet0/1.30
!
```

- Weak spots 6, 7 and 8. On *SW6* and *SW7* (the DHCP snooping line only on *SW7*; the AP port is Fa0/21 on *SW6* and Fa0/16 on *SW7*):

```
enable secret <password>
service password-encryption
username admin secret <password>
banner motd #Authorised access only - RECOMP M1B03#
line con 0
 login local
!
ip dhcp snooping vlan 10,20,30,101
!
interface FastEthernet0/16
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 5
!
```

#### 5.4 Oporto (HQ) (Francisco Magalhães)

**Scope.** Oporto: the *Oporto* router, *MLS1*, *MLS2*, *SW1* and *SW2*, plus what we added in Sprint 3: the DMZ switch *SW11*, *SW12* (Syslog server and access point), the five DMZ servers, the Syslog server and the IoT network (*VLAN 101*). The analysis was done on the running configurations of *Oporto*, *MLS1*, *MLS2*, *SW11* and *SW12* and on the ACLs already configured (*MLS1-IN*, *MLS2-IN*, *DMZ-IN* and *OUTSIDE-IN*). QoS for this site has its own section and is not repeated here.

**What is already protected.**

- **Servers are not reachable from the Internet.** The *Oporto* router uses PAT (*overload*) and has no static NAT, so nothing from the Internet can open a connection to the DMZ servers. *OUTSIDE-IN* also drops private, reserved and internal source addresses on the WAN interface (*GigabitEthernet0/0/0*) and blocks traffic addressed to the router.
- **DMZ separated from the internal networks.** *DMZ-IN* only lets the DMZ servers send replies (*tcp established*, *echo-reply*) and DNS, and denies the private networks (*10.0.0.0/8*, *172.16.0.0/12*, *192.168.0.0/16*, *192.186.0.0/16*). A compromised server cannot start connections to the LANs.
- **Router addresses and anti-spoofing.** *MLS1-IN* and *MLS2-IN* block traffic to the router addresses of the three sites and only accept Oporto source addresses (*10.42.56.0/22*).
- **Device access.** The router, *MLS1* and *MLS2* have *enable secret*, encrypted passwords, a local user, SSH version 2 only on the *vty* lines, a console with login and a banner.
- **Unused ports.** On *SW11* and *SW12* the unused ports are in *VLAN 99* (BLACKHOLE) and shut down. The trunks from *SW12* to the multilayer switches use native *VLAN 50* and only allow *VLANs 50, 100 and 101*.
- **IoT.** The access point uses *WPA2-PSK* with *AES* (WPA2-PSK is what the statement asks for) and the IoT devices have their own VLAN and network.

**Weak spots outside the statement.** The statement says what the site must have (DMZ, Syslog, IoT, DNS, DHCP and routing) and the configurations do that. It does not say how to protect the new parts, so the points below are weak spots the statement did not cover, not mistakes in the configuration. Two limits of Packet Tracer 8.2.2 changed the solution: it does not accept ACLs on *Tunnel* interfaces, and the *log* keyword is rejected in the ACLs of the multilayer switches.

| # | Weak spot | Where | Risk | Countermeasure |
| --- | --- | --- | --- | --- |
| 1 | User VLANs can reach the Syslog and IoT networks | *MLS1* and *MLS2*: *Vlan10*, *20*, *30* and *40* have no ACL, and traffic between VLANs never goes through the router ACLs | A user PC can reach the Syslog server and the IoT devices | ACL *PROTECT-SRV-IOT* inbound on the four user SVIs. Syslog (*udp 514*) is still allowed |
| 2 | Other sites can reach the Syslog and IoT networks | *Oporto* router: *Tunnel0* to *Tunnel2* have no ACL | A device in Warsaw, Munich or the Vault can reach the IoT devices and the Syslog server | ACL *PORTO-OUT*, outbound on *GigabitEthernet0/0* and *GigabitEthernet0/1* (towards the MLSs), since the tunnels do not accept ACLs. Replies from the IoT and DNS servers are still allowed |
| 3 | IoT devices can reach any network | *MLS1-IN*, *MLS2-IN* (*permit ip 10.42.56.0 0.0.3.255 any*) and PAT list 1 include the IoT network (*10.42.59.224/28*) | IoT devices are simple and have weak security. If one is compromised it can be used against the staff PCs, other sites or the Internet | ACL *IOT-IN* inbound on *Vlan101*: only DNS to *192.168.3.2*, TCP to the IoT server *192.168.3.6* and the HSRP hellos |
| 4 | OSPF hellos are sent on the Servers and IoT VLANs | *MLS1* and *MLS2*: *Vlan100* and *Vlan101* are not passive | An IoT device can form an OSPF adjacency and redirect traffic | *passive-interface* on *Vlan100* and *Vlan101*. The networks are still advertised |
| 5 | The new server ports and the AP port have no port security | *SW11* Fa0/1 to Fa0/5 and Gi0/1, *SW12* Fa0/1 and Fa0/2 (only *portfast*) | Someone can replace a server with a PC, or the AP with a PC or a switch, and get into the DMZ or the IoT VLAN, or send BPDUs and change the STP topology | Port security with *sticky* addresses and *BPDU guard* on the *portfast* ports (below) |
| 6 | DTP is active on the trunks to *SW12* | *SW12* Gi0/1 and Gi0/2, *MLS1* and *MLS2* Gi0/2 | A device can negotiate a trunk and see all the VLANs | *switchport nonegotiate* on both ends of the trunks |
| 7 | Syslog messages from *SW11* do not reach the Syslog server | *DMZ-IN*: the line that denies *192.168.3.0/27* to *10.0.0.0/8* also blocks *SW11* (*192.168.3.7*) | Security events from the DMZ switch, like a port-security violation, are lost | New line 5 in *DMZ-IN*: permit *udp* from *192.168.3.7* to *10.42.59.211*, port 514 |
| 8 | One WPA2 key shared by all IoT devices | Access point *Oporto-IoT* | If the key leaks the whole IoT VLAN is open, and changing it means reconfiguring every device | Not possible in the CLI. A strong passphrase, *AES* only and weak spot 3 limit the damage. *WPA2-Enterprise* would give each device its own credentials |
| 9 | No device hardening on the access switches (not applied) | *SW11* and *SW12*: console without password, no *enable secret*, no banner, *vty* lines with *login* and no password | Anyone with physical access controls the switch, for example moving the AP port or disabling port security | Same template as the router and the MLSs: *enable secret*, user, *login local* on the console and banner |
| 10 | OSPF hellos are not authenticated (not applied) | *Oporto*, *MLS1* and *MLS2*: the *ip ospf authentication-key* lines are there, but there is no *ip ospf authentication* on the interfaces | A device that sends OSPF hellos can form an adjacency | *ip ospf authentication* on the OSPF interfaces, with the existing key |

**Applied configuration:**

- Weak spot 5, *SW11*. One MAC per DMZ server, with *violation shutdown*, so a foreign device is shut out right away. On the uplink to the router the mode is *restrict*, so a spoofed address cannot take the whole DMZ down:

```
interface range FastEthernet0/1 - 5
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree bpduguard enable
!
interface GigabitEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation restrict
!
```

- Weak spots 5 and 6, *SW12*. The Syslog server has one MAC. The access point bridges the IoT devices, so the switch sees the AP and the four devices (webcam, siren, motion detector and light). The maximum is 5 and the mode is *restrict*, because with *shutdown* one rogue wireless device would disable the AP port and the whole IoT network. DTP is turned off on the two trunks:

```
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 spanning-tree bpduguard enable
!
interface FastEthernet0/2
 switchport mode access
 switchport port-security
 switchport port-security maximum 5
 switchport port-security mac-address sticky
 switchport port-security violation restrict
 spanning-tree bpduguard enable
!
interface range GigabitEthernet0/1 - 2
 switchport nonegotiate
!
```

- Weak spots 1, 3, 4 and 6, *MLS1* and *MLS2* (same configuration on both). The HSRP line in *IOT-IN* keeps the hellos between the two switches working, and the last *deny* gives a hit counter:

```
interface GigabitEthernet0/2
 switchport nonegotiate
!
router ospf 1
 passive-interface Vlan100
 passive-interface Vlan101
!
ip access-list extended PROTECT-SRV-IOT
 permit udp any host 10.42.59.211 eq 514
 deny ip any 10.42.59.208 0.0.0.15
 deny ip any 10.42.59.224 0.0.0.15
 permit ip any any
!
ip access-list extended IOT-IN
 permit udp any host 224.0.0.102 eq 1985
 permit udp 10.42.59.224 0.0.0.15 host 192.168.3.2 eq 53
 permit tcp 10.42.59.224 0.0.0.15 host 192.168.3.6
 deny ip any any
!
interface Vlan10
 ip access-group PROTECT-SRV-IOT in
interface Vlan20
 ip access-group PROTECT-SRV-IOT in
interface Vlan30
 ip access-group PROTECT-SRV-IOT in
interface Vlan40
 ip access-group PROTECT-SRV-IOT in
interface Vlan101
 ip access-group IOT-IN in
!
```

- Weak spots 2 and 7, *Oporto* router. The new line in *DMZ-IN* has sequence number 5 so it sits above the *deny* lines. *PORTO-OUT* allows the replies of the IoT server and of the DNS server to the IoT devices, which the last two *deny* lines would block otherwise. Traffic from the tunnels and the routing protocols still passes through the last *permit*:

```
ip access-list extended DMZ-IN
 5 permit udp host 192.168.3.7 host 10.42.59.211 eq 514
!
ip access-list extended PORTO-OUT
 permit udp any host 10.42.59.211 eq 514
 permit tcp host 192.168.3.6 10.42.59.224 0.0.0.15 established
 permit udp host 192.168.3.2 eq 53 10.42.59.224 0.0.0.15
 deny ip any 10.42.59.208 0.0.0.15
 deny ip any 10.42.59.224 0.0.0.15
 permit ip any any
!
interface GigabitEthernet0/0
 ip access-group PORTO-OUT out
interface GigabitEthernet0/1
 ip access-group PORTO-OUT out
!
```

#### 5.5 Michał Binek - device hardening, DMZ and gateway protection, QoS

| # | Problem | Where | Risk | Countermeasure | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | No password on privileged mode and the console; plain-text passwords in the config | All routers, Campus1, R1, MLS1-5 | Anyone with console access controls the device; passwords visible in the config | *enable secret*, local user with *username admin secret*, *login local* on console and vty, *service password-encryption* | Solved |
| 2 | Remote access with Telnet (clear text, credentials captured on the network) | vty lines of all routers and MLS | Passwords sniffed | SSH version 2 only (*ip ssh version 2*, RSA key, *transport input ssh*) | Solved |
| 3 | No warning banner | All devices | No legal notice for unauthorised access | *banner motd* "Authorised access only - RECOMP M1B03" | Solved |
| 4 | No central logs: events and attacks are not recorded | All routers and MLS | Incidents are not detected or investigated | Syslog server *Oporto-Syslog* (10.42.59.211), *service timestamps log datetime msec*, *logging host* on every device | Solved (R1 was added last and reports to the same server) |
| 5 | DMZ servers (192.168.3.0/27) could reach the internal networks | Oporto router, interface *Gi0/2* | If a DMZ server is compromised, the attacker can move to the internal LAN | ACL *DMZ-IN*: DNS answers and established replies allowed, access to 10/8, 172.16/12, 192.168/16 and 192.186/16 denied, Internet allowed | Solved |
| 6 | Internal LANs could reach the new gateways (DMZ 192.168.3.1 and Vault 10.31.111.1 / .6) | Oporto, Warsaw, Munich and Campus1 LAN ACLs | Direct attacks and scans against the routers | Three *deny* lines added at the top of *MLS1-IN*, *MLS2-IN*, *MLS3-IN*, *STAFF-IN*, *ACCOUNTING-IN*, *HR-IN*, *CAMPUS1-IN*, *USERS-IN* and *BR2-IN* | Solved |
| 7 | The Vault WAN ACL was written but not applied | Vault router, *Gi0/0/0* | The Vault accepted spoofed or unwanted traffic from the Internet | *ip access-group Vault-Inbound-ACL in* (anti-spoofing, GRE only from the three tunnel peers, replies only) | Solved |
| 8 | Routing messages are not authenticated on the GRE tunnels | Oporto, Warsaw, Munich and Vault tunnels | A device that reaches the tunnel could inject false routes | EIGRP MD5 / OSPF authentication on the tunnels | Open for the tunnels (the Munich-Campus1 link already uses EIGRP MD5 with a key chain on both routers) |
| 9 | WAN queuing policy (*WAN-OUT*) disturbed the tunnels | All 4 routers, *Gi0/0/0* | Availability: the WAN routing was unstable | Policy removed from the WAN interface, documented in section 4.4 | Solved (limitation documented) |

Design decisions that look like problems but are intentional: the router-protection ACLs block SSH from the LANs to the routers, so the routers are managed from the console. SSH is enabled so it can be used from a management host when needed.

**Configuration (all devices; the full commands are in *ConfigFIles_Sprint3/Security.txt*):**

```
enable secret cisco
service password-encryption
username admin secret cisco
ip domain-name recomp.com
crypto key generate rsa            (modulus 1024)
ip ssh version 2
banner motd #Authorised access only - RECOMP M1B03#
line con 0
 login local
line vty 0 4
 login local
 transport input ssh
service timestamps log datetime msec
logging host 10.42.59.211
```

DMZ protection on the Oporto router:

```
ip access-list extended DMZ-IN
 permit udp host 192.168.3.2 any eq domain
 permit udp host 192.168.3.2 eq domain any
 permit tcp 192.168.3.0 0.0.0.31 any established
 permit icmp 192.168.3.0 0.0.0.31 any echo-reply
 deny ip 192.168.3.0 0.0.0.31 10.0.0.0 0.255.255.255
 deny ip 192.168.3.0 0.0.0.31 172.16.0.0 0.15.255.255
 deny ip 192.168.3.0 0.0.0.31 192.168.0.0 0.0.255.255
 deny ip 192.168.3.0 0.0.0.31 192.186.0.0 0.0.255.255
 permit ip 192.168.3.0 0.0.0.31 any
 deny ip any any
interface GigabitEthernet0/2
 ip access-group DMZ-IN in
```

Protection of the new gateways (lines added at the top of the LAN ACLs listed in problem 6) and of the Vault WAN port:

```
ip access-list extended MLS1-IN
 5 deny ip any host 192.168.3.1
 6 deny ip any host 10.31.111.1
 7 deny ip any host 10.31.111.6
!
interface GigabitEthernet0/0/0        (Vault router)
 ip access-group Vault-Inbound-ACL in
```

**Checks (evidence):**

- SSH version 2 enabled and the login prompt (*show ip ssh*, login with the local user):

![](prints/security/ssh.png)

- DMZ ACL with the match counters (*show ip access-lists DMZ-IN*):

![](prints/security/DMZ-IN.png)

- Syslog server receiving the messages of the routers:

![](prints/security/syslog.png)

- Stable tunnels after the QoS change (*show ip eigrp neighbors* and *show ip ospf neighbor*):

![](prints/security/neighbors.png)

The commands are in *ConfigFIles_Sprint3/Security.txt*.
