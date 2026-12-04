# Network Connectivity Troubleshooting – Avast Trusted Networks

**Date:** 04 December 2026  
**Category:** Network Infrastructure / Endpoint Security  
**Status:** Resolved

## 1. Problem Description

Two laptops connected to the same local Wi-Fi network could not communicate with each other using ICMP (ping).

Both laptops were connected to the same network and had working internet connectivity. However, attempts to ping each other failed.

## 2. Initial Firewall Status

During the initial investigation, all Windows Defender Firewall profiles were enabled:

- Domain
- Private
- Public

Despite the firewall profiles being enabled, communication between the laptops was unsuccessful.

## 3. Troubleshooting Process

To identify whether a security application was blocking network communication, I performed the following controlled tests:

**Test 1 – Disable security protections**

Temporarily disabled Windows security/firewall protections and Avast Antivirus.

**Result:** Ping communication started working.

**Test 2 – Re-enable Windows Defender Firewall**

Re-enabled Windows Defender Firewall while keeping Avast disabled.

**Result:** Ping communication continued working.

**Test 3 – Re-enable Avast Antivirus**

Re-enabled Avast Antivirus.

**Result:** Ping communication stopped again.

This isolated Avast as the likely source of the connectivity restriction.

## 4. Root Cause Identification

Investigated Avast's network settings and inspected the trusted networks configuration.

**Finding:** My home Wi-Fi network was listed under:

`I don't trust this network`

This classification was restricting communication between devices on the local network.

## 5. Resolution

Moved the home Wi-Fi network from the untrusted networks list to the trusted networks list in Avast.

After changing the classification, tested connectivity again.

**Result:** Successful ping communication was restored while both Windows Defender Firewall and Avast Antivirus were enabled.

## 6. Final Outcome

<badge color="success">Resolved</badge>

The connectivity issue was traced to Avast's network-trust classification.

The investigation demonstrated that third-party endpoint security software can restrict local network communication even when Windows Defender Firewall is configured and enabled.

## 7. Key Lessons Learned

- Check third-party antivirus network protection when investigating local connectivity issues.
- Test security controls individually rather than disabling everything permanently.
- Network trust classifications can affect communication between devices on the same LAN.
- Always restore security protections after troubleshooting.
- Verify connectivity after applying a configuration change.

**Investigation conclusion:** Local network communication was restored by adding the home network to Avast's trusted networks.
