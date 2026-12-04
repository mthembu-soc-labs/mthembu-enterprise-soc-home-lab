# Wazuh Event Ingestion and Security Detection

## 1. Overview

This phase verifies that registered Wazuh agents are sending actual security events to the central Wazuh manager.

**Wazuh Manager:** `ubuntu-wazuh-414`  
**Manager IP:** `192.168.0.31`

Alert records were inspected in:

`/var/ossec/logs/alerts/alerts.json`

## 2. Windows 11 Event Monitoring

**Agent ID:** `001`  
**Agent Name:** `WINDOWS-11-LAB`  
**Endpoint IP:** `192.168.0.27`

### Detected Event: Failed Logon

| Field | Value |
|---|---|
| Windows Event ID | 4625 |
| Wazuh Rule ID | 60122 |
| Severity Level | 5 |
| Description | Logon Failure - Unknown user or bad password |
| Account | guest |
| Logon Type | 3 (Network) |
| Failure Reason | Account currently disabled |
| Source IP | 192.168.0.27 |

Wazuh successfully collected and analysed a Windows Security event indicating a failed network logon attempt involving the disabled Guest account.

The event was classified as an authentication failure.

## 3. Kali Linux Event Monitoring

**Agent ID:** `002`  
**Agent Name:** `KALI01`  
**Reported Agent IP:** `192.168.43.128`

The Wazuh manager received Linux authentication and privilege-related events from Kali.

### Detected Events

| Wazuh Rule ID | Description | Severity |
|---|---|---|
| 503 | Wazuh agent started | 3 |
| 5501 | PAM login session opened | 3 |
| 5502 | PAM login session closed | 3 |
| 5402 | Successful sudo to ROOT executed | 3 |

### Privilege Elevation Event

Rule `5402` detected a successful sudo operation.

Recorded details included:

- Source user: `hanger2026`
- Destination user: `root`
- Command: `/usr/bin/grep`
- Terminal: `pts/0`
- Working directory: `/home/hanger2026`

This demonstrated that Wazuh was monitoring privileged command execution on the Kali endpoint.

## 4. Centralised Alert Collection

The Wazuh manager stored the generated alerts in:

`/var/ossec/logs/alerts/alerts.json`

The alert records confirmed that events from both registered agents were being received and processed.

## 5. Results

The following monitoring capabilities were successfully verified:

- Windows Security event collection.
- Failed Windows logon detection.
- Linux PAM authentication event collection.
- Successful sudo activity detection.
- Centralised alert storage on the Wazuh manager.

## 6. Outcome

Both Windows 11 and Kali Linux successfully transmitted security events to the Wazuh manager.

This confirmed that the SIEM environment was operational at both the agent communication and security-event monitoring levels.

**Note:** These tests confirm event ingestion from the two registered agents. They do not establish that every possible security event or attack
