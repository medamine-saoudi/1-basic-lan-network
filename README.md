# Project 01 – Basic LAN Network

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-blue)


## Project Overview

This project demonstrates the design, configuration, and troubleshooting of a local area network in Cisco Packet Tracer. The network consists of one Cisco 2960-24TT switch and four PCs.

## Network Topology

![Network topology showing SW1 and four PCs](Topology-Basic_LAN_Network.png)

## Technologies Used

- Cisco Packet Tracer and Cisco IOS
- IPv4 addressing and subnetting
- Layer 2 switching and Ethernet
- ARP and ICMP
- VLAN 1 and Spanning Tree PortFast

## IP Addressing

The LAN uses `192.168.1.0/24` with subnet mask `255.255.255.0`.

| Device | IPv4 address | Switch port or interface |
|---|---|---|
| PC1 | `192.168.1.10` | `Fa0/1` |
| PC2 | `192.168.1.11` | `Fa0/2` |
| PC3 | `192.168.1.12` | `Fa0/3` |
| PC4 | `192.168.1.13` | `Fa0/4` |
| SW1 | `192.168.1.254` | `Vlan1` |

## Switch Configuration

[Download the sanitized SW1 startup configuration](SW1-config.txt)

SW1 uses access mode and Spanning Tree PortFast on ports `Fa0/1` through `Fa0/4`. The configuration includes the hostname, a management IP on VLAN 1, console authentication, and an MOTD banner. The enable secret and console password were removed from the downloadable copy.

## MAC Address Table

| Device | MAC address | Switch port |
|---|---|---|
| PC1 | `0060.5cdb.595a` | `Fa0/1` |
| PC2 | `0006.2a7c.708a` | `Fa0/2` |
| PC3 | `0060.5c4b.cc49` | `Fa0/3` |
| PC4 | `000b.bebd.2c37` | `Fa0/4` |

## ARP Analysis

I used the ARP table to verify IPv4-to-MAC address mappings and observed a gratuitous ARP message in Packet Tracer Simulation Mode.

## Troubleshooting

| Problem | Fix | Packet loss before | Packet loss after |
|---|---|---|---|
| PC2 switch port disabled | Re-enabled `Fa0/2` with `no shutdown` | 100% | 0% |
| PC3 configured in the wrong subnet | Restored `192.168.1.12/24` | 100% | 0% |
| PC4 Ethernet cable disconnected | Reconnected PC4 to SW1 | 100% | 0% |

## Final Connectivity Tests

| Source | Destination | Sent | Received | Packet loss |
|---|---|---:|---:|---:|
| PC1 | PC2 | 4 | 4 | 0% |
| PC1 | PC3 | 4 | 4 | 0% |
| PC1 | PC4 | 4 | 4 | 0% |
| PC1 | SW1 | 4 | 4 | 0% |
| **Total** | | **16** | **16** | **0%** |

After restoring connectivity, I saved the switch configuration with `copy running-config startup-config`.

## Screenshots

[Download the Packet Tracer screenshots (ZIP)](screenshots.zip)

The archive includes the final ping tests, the switch CLI output confirming that the configuration was saved, and screenshots from troubleshooting. The PC4 disconnection screenshot shows the simulated cable fault.

## Verification Commands

- **Switch:** `show mac address-table`, `show ip interface brief`, `show running-config`, `show startup-config`
- **PCs:** `ping`, `arp -a`, `ipconfig /all`

## Skills Developed

LAN design, Cisco IOS configuration, IPv4 addressing, troubleshooting, and technical documentation.

## Author

**Saoudi Med Amine** · Networking Student | Aspiring Network Engineer

## Next Project

Project 02 – Connecting Two Networks
