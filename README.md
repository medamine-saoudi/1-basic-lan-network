# Project 01 – Basic LAN Network

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue)


## Project Overview

This project demonstrates the design, implementation,
configuration and troubleshooting of a Local Area Network
(LAN) using Cisco Packet Tracer.

The network consists of one Cisco 2960-24TT switch
and four end devices.

## Network Topology

![Network Topology](topology.png)

## Technologies Used

- Cisco Packet Tracer
- Cisco IOS
- IPv4 Addressing
- Subnetting
- Layer 2 Switching
- Ethernet
- ARP and ICMP
- VLAN 1
- Spanning Tree PortFast

## IP Addressing

Network: 192.168.1.0/24

Subnet Mask: 255.255.255.0

| Device | IP Address | Switch Port |
|---|---|---|
| PC1 | 192.168.1.10 | Fa0/1 |
| PC2 | 192.168.1.11 | Fa0/2 |
| PC3 | 192.168.1.12 | Fa0/3 |
| PC4 | 192.168.1.13 | Fa0/4 |
| SW1 | 192.168.1.254 | VLAN 1 |

## Switch Configuration

- Hostname configuration
- Console authentication
- Enable secret
- MOTD banner
- Management IP address
- Access port configuration
- Spanning Tree PortFast
- Startup configuration

## MAC Address Table

| Device | MAC Address | Port |
|---|---|---|
| PC1 | 0060.5cdb.595a | Fa0/1 |
| PC2 | 0006.2a7c.708a | Fa0/2 |
| PC3 | 0060.5c4b.cc49 | Fa0/3 |
| PC4 | 000b.bebd.2c37 | Fa0/4 |

## ARP Analysis

Verified IPv4-to-MAC address mappings using the ARP table.
Observed Gratuitous ARP in Packet Tracer Simulation Mode.

## Troubleshooting

Three common network failures were simulated
and successfully resolved.

| Problem | Solution | Before | After |
|---|---|---|---|
| Disabled switch port | no shutdown | 100% loss | 0% loss |
| Incorrect IP address | Correct IPv4 address | 100% loss | 0% loss |
| Disconnected cable | Reconnect Ethernet cable | 100% loss | 0% loss |

## Final Connectivity Tests

| Source | Destination | Sent | Received | Loss |
|---|---|---|---|---|
| PC1 | PC2 | 4 | 4 | 0% |
| PC1 | PC3 | 4 | 4 | 0% |
| PC1 | PC4 | 4 | 4 | 0% |
| PC1 | SW1 | 4 | 4 | 0% |

### Final Results

- 16/16 successful ICMP responses
- 0% final packet loss
- 3/3 network failures resolved
- Switch configuration successfully saved

## Verification Commands

- show mac address-table
- show ip interface brief
- show running-config
- show startup-config
- ping
- arp -a
- ipconfig /all

## Skills Developed

- Network Design
- Cisco IOS Configuration
- Network Troubleshooting
- IPv4 Addressing
- Root Cause Analysis
- Technical Documentation

## Security Notice

This project is an educational networking simulation.

## Author

**Saoudi Med Amine**

Networking Student | Aspiring Network Engineer

## Next Project

Project 02 – Connecting Two Networks
