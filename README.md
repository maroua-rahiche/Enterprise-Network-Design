# Enterprise Network Design: VLANs, Router-on-a-Stick and ACL

A Cisco Packet Tracer project that segments a small company network into three VLANs, routes between them with a single router (Router-on-a-Stick), and uses an access control list (ACL) to isolate the Sales VLAN from the IT VLAN.

## Overview

| Department | VLAN | Subnet | Gateway |
|---|---|---|---|
| Administration | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Sales | 20 | 192.168.20.0/24 | 192.168.20.1 |
| IT | 30 | 192.168.30.0/24 | 192.168.30.1 |

Each VLAN has its own access switch and three PCs. Server0 is connected to the core switch.

## Topology

![Topology](topology-secrein.png)

- Router 2911 (`Gig0/0`) connects to the core switch 2960 (`Fa0/4`) over a trunk.
- Core switch `Fa0/1`, `Fa0/2` and `Fa0/3` connect to the VLAN10, VLAN20 and VLAN30 switches (trunks).
- Core switch `Fa0/5` connects to Server0 (access port, VLAN10).
- Each access switch connects its PCs on `Fa0/1-3` (access ports) and its uplink on `Fa0/4` (trunk).

## Devices and IP plan

| Device | VLAN | IP address | Mask | Gateway |
|---|---|---|---|---|
| PC0 | 10 | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| PC6 | 10 | 192.168.10.3 | 255.255.255.0 | 192.168.10.1 |
| PC1 | 10 | 192.168.10.4 | 255.255.255.0 | 192.168.10.1 |
| PC2 | 20 | 192.168.20.2 | 255.255.255.0 | 192.168.20.1 |
| PC7 | 20 | 192.168.20.3 | 255.255.255.0 | 192.168.20.1 |
| PC3 | 20 | 192.168.20.4 | 255.255.255.0 | 192.168.20.1 |
| PC5 | 30 | 192.168.30.2 | 255.255.255.0 | 192.168.30.1 |
| PC8 | 30 | 192.168.30.3 | 255.255.255.0 | 192.168.30.1 |
| PC4 | 30 | 192.168.30.4 | 255.255.255.0 | 192.168.30.1 |
| Server0 | 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |

## How it works

Switch ports facing PCs are access ports assigned to one VLAN. Ports between switches, and between the core switch and the router, are 802.1Q trunks. The router has one sub-interface per VLAN, each acting as that VLAN's default gateway, so traffic between VLANs goes up to the router and back down.

## Security policy (ACL)

| From | To | Policy |
|---|---|---|
| Sales (VLAN20) | IT (VLAN30) | Denied |
| Sales (VLAN20) | Administration, Server | Allowed |
| Administration (VLAN10) | All VLANs | Allowed |
| IT (VLAN30) | Sales (VLAN20) | Denied in practice (replies are blocked) |

The ACL is applied inbound on the Sales sub-interface (`Gig0/0.20`), close to the traffic source. The final `permit ip any any` is required, because every ACL ends with an implicit deny.

## Configuration

Full configuration files are in the [`configs/`](configs/) folder. A short version:

### Access switch (example: VLAN10)

```
hostname SW-VLAN10
vlan 10
 name administration
interface range fa0/1-3
 switchport mode access
 switchport access vlan 10
interface fa0/4
 switchport mode trunk
```

VLAN20 and VLAN30 switches are identical with their own VLAN number and name.

### Core switch

```
hostname SW-CORE
vlan 10
 name administration
vlan 20
 name sales
vlan 30
 name IT
interface range fa0/1-4
 switchport mode trunk
interface fa0/5
 switchport mode access
 switchport access vlan 10
```

### Router

```
hostname R1
interface gig0/0
 no shutdown
interface gig0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gig0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gig0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

### ACL (on the router)

```
ip access-list extended BLOCK-SALES-TO-IT
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
interface gig0/0.20
 ip access-group BLOCK-SALES-TO-IT in
```

`0.0.0.255` is a wildcard mask: the first three octets must match and the last one can be anything, which covers the whole /24.

## Verification

Useful commands:

```
show vlan brief
show interfaces trunk
show ip interface brief
show access-lists
show ip interface gig0/0.20
```

### Connectivity tests

| Source | Destination | Expected result |
|---|---|---|
| PC0 (VLAN10) | PC2 (VLAN20) | Success |
| PC0 (VLAN10) | PC5 (VLAN30) | Success |
| PC0 (VLAN10) | Server0 | Success |
| PC2 (VLAN20) | PC0 (VLAN10) | Success |
| PC2 (VLAN20) | Server0 | Success |
| PC2 (VLAN20) | PC5 (VLAN30) | **Fails** (blocked by ACL) |
| PC5 (VLAN30) | PC2 (VLAN20) | **Fails** (reply blocked by ACL) |

Notes:

- The first packet between two hosts may fail while ARP resolves. Send it again.
- A blocked ping shows `Destination host unreachable`, not `Request timed out`.
- `show access-lists` shows a match counter next to the `deny` line. It increases with every blocked ping, which confirms the ACL is the cause.

Screenshots of the results are in the [`images/`](images/) folder.

## Requirements

- Cisco Packet Tracer (open `Enterprise-Network-Design.pkt`)

## Possible improvements

- DHCP on the router
- A dedicated server VLAN
- Port security and SSH management
- NAT and an ISP router for Internet access

## Author

RAHICHE MAROUA
