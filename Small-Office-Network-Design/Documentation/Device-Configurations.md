# Device Configurations

## Project: Small Office Network Design

## 1. Network Overview

This document describes the device configurations
used in the Small Office Network Design project
implemented using Cisco Packet Tracer.

## 2. Router Configuration (R1)

### Device Information

- Device Name: R1
- Device Model: Cisco 1941
- Device Type: Router

### Interface Configuration

| Interface | IP Address | Subnet Mask |
|---|---|---|
| G0/0 | 192.168.1.1 | 255.255.255.0 |
| G0/1 | 10.0.0.1 | Not documented |

### Configuration Commands

```cisco
enable
configure terminal
hostname R1

interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit

end
```

### Verification Commands

```cisco
show running-config
show ip interface brief
show ip route
```

### Purpose

R1 acts as the default gateway for the office
network and provides routing between connected
networks.

---

## 3. Switch Configuration (SW1)

### Device Information

- Device Name: SW1
- Device Model: Cisco 2960
- Device Type: Layer 2 Switch

### Management Configuration

| Parameter | Value |
|---|---|
| Management VLAN | VLAN 1 |
| Management IP | 192.168.1.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| Spanning Tree Mode | PVST |

### Configuration Commands

```cisco
enable
configure terminal
hostname SW1

interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit

ip default-gateway 192.168.1.1
end
```

### Verification Commands

```cisco
show running-config
show ip interface brief
show vlan brief
show mac address-table
show spanning-tree
```

### Purpose

SW1 provides Layer 2 connectivity between
devices within the office LAN.

---

## 4. DHCP Server Configuration

### Device Information

- Device Type: Server
- Service: DHCP

### DHCP Service Settings

| Parameter | Value |
|---|---|
| DHCP Service | ON |
| Server IP | 192.168.1.20 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 192.168.1.20 |
| Starting IP Address | 192.168.1.100 |
| Subnet Mask | 255.255.255.0 |
| Maximum Users | 100 |

### Configuration Method

Server → Services → DHCP

### Purpose

The DHCP service automatically assigns IP
addresses and network parameters to client
devices within the office network.

---

## 5. DNS Server Configuration

### Device Information

- Device Type: Server
- Service: DNS

### DNS Service Settings

| Parameter | Value |
|---|---|
| DNS Server IP | 192.168.1.20 |
| DNS Service | ON |
| Domain Name | www.office.local |
| Resolved IP Address | 192.168.1.30 |
| Record Type | A Record |

### Configuration Method

Server → Services → DNS

### Purpose

The DNS server resolves the domain name
www.office.local to the internal web
server IP address 192.168.1.30.

---

## 6. Web Server Configuration

### Device Information

- Device Type: Server
- Service: HTTP and HTTPS

### Web Server Settings

| Parameter | Value |
|---|---|
| IP Address | 192.168.1.30 |
| HTTP Service | ON |
| HTTPS Service | ON |
| Website Domain | www.office.local |

### Configuration Method

Server → Services → HTTP

### Website URLs

- http://www.office.local
- https://www.office.local

### Purpose

The web server provides internal website
access to office network users through
HTTP and HTTPS.

---

## 7. Client PC Configuration

### Configuration Method

- IP Configuration: DHCP
- Address Assignment: Automatic

### Verified Client Configuration

| Parameter | Value |
|---|---|
| IPv4 Address | 192.168.1.102 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 192.168.1.20 |

### Verification Commands

```cmd
ipconfig /all
ping 192.168.1.1
ping 192.168.1.20
ping 192.168.1.30
```

### Purpose

Client PCs obtain network configuration
automatically through the DHCP service
and access internal network resources.

---

## 8. IP Addressing Table

| Device | IP Address |
|---|---|
| Router R1 (G0/0) | 192.168.1.1 |
| Router R1 (G0/1) | 10.0.0.1 |
| Switch SW1 | 192.168.1.2 |
| DNS/DHCP Server | 192.168.1.20 |
| Web Server | 192.168.1.30 |
| DHCP Client | 192.168.1.102 |

---

## 9. Network Services Summary

| Service | Device | Status |
|---|---|---|
| DHCP | DNS/DHCP Server | Enabled |
| DNS | DNS/DHCP Server | Enabled |
| HTTP | Web Server | Enabled |
| HTTPS | Web Server | Enabled |
| Routing | R1 | Configured |
| Switching | SW1 | Configured |

---

## 10. Conclusion

The Small Office Network was configured
using Cisco Packet Tracer.

The network provides centralized DHCP
address assignment, DNS resolution,
internal web services and LAN connectivity.

Core services were successfully verified
as documented in the Verification Report.
