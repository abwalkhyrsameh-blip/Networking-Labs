# Lab 01 – Basic LAN Configuration

## Overview
This lab demonstrates a basic Local Area Network (LAN) using a Cisco Catalyst 2960 switch and four PCs.

## Network Topology
- 1 × Cisco 2960-24TT Switch
- 4 × PCs
- Star Topology

## IP Addressing
| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC3 | 192.168.1.2 | 255.255.255.0 |
| PC5 | 192.168.1.4 | 255.255.255.0 |

## Configuration
- Static IPv4 addressing
- Ethernet connectivity through a central switch
- No default gateway required for communication within the same subnet

## Connectivity Testing

The following test was performed:

```bash
ping 192.168.1.4
```

**Result:** Successful connectivity confirmed between the tested PCs.

## Technologies
- Cisco Packet Tracer
- Ethernet
- IPv4
- LAN Switching

## Project File
`Lab-01-Basic-LAN.pkt`

## Learning Objectives
- Understand Star Topology
- Configure static IPv4 addresses
- Understand subnet masks
- Test connectivity using ICMP Ping
