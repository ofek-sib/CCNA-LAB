# CCNA-LAB — Enterprise Network & Security

A small-company network and security lab built in Cisco Packet Tracer.

## Overview

This lab simulates a company network with three VLANs, inter-VLAN routing, DHCP, NAT, access control, secure device management, and centralized Syslog logging. An ISP router and an external test server simulate connectivity outside the company network.

## Topology

Employee PCs and guest PCs connect to a Cisco 2960 switch. The switch connects to router R1 using an 802.1Q trunk. R1 provides inter-VLAN routing and NAT, and connects to a simulated ISP router and external test server.

## VLAN and IP Plan

| VLAN | Purpose | Network | Default Gateway |
|---:|---|---|---|
| 10 | Employees | `192.168.10.0/24` | `192.168.10.1` |
| 20 | IT and internal server | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Guests | `192.168.30.0/24` | `192.168.30.1` |

The internal server uses the static address `192.168.20.10`. Client PCs receive addresses through DHCP.

## Implemented Features

- VLANs and 802.1Q trunking
- Router-on-a-stick inter-VLAN routing
- DHCP pools for all three VLANs
- NAT overload for outbound connectivity
- Guest ACL that blocks access to internal networks
- SSH management restricted to VLAN 20
- Port Security with sticky MAC addresses and a one-device limit per access port
- PortFast and BPDU Guard on endpoint ports
- Shutdown of unused switch ports
- Syslog forwarding to the internal server over UDP port 514

## Verification

- PCs received DHCP addresses from the correct VLANs.
- Employee PCs reached their gateway and the internal server.
- Internal PCs reached the external test server through NAT.
- Guest PCs reached the external test server but were blocked from the internal server.
- SSH access worked from the IT VLAN and was rejected from the employee VLAN.
- Sticky MAC addresses were learned on endpoint switch ports.
- Syslog messages were received by the internal server.

## Project File

Download and open [`CCNA-LAB.pkt`](CCNA-LAB.pkt) with Cisco Packet Tracer.

## Notes and Future Improvements

The ISP and external server are simulated; this lab does not connect to the live Internet. VLAN 20 currently contains both the IT workstation and internal server to keep the design to three VLANs. Future improvements could include separate IT and server VLANs, plus internal DNS and HTTP services.

All credentials in the Packet Tracer file are for lab use only.
