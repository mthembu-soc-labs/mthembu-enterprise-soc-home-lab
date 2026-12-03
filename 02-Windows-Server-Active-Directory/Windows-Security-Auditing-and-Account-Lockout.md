# Windows Security Auditing and Account Lockout

## 1. Overview

This exercise implements and tests Windows security auditing and Active Directory account lockout controls in the `lab.test` domain.

The objectives were to:

- Enable advanced Windows security audit policies.
- Monitor account management and authentication activity.
- Configure account lockout after three failed login attempts.
- Audit access to departmental folders.
- Generate and investigate Windows Security events using Event Viewer.

## 2. Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2022 |
| Domain | lab.test |
| Domain NetBIOS | LAB |
| Client | CLIENT01 |
| Departmental file server | DC01 |
| Departmental share | `\\DC01\CompanyData` |
| Test account | visitor |
| File-access test account | bmahlangu |

## 3. Advanced Windows Security Auditing

A dedicated Group Policy Object was created:

`GPO - Windows Security Auditing`

It was linked to the **Domain Controllers** OU.

Configuration path:

`Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → System Audit Policies`

The following categories and subcategories were configured.

### 3.1 Account Logon

| Audit subcategory | Setting |
|---|---|
| Audit Credential Validation | Success and Failure |

### 3.2 Account Management

| Audit subcategory | Setting |
|---|---|
| Audit User Account Management | Success and Failure |
| Audit Security Group Management | Success and Failure |
| Audit Computer Account Management | Success and Failure |

### 3.3 Logon/Logoff

| Audit subcategory | Setting |
|---|---|
| Audit Logon | Success and Failure |
| Audit Account Lockout | Success and Failure |
| Audit Special Logon | Success and Failure |

### 3.4 Policy Change

| Audit subcategory | Setting |
|---|---|
| Audit Audit Policy Change | Success and Failure |
| Audit Authentication Policy Change | Success and Failure |

### 3.5 Object Access

The following setting was configured:

| Audit subcategory | Setting |
|---|---|
| Audit File System | Success and Failure |

This enables Windows to generate file-system auditing events when matching auditing entries (SACLs) exist on the folders.

## 4. Departmental Folder Auditing

Auditing entries were configured on all five departmental folders under:

`C:\CompanyData`

| Department | Auditing principal |
|---|---|
| IT | `LAB\GG_IT` |
| Finance | `LAB\GG_Finance` |
| HR | `LAB\GG_HR` |
| Sales | `LAB\GG_Sales` |
| Operations | `LAB\GG_Operations` |

Configuration:

- Type: All (Success and Failure)
- Applies to: This folder, subfolders and files
- Audited activities: Read, create, write and delete operations

The auditing entries were configured through:

`Folder Properties → Security → Advanced → Auditing`

## 5. Domain Account Lockout Policy

A dedicated domain-level Group Policy Object was created:

`Domain Account Lockout Policy`

It was linked to the `lab.test` domain.

Configuration path:

`Computer Configuration → Policies → Windows Settings → Security Settings → Account Policies → Account Lockout Policy`

The following values were configured:

| Policy | Configured value |
|---|---:|
| Account lockout threshold | 3 invalid attempts |
| Account lockout duration | 15 minutes |
| Reset account lockout counter after | 15 minutes |

### 5.1 Group Policy Precedence

Initial verification showed that the Default Domain Policy was taking precedence over the dedicated lockout policy.

The dedicated lockout policy was moved to **Link Order 1** at the domain level.

The policy was subsequently applied and verified.

### 5.2 Verification Command

```powershell
net accounts /domain
```

Verified output:

```text
Lockout threshold:                       3
Lockout duration (minutes):              15
Lockout observation window (minutes):    15
```

## 6. Account Lockout Testing

The `visitor` account was selected for testing.

Three incorrect password attempts were performed during the test.

The account status was checked on DC01 using:

```powershell
Get-ADUser visitor -Properties LockedOut,BadPwdCount |
Select-Object SamAccountName,LockedOut,BadPwdCount
```

Verified result:

```text
SamAccountName LockedOut BadPwdCount
-------------- --------- -----------
visitor        True      3
```

**Result:** The Active Directory account lockout policy successfully locked the visitor account after three failed authentication attempts.

## 7. Windows Security Event Investigation

Windows Event Viewer was used to investigate the generated security events.

Location:

`Event Viewer → Windows Logs → Security`

The following events were identified.

| Event ID | Description | Test result |
|---|---|---|
| 4625 | An account failed to log on | Found |
| 4740 | A user account was locked out | Found |
| 4663 | An attempt was made to access an object | Found |
| 4771 | Kerberos pre-authentication failed | Not observed during this test |

### 7.1 Event ID 4625 — Failed Logon

Failed authentication events were identified for the test account.

The event details were inspected to examine the authentication failure information, including logon details and workstation information where available.

### 7.2 Event ID 4740 — Account Lockout

Event ID 4740 confirmed the account lockout.

Observed Caller Computer Name:

`DC01.lab.test`

The event was recorded on the domain controller. The caller computer field should not be treated on its own as proof of the original client workstation.

### 7.3 Event ID 4663 — File Access

The Finance department folder was used to generate a file-access event.

Test account:

`LAB\bmahlangu`

Test file:

`SOC-Audit-Test.txt`

Test actions:

1. Signed in to CLIENT01 as the Finance user.
2. Accessed the automatically mapped Finance X: drive.
3. Created `SOC-Audit-Test.txt`.
4. Opened and modified the file.
5. Saved the file.
6. Inspected the corresponding Event ID 4663 in the Security log.

The event was verified using the following fields:

- Object Name
- Object Type
- Subject Account Name
- Accesses

**Result:** File-system auditing successfully recorded the tested Finance folder activity.

## 8. Verification Summary

| Implementation | Result |
|---|---|
| Advanced audit policy configuration | Completed |
| File System auditing | Verified |
| Five departmental folder auditing entries | Configured |
| Domain account lockout threshold | Verified |
| Account lockout duration | Verified |
| Visitor account lockout test | Successful |
| Event ID 4625 investigation | Successful |
| Event ID 4740 investigation | Successful |
| Event ID 4663 investigation | Successful |

## 9. Screenshots and Evidence

Recommended GitHub evidence directory:

`08-Screenshots/Active-Directory/Security-Auditing/`

Suggested screenshots:

1. `01-Windows-Security-Auditing-GPO.png`
2. `02-Advanced-Audit-Policy-Settings.png`
3. `03-File-System-Audit-Policy.png`
4. `04-Departmental-Folder-Auditing.png`
5. `05-Domain-Account-Lockout-Policy.png`
6. `06-Net-Accounts-Domain-Verification.png`
7. `07-Visitor-Account-Locked.png`
8. `08-Event-ID-4625-Failed-Logon.png`
9. `09-Event-ID-4740-Account-Lockout.png`
10. `10-Event-ID-4663-File-Access.png`

## 10. Lessons Learned

This exercise demonstrated how Windows security auditing and Active Directory security policies can be used to monitor and investigate suspicious account and file-access activity.

Key lessons:

- Group Policy precedence affects which security settings are applied.
- Advanced audit policies must be enabled before the relevant events can be generated.
- File-system auditing requires both an audit policy and folder-level auditing entries (SACLs).
- Event ID 4625 provides information about failed authentication attempts.
- Event ID 4740 records account lockouts.
- Event ID 4663 provides evidence of audited object access.
- Security logs provide useful evidence for SOC investigations.

## 11. Conclusion

The Windows Security Auditing and Account Lockout implementation was successfully configured and tested in the `lab.test` enterprise lab.

The exercise demonstrated account lockout enforcement, Windows security event collection, and departmental file-access auditing.

These configurations establish a foundation for future integration with Wazuh SIEM, where the generated Windows Security events can be centrally collected, monitored and investigated.
