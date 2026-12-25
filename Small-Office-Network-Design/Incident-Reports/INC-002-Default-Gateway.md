# INC-002 – Incorrect Default Gateway

## Incident Details

- **Incident ID:** INC-002
- **Category:** Network Connectivity
- **Affected Device:** PC1
- **Status:** Resolved

## Problem Description

PC1 could communicate with local network devices but could not reach the external server.

## Symptoms

- Local network connectivity was successful.
- External server ping failed.
- Incorrect default gateway was configured.

## Troubleshooting Steps

1. Checked the IP configuration using `ipconfig`.
2. Verified connectivity with local network devices.
3. Tested connectivity to the external server.
4. Identified the incorrect default gateway.

## Root Cause

The default gateway was incorrectly configured as `192.168.1.254` instead of `192.168.1.1`.

## Resolution

Corrected the default gateway to `192.168.1.1`.

## Verification

- Local network connectivity: Passed
- External server connectivity: Passed
- External server IP: `10.0.0.10`

## Final Status

Resolved and closed.