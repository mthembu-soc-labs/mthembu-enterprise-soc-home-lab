# Wazuh Manager Connectivity Validation

## 1. Overview

This phase validates network connectivity between the enterprise lab endpoints and the central Wazuh SIEM manager.

The Wazuh manager is hosted on an Ubuntu Server virtual machine named `ubuntu-wazuh-414`.

## 2. Lab Infrastructure

| System | IP Address | Role |
|---|---|---|
| WAZUH01 | 192.168.0.31 | Ubuntu Wazuh Manager |
| Windows 10 Host | 192.168.0.32 | Physical endpoint |
| Windows 11 Host | 192.168.0.27 | Physical endpoint |
| DC01 | 192.168.234.128 | Windows Server 2022 Domain Controller |
| CLIENT01 | 192.168.234.130 | Windows 10 Domain Client |

## 3. Wazuh Manager Service

The Wazuh manager service was checked on Ubuntu Server.

**Result:** The service was confirmed active and running.

## 4. Network Connectivity Tests

ICMP connectivity to WAZUH01 was successfully tested from:

- Windows 10 host
- Windows 11 host
- DC01
- CLIENT01

All four endpoints successfully reached the Wazuh manager.

## 5. Wazuh Communication Ports

The following TCP ports were tested:

| Port | Purpose |
|---|---|
| TCP 1514 | Wazuh agent communication |
| TCP 1515 | Wazuh agent enrollment |

Both ports returned successful connectivity tests from the Windows hosts, DC01 and CLIENT01.

## 6. SSH Administration

SSH access to the Ubuntu Wazuh server was enabled and verified.

This allowed administration of the Ubuntu Server through Windows PowerShell without requiring direct interaction with the VM console.

## 7. Outcome

Network connectivity between the lab endpoints and WAZUH01 was successfully validated.

The environment was ready for Wazuh agent registration and event-ingestion verification.

**Note:** Connectivity testing does not confirm that a Wazuh agent is installed or reporting on every endpoint. Agent deployment and event ingestion are documented separately.
