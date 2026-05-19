# 🌐 Enterprise Network Infrastructure Project

A comprehensive multi-site enterprise network design featuring VLANs, HSRP redundancy, OSPF routing, GRE tunneling, NAT, and DHCP — simulated in Cisco Packet Tracer.


## Overview

This project simulates a large-scale enterprise network connecting multiple branch sites through a central WAN core. It demonstrates real-world networking concepts including redundancy, dynamic routing, network address translation, and secure inter-site tunneling.

---

## Network Topology

The network is divided into three major zones:

| Zone | Description |
|------|-------------|
| **Left Site** | Multi-VLAN access layer with HSRP-redundant distribution switches |
| **WAN Core** | Serial-linked routers with GRE tunnel overlay and OSPF routing |
| **Right Site** | Large-scale VLAN deployment with multi-layer switching and end-user segments |


## Addressing Scheme

### VLANs

| VLAN | Network | Default Gateway |
|------|---------|-----------------|
| VLAN 2 | 192.168.2.0/24 | 192.168.2.253 |
| VLAN 3 | 192.168.0.0/24 | 192.168.0.253 |
| VLAN 4 | 192.168.1.0/24 | 192.168.1.253 |
| VLAN 5 | 192.168.3.0 – .192 | 192.168.3.62 |
| VLAN 6 | 192.168.3.64 – .224 | 192.168.3.94 |
| VLAN 7 | 192.168.3.96 – .240 | 192.168.3.110 |
| VLAN 8 | 192.168.3.112 – .240 | 192.168.3.126 |
| VLAN 9 | 192.168.3.128 – .240 | 192.168.3.142 |

### WAN / Tunnel

| Link | Network |
|------|---------|
| WAN Segment 1 | 100.0.0.0/8 |
| WAN Segment 2 | 14.0.0.0 |
| WAN Segment 3 | 15.0.0.0 |
| WAN Segment 4 | 17.0.0/8 |
| GRE Tunnel | 100.0.0.2/255.0.0.0 |

### NAT Summary (Right-Side Router)

| ACL | Translation |
|-----|-------------|
| access-list 10 — permit 10.0.0.0/0.255.255 | ip nat inside source list 10 interface Serial0/3/0 overload |

---

## Features & Configurations

### ✅ VLAN Segmentation
- 9 VLANs configured across the network
- Inter-VLAN routing via Layer 3 switching

### ✅ HSRP (Hot Standby Router Protocol)
- Configured on VLAN interfaces 2–9
- Standby priority: **200** with **preempt** enabled on all groups
- Provides gateway redundancy for all user segments

```
int vlan 2
 standby 2 ip 192.168.2.253
 standby 2 priority 200
 standby 2 preempt
```

### ✅ DHCP
- Separate DHCP pools for each VLAN
- DNS server: `8.8.8.8` for all pools
- Excluded addresses configured to reserve gateway IPs

### ✅ OSPF (Open Shortest Path First)
- `router ospf 1`
- `network 0.0.0.0 255.255.255.255 area 0`
- Redistributes all connected networks into area 0

### ✅ GRE Tunnel
- Tunnel interface connecting WAN routers
- Tunnel source: `Serial0/3/0`
- Tunnel destination: `14.0.0.2` / `16.0.0.1`
- Tunnel IP: `100.0.0.2/255.0.0.0`

```
interface Tunnel0
 ip address 100.0.0.2 255.0.0.0
 tunnel source Serial0/3/0
 tunnel destination 14.0.0.2
```

### ✅ NAT (Network Address Translation)
- PAT (overload) configured on WAN-facing serial interfaces
- ACL 10 permits internal `10.0.0.0/8` traffic for translation

---

## Technologies Used

- **Cisco Packet Tracer** — Network simulation
- **Cisco IOS** — Router and switch operating system
- **Protocols**: OSPF, HSRP, DHCP, NAT/PAT, GRE

---


