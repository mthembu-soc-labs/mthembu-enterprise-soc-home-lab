# DC01 and CLIENT01 – Final Network Validation

## 1. Overview

This document records the final network validation performed on the Active Directory lab environment.

The objective was to confirm that CLIENT01 receives its network configuration from DC01, uses DC01 for DNS, resolves domain records correctly, and can communicate with the domain controller.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Domain | `lab.test` |
| Domain Controller | DC01 |
| Domain Controller IP | `192.168.234.128` |
| Client Workstation | CLIENT01 |
| Client IP | `192.168.234.130` |
| Subnet | `192.168.234.0/24` |
| Default Gateway | `192.168.234.2` |
| DHCP Server | `192.168.234.128` |
| DNS Server | `192.168.234.128` |
| Virtual Network | VMware NAT (VMnet8) |

## 3. DHCP Configuration Verification

CLIENT01 was checked to confirm that it received its network configuration from the DHCP service running on DC01.

Verified configuration:

- IPv4 address: `192.168.234.130`
- Default gateway: `192.168.234.2`
- DHCP server: `192.168.234.128`
- DNS server: `192.168.234.128`

**Result:** PASS

CLIENT01 successfully received its network configuration from the domain controller.

## 4. DNS Forward Lookup Verification

The following command was executed on CLIENT01:

```powershell
Resolve-DnsName dc01.lab.test
```

Expected result:

- DNS name: `dc01.lab.test`
- Resolved IPv4 address: `192.168.234.128`

**Result:** PASS

CLIENT01 successfully resolved the DC01 hostname to its correct IPv4 address.

## 5. DNS Reverse Lookup Verification

The following command was executed on CLIENT01:

```powershell
Resolve-DnsName 192.168.234.128
```

Expected result:

- IP address: `192.168.234.128`
- Resolved hostname: `dc01.lab.test`

**Result:** PASS

Reverse DNS resolution successfully returned the domain controller hostname.

## 6. Domain Controller Connectivity Test

The following command was executed on CLIENT01:

```powershell
Test-Connection DC01 -Count 2
```

Expected result:

- Two successful replies.
- Destination: `192.168.234.128`.
- No packet loss.

**Result:** PASS

CLIENT01 successfully communicated with DC01 over the lab network.

## 7. Final Validation Summary

| Validation | Result |
|---|---|
| DHCP configuration | PASS |
| Correct client IP address | PASS |
| Correct default gateway | PASS |
| Correct DHCP server | PASS |
| Correct DNS server | PASS |
| DNS forward lookup | PASS |
| DNS reverse lookup | PASS |
| DC01 connectivity | PASS |

## 8. Conclusion

The final network validation checks were successful.

CLIENT01 receives its IP configuration from DC01, uses DC01 as its DNS server, resolves the domain controller's hostname and IP address in both directions, and successfully communicates with the domain controller.

These results confirm that the core network services required for the Active Directory lab are functioning as expected.

## 9. Evidence and Screenshots

Suggested screenshot location:

`08-Screenshots/Active-Directory/Final-Validation/`

Recommended evidence:

1. `01-CLIENT01-IP-Configuration.png`
2. `02-DNS-Forward-Lookup.png`
3. `03-DNS-Reverse-Lookup.png`
4. `04-CLIENT01-DC01-Connectivity.png`

