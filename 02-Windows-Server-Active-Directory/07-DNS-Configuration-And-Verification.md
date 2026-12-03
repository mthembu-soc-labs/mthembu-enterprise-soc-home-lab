
# DNS Configuration and Verification

**Status:** Configured and verified  
**Server:** DC01  
**Domain:** lab.test  
**Last Updated:** 2026-12-03

## 1. Objective

Configure and verify DNS services on the Windows Server 2022 domain controller.

The objectives were to:

- Configure and verify forward DNS resolution.
- Create an IPv4 reverse lookup zone.
- Configure a PTR record for DC01.
- Verify forward and reverse DNS resolution.
- Troubleshoot DNS lookup failures.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| DNS Server | DC01 |
| Operating System | Windows Server 2022 |
| Domain | lab.test |
| DC01 IPv4 | 192.168.234.128 |
| Network | 192.168.234.0/24 |
| DNS Role | Installed on DC01 |

## 3. Forward Lookup Zones

The following DNS zones were present:

| Zone | Type | AD Integrated |
|---|---|---|
| lab.test | Primary | Yes |
| _msdcs.lab.test | Primary | Yes |

These zones support domain name resolution and Active Directory service discovery.

### Verify DNS Zones

Command:

```powershell
Get-DnsServerZone | Format-Table ZoneName,ZoneType,IsDsIntegrated
```

Expected result includes:

```text
_msdcs.lab.test
lab.test
```

Both are Primary and AD-integrated.

## 4. DNS Listening Configuration

Verified the IP addresses on which the DNS service listens.

Command:

```powershell
Get-DnsServerSetting -All | Select-Object -ExpandProperty ListeningIpAddress
```

Observed output:

```text
fe80::a1ba:5a6a:482e:945e
192.168.234.128
```

DC01 was listening on its IPv4 address and an IPv6 link-local address.

## 5. Forward DNS Verification

Tested whether DC01 could resolve its own domain hostname.

Command:

```powershell
Resolve-DnsName dc01.lab.test -Server 127.0.0.1
```

Observed result:

```text
DC01.lab.test    AAAA    fe80::a1ba:5a6a:482e:945e
DC01.lab.test    A       192.168.234.128
```

The A record successfully resolved DC01 to its IPv4 address.

## 6. DNS Troubleshooting

### Problem Identified

Initial DNS testing using nslookup produced a timeout and displayed:

```text
Server:  UnKnown
Address: 192.168.234.128
```

The hostname lookup eventually returned the correct IPv4 address, but reverse DNS resolution was not working correctly.

The reverse lookup zones did not include a zone for the lab's IPv4 subnet.

### Solution: Create a Reverse Lookup Zone

Created an IPv4 reverse lookup zone for the 192.168.234.0/24 network.

Command:

```powershell
Add-DnsServerPrimaryZone -NetworkId "192.168.234.0/24" -ReplicationScope Domain
```

This created:

```text
234.168.192.in-addr.arpa
```

### Verify the Reverse Lookup Zone

```powershell
Get-DnsServerZone | Format-Table ZoneName,ZoneType,IsDsIntegrated
```

Observed result included:

```text
234.168.192.in-addr.arpa    Primary    True
```

The reverse lookup zone was successfully created as an AD-integrated primary zone.

## 7. Create DC01 PTR Record

A PTR record was created to map DC01's IPv4 address back to its hostname.

Command:

```powershell
Add-DnsServerResourceRecordPtr `
-Name "128" `
-ZoneName "234.168.192.in-addr.arpa" `
-PtrDomainName "dc01.lab.test"
```

This established the reverse DNS mapping:

```text
192.168.234.128 → dc01.lab.test
```

## 8. Reverse DNS Verification

Command:

```powershell
Resolve-DnsName 128.234.168.192.in-addr.arpa -Type PTR -Server 127.0.0.1
```

Observed result:

```text
128.234.168.192.in-addr.arpa
PTR
dc01.lab.test
```

The PTR record successfully returned DC01's hostname.

### Additional nslookup Verification

Command:

```powershell
nslookup 192.168.234.128 127.0.0.1
```

Observed result:

```text
Server:  localhost
Address: 127.0.0.1

Name:    dc01.lab.test
Address: 192.168.234.128
```

This confirmed that reverse DNS resolution was working through the local DNS server.

## 9. DNS Verification Summary

| Test | Result |
|---|---|
| Forward lookup zone lab.test | Passed |
| Forward lookup zone _msdcs.lab.test | Passed |
| DNS listening on DC01 IPv4 | Passed |
| Forward lookup of dc01.lab.test | Passed |
| Reverse lookup zone creation | Passed |
| PTR record creation | Passed |
| Reverse DNS using Resolve-DnsName | Passed |
| Reverse DNS using nslookup on DC01 | Passed |
| Reverse DNS from CLIENT01 | Pending final verification |

## 10. Lessons Learned

- DNS supports both forward and reverse name resolution.
- Forward lookup zones resolve hostnames to IP addresses.
- Reverse lookup zones resolve IP addresses to hostnames.
- PTR records are required for reverse DNS resolution.
- Active Directory-integrated DNS zones can replicate through Active Directory.
- DNS troubleshooting should include both forward and reverse lookup tests.

## 11. Evidence

See the screenshots stored in:

`evidence/dns/`

Screenshots should demonstrate:

- Existing forward lookup zones.
- DNS listening addresses.
- Forward DNS resolution.
- Creation of the reverse lookup zone.
- Reverse lookup zone verification.
- PTR record creation.
- Successful reverse DNS verification.
