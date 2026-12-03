# Windows Server & Active Directory

**Project:** Enterprise SOC Home Lab  
**Domain:** `lab.test`  
**Domain Controller:** DC01  
**Client:** CLIENT01  
**Status:** Active Development

## Overview

This section documents the implementation and administration of a Windows Server 2022 Active Directory environment.

The objective is to simulate an enterprise Windows domain environment and develop practical skills in identity management, authentication, access control, Group Policy, DNS, DHCP and endpoint administration.

## Lab Environment

| Machine | Operating System | Role | IP Address |
|---|---|---|---|
| DC01 | Windows Server 2022 | Domain Controller, DNS, DHCP | `192.168.234.128` |
| CLIENT01 | Windows 10 Pro | Domain-joined workstation | `192.168.234.129` |

**Domain:** `lab.test`  
**NetBIOS:** `LAB`  
**Subnet:** `192.168.234.0/24`

## Documentation Index

| No. | Documentation | Description |
|---|---|---|
| 01 | Domain Controller Configuration | Windows Server and AD DS installation |
| 02 | Organizational Units | OU creation and management |
| 03 | Domain Users and Groups | User accounts and security groups |
| 04 | File Sharing and Permissions | SMB shares and NTFS permissions |
| 05 | Group Policy Configuration | User and computer policies |
| 06 | Domain Join and Authentication | Domain joining and sign-in verification |
| 07 | DNS Configuration and Verification | Internal and external DNS testing |
| 08 | DHCP Server Configuration | DHCP scopes, exclusions, options and leases |

## Evidence

Screenshots and supporting evidence are maintained in the `evidence/` directory.

- Domain Controller configuration
- Users and security groups
- File-sharing permissions
- Group Policy verification
- DNS verification
- DHCP configuration and testing

## Learning Objectives

- Understand Active Directory Domain Services.
- Manage domain users, groups and organizational units.
- Implement role-based access control.
- Configure and troubleshoot Group Policy.
- Configure DNS and DHCP services.
- Investigate authentication and access-related events.
- Develop practical Windows enterprise administration skills.

## Project Status

This environment is under continuous development. Each implementation is documented with configuration steps, commands, expected results, actual results, troubleshooting and verification evidence.
