# Wazuh Agent Deployment and Registration

## 1. Overview

Wazuh agents were configured to communicate with the central Wazuh manager hosted on Ubuntu Server.

**Wazuh Manager:** `ubuntu-wazuh-414`  
**Manager IP:** `192.168.0.31`  
**Wazuh Version:** `4.14.9`

## 2. Registered Agents

The following endpoint agents were registered with the Wazuh manager.

| Agent ID | Agent Name | Endpoint | Status |
|---|---|---|---|
| 001 | WINDOWS-11-LAB | Windows 11 | Active |
| 002 | KALI01 | Kali Linux | Active |

## 3. Agent Configuration

During troubleshooting, both agents were found to be configured with an incorrect Wazuh manager IP address.

The manager address was corrected to:

`192.168.0.31`

Configuration files:

**Windows 11**

`C:\Program Files (x86)\ossec-agent\ossec.conf`

**Kali Linux**

`/var/ossec/etc/ossec.conf`

After correcting the manager address, both Wazuh agent services were restarted.

## 4. Agent Verification

The Wazuh manager was used to verify agent registration and connectivity.

The agent list confirmed:

- Agent 001 — WINDOWS-11-LAB — Active
- Agent 002 — KALI01 — Active

The Windows 11 agent information also confirmed the operating system and Wazuh client version.

## 5. Important Notes

DC01 and CLIENT01 successfully passed network connectivity and Wazuh port tests. However, Wazuh agent installation and registration on these two machines have not yet been verified.

## 6. Outcome

Both Windows 11 and Kali Linux agents successfully connected to the central Wazuh manager.

The environment was ready for event-ingestion and security-alert validation.
