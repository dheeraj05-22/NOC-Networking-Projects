# INC-005 – Switch Port Failure

## Incident Details

- **Incident ID:** INC-005
- **Category:** Switch Port Connectivity
- **Affected Device:** PC1
- **Status:** Resolved

## Problem Description

PC1 lost network connectivity due to a disabled switch port.

## Symptoms

- Gateway ping failed.
- Web server ping failed.
- Switch port status was disabled.

## Troubleshooting Steps

1. Checked the client IP configuration.
2. Tested gateway and web server connectivity.
3. Checked switch interface status.
4. Identified FastEthernet0/1 as administratively down.

## Root Cause

Switch interface FastEthernet0/1 was administratively shut down.

## Resolution

Enabled the interface using the following commands:

```cisco
configure terminal
interface fa0/1
no shutdown
end
```

## Verification

- Switch port connectivity: Restored
- Gateway ping: Passed
- Web server ping: Passed
- Domain name ping: Passed

## Final Status

Resolved and closed.