# INC-004 – DHCP Failure

## Incident Details

- **Incident ID:** INC-004
- **Category:** IP Address Allocation
- **Affected Device:** PC1
- **Status:** Resolved

## Problem Description

PC1 was unable to obtain a valid IP address automatically.

## Symptoms

- DHCP renewal failed.
- APIPA address `169.254.138.165` was assigned.
- No valid default gateway was assigned.

## Troubleshooting Steps

1. Released the existing IP configuration.
2. Attempted to renew the DHCP lease.
3. Checked the configuration using `ipconfig /all`.
4. Identified the APIPA address.
5. Checked the DHCP service status.

## Root Cause

The DHCP service was disabled on DHCP-SERVER.

## Resolution

Enabled the DHCP service and renewed the client IP lease.

## Verification

- IPv4 address: 192.168.1.103
- Default gateway: 192.168.1.1
- DNS server: 192.168.1.20
- DHCP server: 192.168.1.10
- Connectivity tests: Passed

## Final Status

Resolved and closed.