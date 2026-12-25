# Network Verification Report

## Project: Small Office Network Design

## 1. Objective

The objective of this verification report is to validate
the network connectivity, DHCP configuration, DNS
resolution, router configuration, and web services
of the Small Office Network.

---

## 2. DHCP Verification

### Command Used

ipconfig /all

### Assigned Network Configuration

| Parameter | Actual Value |
|---|---|
| IPv4 Address | 192.168.1.102 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| DNS Server | 192.168.1.20 |

### Verification Results

| Test | Status |
|---|---|
| IP Address Assignment | PASS |
| DHCP Address Pool | PASS |
| Subnet Mask Configuration | PASS |
| Default Gateway Configuration | PASS |
| DNS Server Configuration | PASS |

### Result

The office PC successfully received the expected
network configuration within the configured DHCP
address pool.

---

## 3. Network Connectivity Verification

### Test Method

ICMP ping tests were performed from an office PC.

### Test Results

| Destination | IP Address | Status |
|---|---|---|
| Router (R1) | 192.168.1.1 | PASS |
| DNS/DHCP Server | 192.168.1.20 | PASS |
| Web Server | 192.168.1.30 | PASS |

### Commands Used

ping 192.168.1.1

ping 192.168.1.20

ping 192.168.1.30

### Result

All three destination devices responded successfully
to ICMP echo requests from the office PC.

---

## 4. Router Interface Verification

### Device Details

- Device Name: R1
- Device Model: Cisco 1941

### Interface Configuration

| Interface | IP Address |
|---|---|
| G0/0 | 192.168.1.1 |
| G0/1 | 10.0.0.1 |

### LAN Configuration

| Parameter | Value |
|---|---|
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |

### Verification Results

| Test | Status |
|---|---|
| LAN Interface IP Configuration | PASS |
| Router Gateway Connectivity | PASS |
| G0/1 Interface Configuration | CONFIGURED |

### Result

The router's LAN interface was configured
successfully. The office PC successfully reached
the default gateway through ICMP ping.

---

## 5. Switch Configuration Verification

### Device Details

- Device Name: SW1
- Device Model: Cisco 2960

### Management Configuration

| Parameter | Value |
|---|---|
| Management VLAN | VLAN 1 |
| Management IP | 192.168.1.2 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.1.1 |
| Spanning Tree Mode | PVST |

### Verification Results

| Test | Status |
|---|---|
| Management VLAN Configuration | CONFIGURED |
| Management IP Configuration | CONFIGURED |
| Default Gateway Configuration | CONFIGURED |
| Spanning Tree Configuration | CONFIGURED |
| Management IP Connectivity | NOT TESTED |

### Result

The switch management interface and default
gateway have been configured for the office network.

---

## 6. DNS Verification

### DNS Record Configuration

| Parameter | Value |
|---|---|
| DNS Server IP | 192.168.1.20 |
| DNS Service | ON |
| Domain Name | www.office.local |
| Resolved IP Address | 192.168.1.30 |
| Record Type | A Record |

### Verification Results

| Test | Status |
|---|---|
| DNS Service Configuration | PASS |
| Domain Name Resolution | PASS |
| Domain-Based Website Access | PASS |

### Result

The DNS server successfully resolved
www.office.local to 192.168.1.30, as confirmed
through successful website access.

---

## 7. Web Server Verification

### Web Server Configuration

| Parameter | Value |
|---|---|
| Web Server IP | 192.168.1.30 |
| HTTP Service | ON |
| HTTPS Service | ON |
| Website Domain | www.office.local |

### Tested URLs

- http://www.office.local
- https://www.office.local

### Verification Results

| Test | Status |
|---|---|
| Web Server Connectivity | PASS |
| HTTP Service | PASS |
| HTTPS Service | PASS |
| HTTP Website Accessibility | PASS |
| HTTPS Website Accessibility | PASS |

### Result

Both HTTP and HTTPS websites were accessed
successfully from an office PC using the
configured domain name.

---

## 8. Overall Verification Summary

| Verification Category | Status |
|---|---|
| DHCP Assignment | PASS |
| IP Configuration | PASS |
| Router Connectivity | PASS |
| DNS Server Connectivity | PASS |
| Web Server Connectivity | PASS |
| DNS Resolution | PASS |
| HTTP Access | PASS |
| HTTPS Access | PASS |
| Switch Management Connectivity | NOT TESTED |

---

## 9. Conclusion

The Small Office Network was successfully
configured and tested in Cisco Packet Tracer.

The verified network services, including DHCP,
DNS, HTTP, and HTTPS, are functioning as expected.

The office PC successfully received its network
configuration and established connectivity
with the router and servers.

All performed verification tests passed.

---

## 10. Project Information

- Project Name: Small Office Network Design
- Simulation Tool: Cisco Packet Tracer
- Network Type: Local Area Network (LAN)
- Project Status: Core Services Verified
