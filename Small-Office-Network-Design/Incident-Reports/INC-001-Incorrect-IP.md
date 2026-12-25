# INC-001 – Incorrect IP Address

## Incident Details

- **Incident ID:** INC-001
- **Category:** Network Connectivity
- **Affected Device:** PC1
- **Status:** Resolved

## Problem Description

PC1 was unable to communicate with the router, DHCP server, DNS server and web server.

## Symptoms

- Ping requests failed.
- Local network resources were unreachable.
- Incorrect IPv4 configuration was observed.

## Troubleshooting Steps

1. Checked the IP configuration using `ipconfig /all`.
2. Identified that PC1 had an incorrect static IP address.
3. Tested connectivity using the `ping` command.
4. Compared the assigned IP address with the office network subnet.

## Root Cause

PC1 was configured with the IP address `192.168.2.100/24`, which did not belong to the office network `192.168.1.0/24`.

## Resolution

Changed the IP configuration from Static to DHCP.

## Verification

- Valid IP address assigned: `192.168.1.103`
- Default gateway: `192.168.1.1`
- DNS server: `192.168.1.20`
- Router connectivity: Passed
- DHCP server connectivity: Passed
- DNS server connectivity: Passed
- Web server connectivity: Passed

## Final Status

Resolved and closed.