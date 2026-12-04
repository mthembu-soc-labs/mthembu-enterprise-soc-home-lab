# DC01 and CLIENT01 – Wazuh Agent Deployment and Event Collection

## 1. Overview

This phase involved deploying Wazuh agents on the Windows Server 2022 Domain Controller (DC01) and Windows 10 workstation (CLIENT01).

Both agents were configured to communicate with the central Wazuh Manager hosted on Ubuntu Server.

**Wazuh version:** 4.14.9

## 2. Lab Environment

| Component | Hostname | IP Address |
|---|---|---|
| Wazuh Manager | ubuntu-wazuh-414 | 192.168.0.31 |
| Domain Controller | DC01 | 192.168.234.128 |
| Windows Workstation | CLIENT01 | 192.168.234.130 |

**Active Directory domain:** `lab.test`

## 3. Agent Installation

The Wazuh Windows agent version 4.14.9 was installed on both DC01 and CLIENT01.

The following manager address was configured during installation:

`192.168.0.31`

The agent names were configured as:

- DC01
- CLIENT01

After installation, the Wazuh agent service (`WazuhSvc`) was started and verified as running on both machines.

## 4. Agent Registration

Both Windows agents successfully registered with the Wazuh Manager.

| Agent ID | Agent Name | Status |
|---|---|---|
| 003 | DC01 | Active |
| 004 | CLIENT01 | Active |

The manager confirmed that both agents were connected and active.

## 5. DC01 Event Collection

Windows events from DC01 were successfully received by the Wazuh Manager.

Verified examples included:

- Event ID 4624 – Windows Logon Success.
- Event ID 16384 – Software Protection scheduled successfully.

The events identified DC01 as the originating computer.

## 6. CLIENT01 Security Configuration Assessment

The Wazuh agent successfully submitted Security Configuration Assessment (SCA) results.

The assessment used the CIS Microsoft Windows 10 Enterprise Benchmark v4.0.0.

| Assessment result | Count |
|---|---:|
| Passed | 131 |
| Failed | 288 |
| Invalid | 5 |
| Total checks | 424 |
| Compliance score | 31% |

The assessment identified several configuration checks that require further investigation and possible remediation.

## 7. CLIENT01 Application Event Collection Test

A controlled informational event was generated on CLIENT01 using Windows PowerShell:

`eventcreate /T INFORMATION /ID 100 /L APPLICATION /SO WazuhLabTest /D "Wazuh lab event ingestion test from CLIENT01"`

The event was successfully created in the Windows Application log.

The Wazuh Manager subsequently received the event.

**Verified event details:**

| Field | Value |
|---|---|
| Agent ID | 004 |
| Agent | CLIENT01 |
| Event ID | 100 |
| Event source | WazuhLabTest |
| Log channel | Application |
| Computer | CLIENT01.lab.test |
| Decoder | windows_eventchannel |

This confirmed that CLIENT01 Application events were being collected and forwarded to Wazuh.

## 8. Wazuh JSON Event Archiving

During testing, the informational Application event did not appear in `alerts.json`.

Investigation confirmed that raw event archiving was disabled in the Wazuh Manager configuration.

The following setting was enabled in:

`/var/ossec/etc/ossec.conf`

```xml
<logall>no</logall>
<logall_json>yes</logall_json>
```

The Wazuh Manager was restarted and its service status was verified as active.

Subsequent testing confirmed that the CLIENT01 informational event appeared in:

`/var/ossec/logs/archives/archives.json`

This demonstrated that events can be collected and archived even when they do not generate security alerts.

## 9. Current Verification Status

| Test | Status |
|---|---|
| DC01 agent installation | Confirmed |
| CLIENT01 agent installation | Confirmed |
| DC01 agent registration | Confirmed |
| CLIENT01 agent registration | Confirmed |
| DC01 Windows event collection | Confirmed |
| CLIENT01 SCA collection | Confirmed |
| CLIENT01 Application event collection | Confirmed |
| JSON event archiving | Enabled and verified |
| CLIENT01 Security event collection | Pending verification |

## 10. Next Steps

The following tests remain:

1. Generate a controlled failed logon using the `labuser` test account.
2. Verify that the failed logon appears in the Wazuh archives.
3. Confirm Windows Security event collection from CLIENT01.
4. Investigate relevant Windows security events and Wazuh detection rules.
5. Capture screenshots and add supporting evidence to the GitHub repository.

## Conclusion

The Wazuh agents on DC01 and CLIENT01 have been successfully installed and registered with the central Wazuh Manager.

Event collection has been verified on both systems, including Windows Application event collection and Security Configuration Assessment results from CLIENT01.

Further testing will focus on Windows Security events and security monitoring.
