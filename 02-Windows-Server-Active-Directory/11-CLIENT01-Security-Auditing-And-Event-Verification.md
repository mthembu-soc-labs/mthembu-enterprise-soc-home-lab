# CLIENT01 Security Auditing and Event Verification

## 1. Overview

This document records the implementation and testing of Advanced Security Auditing on CLIENT01, a Windows 10 Pro workstation joined to the `lab.test` Active Directory domain.

The objective was to configure centralized audit policies through Group Policy, verify that the policies were applied, and generate security events that could be investigated using Windows Event Viewer.

### Lab environment

| Component | Configuration |
|---|---|
| Computer | CLIENT01 |
| Operating System | Windows 10 Pro |
| Domain | lab.test |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.234.128 |
| Client IP | 192.168.234.130 |
| GPO Name | GPO - CLIENT01 Security Auditing |
| GPO Link | LabComputers OU |
| Audit Log | Windows Logs → Security |

## 2. Group Policy Configuration

Created a dedicated Group Policy Object:

`GPO - CLIENT01 Security Auditing`

The GPO was linked to the `LabComputers` Organizational Unit, which contains CLIENT01.

### Configuration path

Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies

### Configured audit policies

| Audit Category | Subcategory | Configuration |
|---|---|---|
| Account Logon | Credential Validation | Success and Failure |
| Account Logon | Kerberos Authentication Service | Success and Failure |
| Account Logon | Kerberos Service Ticket Operations | Success and Failure |
| Account Management | User Account Management | Success and Failure |
| Account Management | Security Group Management | Success and Failure |
| Account Management | Computer Account Management | Success and Failure |
| Account Management | Application Group Management | Success and Failure |
| Account Management | Other Account Management Events | Success and Failure |
| Logon/Logoff | Account Lockout | Success and Failure |
| Logon/Logoff | Group Membership | Success and Failure |
| Logon/Logoff | Logon | Success and Failure |
| Logon/Logoff | Logoff | Success |
| Logon/Logoff | Special Logon | Success and Failure |
| Logon/Logoff | Other Logon/Logoff Events | Success and Failure |
| Policy Change | Audit Policy Change | Success and Failure |
| Policy Change | Authentication Policy Change | Success and Failure |
| Policy Change | Other Policy Change Events | Success and Failure |
| Object Access | File System | Success and Failure |
| Object Access | Removable Storage | Success and Failure |
| System | Security State Change | Success |
| System | Security System Extension | Success and Failure |
| System | System Integrity | Success and Failure |
| System | Other System Events | Success and Failure |

Other subcategories were left Not Configured unless otherwise indicated.

## 3. Applying and Verifying the GPO

On CLIENT01, opened PowerShell as Administrator and executed:

```powershell
gpupdate /force
```

The Group Policy update completed successfully.

Verified the applied computer policies using:

```powershell
gpresult /scope computer /r
```

Confirmed that the following GPO appeared under Applied Group Policy Objects:

`GPO - CLIENT01 Security Auditing`

The effective audit policy was inspected using:

```powershell
auditpol /get /category:*
```

The output confirmed that the configured audit subcategories were applied successfully.

## 4. Security Event Verification

Opened Event Viewer:

`Event Viewer → Windows Logs → Security`

Used Filter Current Log to locate the following event IDs.

| Event ID | Description | Test Result |
|---|---|---|
| 4624 | An account was successfully logged on | Verified |
| 4625 | An account failed to log on | Verified |
| 4634 | An account was logged off | Verified |
| 4672 | Special privileges assigned to a new logon | Verified |
| 4720 | A user account was created | Verified |
| 4726 | A user account was deleted | Not tested |
| 4732 | A member was added to a security-enabled local group | Verified |
| 4719 | System audit policy was changed | Verified |
| 4663 | An attempt was made to access an object | Verified |

### 4.1 Successful and Failed Logons

Performed a controlled authentication test on CLIENT01:

- Entered an incorrect password.
- Subsequently entered the correct password.
- Successfully signed in.

Verified:
- Event ID 4625 — Failed logon.
- Event ID 4624 — Successful logon.

### 4.2 Logoff Auditing

Signed out of the Windows session and inspected the Security log.

Verified Event ID 4634.

### 4.3 Special Logon

Inspected Event ID 4672, which records the assignment of special privileges to a new logon session.

The event was visible in the Security log.

### 4.4 Account Creation

Inspected Event ID 4720.

Two account creation events were visible in the Security log.

Account deletion was not performed solely to generate an event. Event ID 4726 was therefore not tested.

### 4.5 Security Group Membership

Inspected Event ID 4732.

Multiple events were visible, confirming that local security group membership changes were being recorded.

### 4.6 Audit Policy Changes

Inspected Event ID 4719.

Multiple events were visible, confirming that audit policy changes were being recorded.

## 5. File-System Auditing Configuration

Enabling the File System audit policy alone does not automatically audit every folder or file.

A System Access Control List (SACL) must also be configured on the objects that need auditing.

### Test folder

Created the following test folder on CLIENT01:

`C:\SOC-Audit-Test`

Created a test file:

`C:\SOC-Audit-Test\Audit-Test.txt`

### Auditing configuration

Opened:

Folder Properties → Security → Advanced → Auditing

Added the following auditing entry:

| Setting | Configuration |
|---|---|
| Principal | Everyone |
| Type | All |
| Applies to | This folder, subfolders and files |
| Auditing | Selected file creation, writing and deletion-related permissions |

Generated additional file activity after applying the SACL.

### Event verification

Filtered the Security log for:

`4663`

Confirmed that Event ID 4663 was generated.

Inspected the event details and verified:

- Object Name: Correct test file path.
- Process Name: Application responsible for accessing the file.
- Accesses: Recorded file activity.

This confirmed that the File System audit policy and folder SACL were working together.

## 6. Test Results Summary

| Test | Result |
|---|---|
| GPO creation and linking | Successful |
| GPO application on CLIENT01 | Successful |
| Advanced audit policy verification | Successful |
| Successful logon auditing | Successful |
| Failed logon auditing | Successful |
| Logoff auditing | Successful |
| Special logon auditing | Successful |
| Account creation auditing | Successful |
| Group membership auditing | Successful |
| Audit policy change auditing | Successful |
| File-system access auditing | Successful |
| Account deletion auditing | Not tested |

## 7. Important Lessons Learned

1. Enabling an audit policy does not automatically mean all activity will be recorded.
2. File-system auditing requires both the appropriate Advanced Audit Policy setting and a configured SACL.
3. Event ID 4663 provides useful information about the object accessed, the process involved and the access performed.
4. Event ID 4624 and 4625 help investigate successful and failed authentication attempts.
5. Event ID 4719 helps identify changes to the system audit policy.
6. Event ID 4732 helps investigate additions to local security-enabled groups.
7. An event that was not generated because an action was never performed should be recorded as Not Tested, rather than treated as a failure.
8. Domain authentication and account management events may also be recorded on DC01, depending on where the relevant security operation is processed.

## 8. Screenshot Evidence

Save screenshots under:

`08-Screenshots/Active-Directory/Security-Auditing/CLIENT01/`

Suggested evidence filenames:

| Screenshot | Suggested Filename |
|---|---|
| CLIENT01 auditing GPO | 01-CLIENT01-Auditing-GPO.png |
| Advanced Audit Policy settings | 02-CLIENT01-Advanced-Audit-Policies.png |
| Applied GPO verification | 03-CLIENT01-GPO-Application.png |
| Audit policy command output | 04-CLIENT01-Auditpol-Verification.png |
| Successful logon event | 05-Event-4624-Successful-Logon.png |
| Failed logon event | 06-Event-4625-Failed-Logon.png |
| Logoff event | 07-Event-4634-Logoff.png |
| Special logon event | 08-Event-4672-Special-Logon.png |
| Account creation event | 09-Event-4720-Account-Creation.png |
| Group membership event | 10-Event-4732-Group-Membership.png |
| Audit policy change event | 11-Event-4719-Policy-Change.png |
| File-system access event | 12-Event-4663-File-System-Access.png |
| Test folder auditing configuration | 13-CLIENT01-File-System-SACL.png |

## 9. Conclusion

Advanced Security Auditing was successfully configured and verified on CLIENT01 through Group Policy.

Multiple security event categories were tested using Windows Event Viewer, including authentication, logoff, account creation, group membership, policy changes and file-system access.

The implementation demonstrates how Windows endpoints can generate useful security telemetry for monitoring, investigation and incident response.

**Implementation Status: Completed — core audit policy configuration and selected event tests verified.**
