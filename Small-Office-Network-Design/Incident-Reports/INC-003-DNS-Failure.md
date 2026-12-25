# INC-003 – DNS Failure

## Incident Details

- **Incident ID:** INC-003
- **Category:** DNS Name Resolution
- **Affected Device:** PC1
- **Status:** Resolved

## Problem Description

PC1 could reach the web server using its IP address but could not resolve the website domain name.

## Symptoms

- Web server IP ping succeeded.
- Domain name ping failed.
- DNS resolution error occurred.

## Troubleshooting Steps

1. Verified the client IP configuration.
2. Confirmed the configured DNS server address.
3. Tested connectivity to the web server.
4. Tested domain name resolution.
5. Checked the DNS service status.

## Root Cause

The DNS service was disabled on DNS-SERVER.

## Resolution

Enabled the DNS service and verified the existing A record.

- **Domain:** www.office.local
- **IP address:** 192.168.1.30

## Verification

- Domain name ping: Passed
- Internal website loading: Passed

## Final Status

Resolved and closed.