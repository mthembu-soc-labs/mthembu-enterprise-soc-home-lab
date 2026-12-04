
# Network Connectivity Troubleshooting – DC01 and CLIENT01

**Project:** Enterprise SOC Home Lab  
**Date:** 29 November 2026  
**Status:** Resolved  
**Environment:** VMware Workstation Pro 17  
**Network Mode:** NAT

---

## 1. Incident Overview

During network infrastructure testing, connectivity between the Windows host, DC01 (Windows Server 2022), and CLIENT01 (Windows 10 Pro) was unsuccessful.

Ping requests to CLIENT01 and DC01 returned request timeouts.

Initial investigation confirmed that all machines were connected to the same VMware NAT network and had valid IPv4 configurations.

### Problem Identified

Windows Defender Firewall had disabled inbound ICMPv4 Echo Request rules on both DC01 and CLIENT01.

This prevented the machines from responding to incoming IPv4 ping requests.

---

## 2. Network Configuration

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| Windows Host (VMnet8) | 192.168.234.1 | 255.255.255.0 |
| DC01 | 192.168.234.128 | 255.255.255.0 |
| CLIENT01 | 192.168.234.129 | 255.255.255.0 |
| VMware NAT Gateway | 192.168.234.2 | 255.255.255.0 |

**Network:** 192.168.234.0/24

**DHCP Server:** 192.168.234.254

---

## 3. Troubleshooting and Investigation

### 3.1 Verify IP Configuration

Command:

```cmd
ipconfig /all
```

Purpose:

Displays detailed network adapter configuration, including:

- IPv4 address
- Subnet mask
- Default gateway
- DNS servers
- DHCP configuration
- Physical MAC address

Result:

CLIENT01 successfully obtained an IPv4 address through VMware DHCP.

Assigned address: `192.168.234.129`

### 3.2 Test Network Connectivity

Command:

```cmd
ping 192.168.234.129
```

Purpose:

Tests ICMP connectivity to CLIENT01.

Initial result:

`Request timed out`

This indicated that ICMP responses were not being received.

### 3.3 Inspect ARP Table

Command:

```cmd
arp -a
```

Purpose:

Displays the local ARP cache, which maps IPv4 addresses to physical MAC addresses.

Relevant result:

```text
192.168.234.129    00-0c-29-51-4f-fc    dynamic
```

Finding:

DC01 successfully resolved CLIENT01's IP address to its MAC address.

This confirmed that local ARP resolution was functioning.

### 3.4 Inspect Windows Firewall Rules

Command (PowerShell):

```powershell
Get-NetFirewallRule -DisplayGroup "File and Printer Sharing" |
Where-Object {$_.DisplayName -like "*Echo Request*"} |
Format-Table DisplayName, Enabled, Profile, Direction, Action
```

Purpose:

Identifies firewall rules responsible for handling ICMP Echo Requests.

Finding:

The inbound ICMPv4 Echo Request rules were disabled on CLIENT01.

A separate investigation confirmed that the corresponding inbound rule was also disabled on DC01.

---

## 4. Root Cause

The investigation identified disabled inbound ICMPv4 Echo Request firewall rules on both virtual machines.

| Machine | Firewall Rule | Initial State |
|---|---|---|
| CLIENT01 | ICMPv4 Echo Request - Inbound | Disabled |
| DC01 | ICMPv4 Echo Request - Inbound | Disabled |

The firewall was blocking incoming ping requests.

The VMware NAT network and IP address assignments were functioning correctly.

---

## 5. Corrective Actions

### 5.1 Enable ICMPv4 Inbound on CLIENT01

Command:

```powershell
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```

Explanation:

- `Enable-NetFirewallRule`: Enables an existing Windows Firewall rule.
- `-DisplayName`: Specifies the firewall rule.
- `ICMPv4-In`: Identifies the inbound IPv4 Echo Request rule.

### 5.2 Enable ICMPv4 Inbound on DC01

The same command was executed on DC01:

```powershell
Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"
```

This allowed DC01 to respond to incoming IPv4 ping requests.

### 5.3 Verify Firewall Configuration

Command:

```powershell
Get-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)" |
Format-Table DisplayName, Enabled, Profile
```

Result:

The inbound ICMPv4 rules were successfully enabled.

Windows Defender Firewall remained enabled.

---

## 6. Connectivity Validation

After applying the firewall corrections, connectivity was tested in all three directions.

| Source | Destination | Result |
|---|---|---|
| Windows Host | CLIENT01 | PASS |
| DC01 | CLIENT01 | PASS |
| CLIENT01 | DC01 | PASS |

**Final Result:** All tested ping connections succeeded with 0% packet loss.

---

## 7. Technical Concepts Demonstrated

This troubleshooting exercise demonstrated practical knowledge of:

1. **DHCP:** Automatic IP address assignment.
2. **VMware NAT:** Virtual machine network connectivity.
3. **ARP:** IPv4-to-MAC address resolution.
4. **ICMP:** Network connectivity testing.
5. **Windows Defender Firewall:** Inbound traffic filtering and rule management.
6. **PowerShell:** Windows firewall administration.
7. **Network Troubleshooting:** Identifying, isolating and resolving connectivity issues.

---

## 8. Security Considerations

- Windows Defender Firewall was not disabled.
- Only the required inbound ICMPv4 Echo Request rule was enabled.
- Firewall rules should be restricted to appropriate network profiles and trusted lab networks where possible.
- Successful ping tests do not independently confirm DNS or Active Directory functionality.

---

## 9. Final Outcome

**Status: RESOLVED**

Basic network connectivity between the Windows host, DC01 and CLIENT01 was successfully restored.

The issue was caused by disabled inbound ICMPv4 firewall rules on both virtual machines.

The corrective action restored bidirectional connectivity between DC01 and CLIENT01 and allowed the Windows host to ping CLIENT01.

---

## 10. Next Steps

The next network infrastructure tasks are:

- [ ] Verify DC01 static IP configuration.
- [ ] Configure CLIENT01 to use DC01 as its DNS server.
- [ ] Verify DNS resolution.
- [ ] Verify Active Directory domain configuration.
- [ ] Join CLIENT01 to the domain.
- [ ] Verify domain authentication.
- [ ] Capture screenshots and document the results.


