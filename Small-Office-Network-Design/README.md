# Small Office Network Design and Troubleshooting

## Project Overview

A simulated small office network designed, configured, and tested using Cisco Packet Tracer. This project demonstrates network infrastructure implementation, service configuration, connectivity verification, and structured NOC troubleshooting.

## Project Objectives

- Design and implement a small office network.
- Configure routers, switches, servers, and client devices.
- Implement DHCP and DNS services.
- Configure inter-network communication.
- Host an internal web application.
- Troubleshoot and resolve common network incidents.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- IPv4 Networking
- DHCP
- DNS
- HTTP
- ICMP
- ARP

## Network Topology

The network consists of:

- 1 Cisco 1941 Router
- 1 Cisco 2960 Switch
- 4 Client PCs
- 1 DHCP Server
- 1 DNS Server
- 1 Web Server
- 1 External Server

![Network Topology](Screenshots/01-Network-Topology.png)

## IP Addressing Scheme

| Device | IP Address |
|---|---|
| Router R1 – G0/0 | 192.168.1.1 |
| Router R1 – G0/1 | 10.0.0.1 |
| Switch SW1 | 192.168.1.2 |
| DHCP Server | 192.168.1.10 |
| DNS Server | 192.168.1.20 |
| Web Server | 192.168.1.30 |
| External Server | 10.0.0.10 |
| PC1–PC4 | DHCP |

## Network Services

### DHCP

- Automatically assigns IPv4 configurations to clients.
- DHCP Pool: 192.168.1.100–192.168.1.199
- Default Gateway: 192.168.1.1
- DNS Server: 192.168.1.20

### DNS

- Provides domain name resolution.
- Domain: www.office.local
- IP Address: 192.168.1.30

### HTTP

- Hosts an internal office website.
- Accessible using the configured domain name.

## NOC Troubleshooting Incidents

| Incident ID | Issue | Status |
|---|---|---|
| INC-001 | Incorrect IP Address | Resolved |
| INC-002 | Incorrect Default Gateway | Resolved |
| INC-003 | DNS Failure | Resolved |
| INC-004 | DHCP Failure | Resolved |
| INC-005 | Switch Port Failure | Resolved |

Detailed incident reports are available in the Incident-Reports directory.

## Troubleshooting Commands

### Client Commands

```text
ipconfig /all
ipconfig /release
ipconfig /renew
ping
```

### Cisco IOS Commands

```text
show ip interface brief
show ip route
show interfaces status
show mac address-table
```

## Project Structure

```text
Small-Office-Network-Design/
├── README.md
├── Packet-Tracer/
├── Documentation/
├── Incident-Reports/
└── Screenshots/
```

## Skills Demonstrated

- Network Design and Implementation
- Router and Switch Configuration
- DHCP and DNS Configuration
- IPv4 Addressing
- Network Connectivity Troubleshooting
- Root Cause Analysis
- NOC Incident Documentation

## Project Outcome

Successfully implemented a functional simulated office network and resolved five common network incidents through structured troubleshooting and verification.

## Disclaimer

This project was implemented in Cisco Packet Tracer for educational and network engineering practice.