# Wazuh Agent Reconnection – Manager IP Address Update

## 1. Overview

Following the static IP configuration of WAZUH01, the Wazuh Manager address changed from:

- Previous IP: `192.168.0.31`
- New IP: `192.168.0.200`

All registered Wazuh agents were still configured to communicate with the previous manager address.

This caused the agents to become disconnected.

The existing agent configurations were updated to point to the new manager IP address. The agents were restarted, and their connectivity was verified centrally from WAZUH01.

## 2. Lab Environment

| Component | Hostname | New Manager Address |
|---|---|---|
| Wazuh Manager | WAZUH01 | 192.168.0.200 |
| Windows 11 Host | SOC-HOST01 | 192.168.0.200 |
| Windows Server | DC01 | 192.168.0.200 |
| Windows Client | CLIENT01 | 192.168.0.200 |
| Linux Client | KALI01 | 192.168.0.200 |

## 3. Windows Agent Configuration

The same configuration procedure applies to all three Windows agents:

- SOC-HOST01
- DC01
- CLIENT01

### 3.1 Inspect the Existing Manager Address

On a Windows machine, open PowerShell as Administrator.

Run:

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "<address>"
```

The previous configuration contained:

```xml
<address>192.168.0.31</address>
```

### 3.2 Update the Manager Address

Run the following PowerShell command:

```powershell
(Get-Content "C:\Program Files (x86)\ossec-agent\ossec.conf") -replace '<address>192\.168\.0\.31</address>', '<address>192.168.0.200</address>' | Set-Content "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

**Command explanation:**

- `Get-Content` reads the existing configuration file.
- `-replace` replaces the old manager IP with the new IP.
- `Set-Content` writes the updated configuration back to the file.

### 3.3 Verify the Configuration

Run:

```powershell
Select-String -Path "C:\Program Files (x86)\ossec-agent\ossec.conf" -Pattern "<address>"
```

Expected result:

```xml
<address>192.168.0.200</address>
```

### 3.4 Restart the Windows Agent

Run:

```powershell
Restart-Service WazuhSvc
```

Verify the service:

```powershell
Get-Service WazuhSvc
```

Expected status:

```text
Status   Name       DisplayName
------   ----       -----------
Running  WazuhSvc   Wazuh
```

### 3.5 Apply the Same Procedure to the Other Windows Agents

Repeat sections 3.1–3.4 on the remaining Windows agents.

The same configuration file, replacement command and service restart procedure apply to SOC-HOST01, DC01 and CLIENT01.

## 4. Kali Linux Agent Configuration

KALI01 uses a Linux configuration file and systemd service, so its procedure differs from Windows.

### 4.1 Inspect the Existing Manager Address

On KALI01, run:

```bash
sudo grep -A 5 '<server>' /var/ossec/etc/ossec.conf
```

The previous manager address was:

```xml
<address>192.168.0.31</address>
```

### 4.2 Edit the Configuration

Open the configuration file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Locate the manager address:

```xml
<address>192.168.0.31</address>
```

Replace it with:

```xml
<address>192.168.0.200</address>
```

Save using `Ctrl + O`, press `Enter`, and exit using `Ctrl + X`.

### 4.3 Verify the Configuration

Run:

```bash
sudo grep '<address>' /var/ossec/etc/ossec.conf
```

Expected result:

```xml
<address>192.168.0.200</address>
```

### 4.4 Restart the Kali Agent

Run:

```bash
sudo systemctl restart wazuh-agent
```

Verify the service:

```bash
sudo systemctl is-active wazuh-agent
```

Expected output:

```text
active
```

## 5. Central Agent Connectivity Verification

After updating and restarting all four agents, verification was performed from WAZUH01.

Command:

```bash
sudo /var/ossec/bin/agent_control -lc
```

This command lists the registered Wazuh agents and their connection status.

**Observed result:** All four agents reported as Active.

| Agent | Machine | Result |
|---|---|---|
| 001 | SOC-HOST01 | Active |
| 002 | KALI01 | Active |
| 003 | DC01 | Active |
| 004 | CLIENT01 | Active |

## 6. Final Outcome

<badge color="success">Successful</badge>

All four registered Wazuh agents successfully reconnected to WAZUH01 using the new manager IP address.

- Manager address updated from `192.168.0.31` to `192.168.0.200`.
- Three Windows agent configurations updated.
- One Kali Linux agent configuration updated.
- All four agent services restarted.
- Central agent connectivity verified.
- Existing agent registrations preserved.
- No agent re-enrolment was required.

## 7. Lessons Learned

1. SIEM agents depend on a reachable and correctly configured manager address.
2. Changing a manager's IP address requires updating the communication configuration on its registered agents.
3. Windows and Linux agents use different configuration paths and service-management commands.
4. Existing agent registrations can be preserved when only the manager address changes.
5. Central verification using `agent_control` provides a quick way to confirm agent connectivity.

## 8. Next Steps

- Verify new Windows and Linux security events arrive at WAZUH01.
- Confirm agent event timestamps and source hostnames.
- Continue with security monitoring and detection engineering.
