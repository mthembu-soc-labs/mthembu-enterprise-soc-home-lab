# Wazuh Dashboard – Windows Event Investigation

## Overview
Verified end-to-end Windows event collection and investigation using the Wazuh Dashboard.

## Lab Environment
- **Wazuh Manager:** WAZUH01
- **Wazuh Indexer:** Running
- **Wazuh Dashboard:** Running
- **Endpoint:** SOC-HOST01
- **Agent ID:** 006

## Activities Completed

1. Confirmed all five endpoint agents were active in the Wazuh Dashboard.
2. Generated a Windows Application test event (Event ID 100).
3. Verified that WAZUH01 received and archived the event.
4. Generated a successful Windows logon (Event ID 4624).
5. Confirmed Security event ingestion on WAZUH01.
6. Accessed Threat Hunting in the Wazuh Dashboard.
7. Filtered events using:
   - `agent.name: SOC-HOST01`
   - `data.win.system.eventID: 4624`
8. Expanded event documents and inspected the event details.

## Event Investigation Results

| Event | Description | Result |
|---|---|---|
| 100 | Application test event | Verified |
| 4624 | Successful logon | Verified |
| SCA | Security Configuration Assessment | Events received |

## How Event Processing Works

Windows Event Log → Wazuh Agent → Wazuh Manager → Wazuh Indexer → Wazuh Dashboard.

Events are collected automatically when the required collection and audit policies are configured.

## Alerts vs Events

- **Events:** Records of activities occurring on monitored endpoints.
- **Alerts:** Events that match Wazuh detection rules and generate security alerts.

Alerts can be investigated in the dashboard. External notifications require additional configuration.

## Outstanding Tasks

- [ ] Verify failed logon event ingestion (4625).
- [ ] Investigate Wazuh alert severity levels and rule IDs.
- [ ] Configure custom detection rules.
- [ ] Configure email or external alert notifications.

## Status

**Completed:** Dashboard access, endpoint visibility, Windows Application event ingestion and successful logon event investigation.

**Next Phase:** Wazuh alert investigation and notification configuration.
