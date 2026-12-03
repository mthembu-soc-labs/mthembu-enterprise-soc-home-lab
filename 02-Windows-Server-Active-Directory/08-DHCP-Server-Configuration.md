
# DHCP Server Configuration

**Status:** Configured and verified  
**DHCP Server:** DC01  
**Domain:** lab.test  
**Last Updated:** 2026-12-03

## 1. Objective

Install and configure the Windows Server DHCP role on DC01.

The objective was to allow domain clients to automatically obtain:

- IPv4 addresses.
- Subnet masks.
- Default gateway.
- DNS server addresses.
- DNS domain suffix.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| DHCP Server | DC01 |
| Operating System | Windows Server 2022 |
| Domain | lab.test |
| Network | 192.168.234.0/24 |
| DC01 Static IP | 192.168.234.128 |
| VMware Network | VMnet8 NAT |
| DHCP Client | CLIENT01 |

## 3. DHCP Server Authorization

The DHCP server was authorized in Active Directory.

Verification command:

```powershell
Get-DhcpServerInDC
```

Observed result:

```text
IPAddress         DnsName
192.168.234.128   dc01.lab.test
```

This confirmed that DC01 was registered as an authorized DHCP server.

## 4. DHCP IPv4 Scope

An IPv4 scope was created for the lab network.

| Setting | Value |
|---|---|
| Scope ID | 192.168.234.0 |
| Subnet Mask | 255.255.255.0 |
| Network | 192.168.234.0/24 |
| Scope State | Active |

The scope was initially left inactive while configuration was being completed.

### Verify DHCP Scope

```powershell
Get-DhcpServerv4Scope |
Format-List ScopeId,StartRange,EndRange,SubnetMask,State
```

## 5. Configure DHCP Scope Options

The following options were configured.

### Default Gateway

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.234.0 -Router 192.168.234.2
```

This provides clients with the VMware NAT gateway.

### DNS Server

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.234.0 -DnsServer 192.168.234.128
```

This directs domain clients to DC01 for DNS resolution.

### DNS Domain Suffix

```powershell
Set-DhcpServerv4OptionValue -ScopeId 192.168.234.0 -DnsDomain lab.test
```

This provides clients with the Active Directory DNS domain suffix.

### Verify DHCP Options

```powershell
Get-DhcpServerv4OptionValue -ScopeId 192.168.234.0
```

Configured options:

| Option | Description | Value |
|---|---|---|
| 51 | Lease duration | 691200 seconds |
| 3 | Router | 192.168.234.2 |
| 15 | DNS domain name | lab.test |
| 6 | DNS server | 192.168.234.128 |

The DHCP lease duration is 691200 seconds, equivalent to 8 days.

## 6. VMware DHCP Configuration

VMware Workstation was configured to avoid competing DHCP servers on the NAT network.

Under Virtual Network Editor:

1. Selected VMnet8.
2. Located the NAT network configuration.
3. Disabled VMware's local DHCP service for VMnet8.
4. Applied the network configuration.

DC01 was intended to act as the DHCP server for the lab network.

## 7. Activate the DHCP Scope

Command:

```powershell
Set-DhcpServerv4Scope -ScopeId 192.168.234.0 -State Active
```

The scope was activated to allow DHCP clients to request addresses.

## 8. Configure CLIENT01 for Automatic DHCP

On CLIENT01:

1. Opened Network Connections.
2. Opened the Ethernet adapter properties.
3. Selected Internet Protocol Version 4 (TCP/IPv4).
4. Selected Obtain an IP address automatically.
5. Selected Obtain DNS server address automatically.
6. Applied the changes.

The following commands were then used:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

### Explanation

- `ipconfig /release` releases the existing DHCP lease.
- `ipconfig /renew` requests a new DHCP lease.
- `ipconfig /all` displays the network configuration, including DHCP and DNS information.

## 9. CLIENT01 DHCP Verification

CLIENT01 successfully obtained a DHCP lease from DC01.

Observed configuration:

| Setting | Result |
|---|---|
| Hostname | CLIENT01 |
| Primary DNS Suffix | lab.test |
| DHCP Enabled | Yes |
| IPv4 Address | 192.168.234.130 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.234.2 |
| DHCP Server | 192.168.234.128 |
| DNS Server | 192.168.234.128 |
| Lease Duration | 8 days |

Lease information:

| Event | Date and Time |
|---|---|
| Lease Obtained | 2026-12-03 10:18:46 |
| Lease Expires | 2026-12-11 10:18:46 |

## 10. Verify Active DHCP Leases on DC01

Command:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.234.0
```

Observed CLIENT01 lease:

| IP Address | Hostname | State |
|---|---|---|
| 192.168.234.130 | CLIENT01.lab.test | Active |

A second active lease was also observed:

```text
192.168.234.131
00-50-56-c0-00-08
```

This MAC address has a VMware prefix and may correspond to the host's VMnet8 virtual adapter.

## 11. Network Connectivity Verification

A connectivity test was performed from CLIENT01 to DC01.

The ping test succeeded with zero packet loss.

This confirmed that CLIENT01 could communicate with the DHCP and DNS server over the lab network.

## 12. DHCP Verification Summary

| Test | Result |
|---|---|
| DHCP Server role installed | Passed |
| DHCP server authorized in AD | Passed |
| IPv4 scope created | Passed |
| Scope activated | Passed |
| Router option configured | Passed |
| DNS option configured | Passed |
| DNS suffix configured | Passed |
| VMware DHCP conflict addressed | Passed |
| CLIENT01 configured for automatic DHCP | Passed |
| CLIENT01 received an IP address | Passed |
| DC01 lease table verified | Passed |
| CLIENT01 to DC01 connectivity | Passed |

## 13. Lessons Learned

- DHCP automates IP address assignment.
- DHCP scopes define the network from which addresses are allocated.
- DHCP options distribute gateway and DNS information.
- Domain DHCP servers must be authorized in Active Directory.
- Multiple DHCP servers on the same network can cause unexpected leases and configuration conflicts.
- DHCP lease information can be inspected directly from Windows Server PowerShell.

## 14. Evidence

See:

`evidence/dhcp/`

Screenshots should demonstrate:

- DHCP Server role installation.
- DHCP server authorization.
- IPv4 scope configuration.
- Scope activation.
- DHCP scope options.
- VMware VMnet8 DHCP configuration.
- CLIENT01 automatic IPv4 configuration.
- CLIENT01 DHCP lease.
- DC01 active lease table.
- Successful ping from CLIENT01 to DC01.
