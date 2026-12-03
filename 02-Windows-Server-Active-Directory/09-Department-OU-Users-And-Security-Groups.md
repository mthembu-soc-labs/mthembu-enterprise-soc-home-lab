# Department OU, Users and Security Groups Configuration

## 1. Overview

This documentation covers the creation of departmental Organizational Units (OUs), user accounts and Global Security Groups in the `lab.test` Active Directory domain.

The first department configured is **Information Technology (IT)**.

### Objectives

- Create a departmental OU structure.
- Create an IT user account.
- Configure the user's Department attribute.
- Create a Global Security Group for IT.
- Add the IT user to the security group.
- Verify the configuration using PowerShell.

## 2. Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2022 |
| Domain | lab.test |
| NetBIOS Domain | LAB |
| Domain Controller IP | 192.168.234.128 |
| Active Directory Tool | Active Directory Users and Computers |
| PowerShell Module | ActiveDirectory |

## 3. Active Directory Structure

The following structure was created:

```text
lab.test
│
├── Departments
│   └── IT
│       └── Mcebisi Owen Mthembu
│
└── Security Groups
    └── GG_IT
        └── Mcebisi Owen Mthembu
```

### OU Distinguished Names

**Departments OU**

```text
OU=Departments,DC=lab,DC=test
```

**IT OU**

```text
OU=IT,OU=Departments,DC=lab,DC=test
```

**Security Groups OU**

```text
OU=Security Groups,DC=lab,DC=test
```

## 4. Creating the Departments OU

### GUI Method

1. Open Server Manager.
2. Select Tools.
3. Open Active Directory Users and Computers.
4. Expand the `lab.test` domain.
5. Right-click the domain.
6. Select New → Organizational Unit.
7. Enter `Departments`.
8. Keep Protect container from accidental deletion enabled.
9. Click OK.

### PowerShell Method

```powershell
New-ADOrganizationalUnit `
-Name "Departments" `
-Path "DC=lab,DC=test" `
-ProtectedFromAccidentalDeletion $true
```

## 5. Creating the IT OU

### GUI Method

1. Right-click the Departments OU.
2. Select New → Organizational Unit.
3. Enter `IT`.
4. Keep protection against accidental deletion enabled.
5. Click OK.

### PowerShell Method

```powershell
New-ADOrganizationalUnit `
-Name "IT" `
-Path "OU=Departments,DC=lab,DC=test" `
-ProtectedFromAccidentalDeletion $true
```

### Verification

```powershell
Get-ADOrganizationalUnit -Filter 'Name -eq "IT"' |
Select-Object Name,DistinguishedName
```

Expected result:

```text
Name  DistinguishedName
----  -----------------
IT    OU=IT,OU=Departments,DC=lab,DC=test
```

## 6. Creating the IT User Account

The following user account was created inside the IT OU.

### User Account Details

| Attribute | Value |
|---|---|
| First Name | Mcebisi Owen |
| Last Name | Mthembu |
| Display Name | Mcebisi Owen Mthembu |
| Username | momthembu |
| User Principal Name | momthembu@lab.test |
| Department | IT |
| Account Status | Enabled |
| OU | IT |

### GUI Method

1. Open Active Directory Users and Computers.
2. Navigate to Departments → IT.
3. Right-click the IT OU.
4. Select New → User.
5. Enter the first name and surname.
6. Enter `momthembu` as the user logon name.
7. Set a password.
8. Configure the required password options.
9. Complete the wizard.

### PowerShell Equivalent

```powershell
New-ADUser `
-Name "Mcebisi Owen Mthembu" `
-GivenName "Mcebisi Owen" `
-Surname "Mthembu" `
-DisplayName "Mcebisi Owen Mthembu" `
-SamAccountName "momthembu" `
-UserPrincipalName "momthembu@lab.test" `
-Department "IT" `
-Path "OU=IT,OU=Departments,DC=lab,DC=test" `
-Enabled $true `
-AccountPassword (Read-Host "Enter password" -AsSecureString)
```

> Note: This is the equivalent creation command. The account already exists, so do not execute it again.

### Configuring the Department Attribute

The Department attribute was configured as `IT`.

PowerShell command:

```powershell
Set-ADUser -Identity "momthembu" -Department "IT"
```

### Verification

```powershell
Get-ADUser momthembu -Properties Department |
Select-Object Name,SamAccountName,Department
```

Expected result:

```text
Name                 SamAccountName Department
----                 -------------- ----------
Mcebisi Owen Mthembu momthembu      IT
```

## 7. Creating the Security Groups OU

A separate OU was created to centralize departmental security groups.

### GUI Method

1. Right-click the `lab.test` domain.
2. Select New → Organizational Unit.
3. Enter `Security Groups`.
4. Keep protection against accidental deletion enabled.
5. Click OK.

### PowerShell Method

```powershell
New-ADOrganizationalUnit `
-Name "Security Groups" `
-Path "DC=lab,DC=test" `
-ProtectedFromAccidentalDeletion $true
```

### Verification

```powershell
Get-ADOrganizationalUnit -Filter 'Name -eq "Security Groups"' |
Select-Object Name,DistinguishedName
```

## 8. Creating the IT Security Group

A Global Security Group named `GG_IT` was created.

### Group Configuration

| Attribute | Value |
|---|---|
| Group Name | GG_IT |
| Group Scope | Global |
| Group Category | Security |
| Description | Global security group for IT department employees |
| Location | Security Groups OU |

### GUI Method

1. Navigate to the Security Groups OU.
2. Right-click the OU.
3. Select New → Group.
4. Enter `GG_IT`.
5. Select Global as the group scope.
6. Select Security as the group type.
7. Click OK.

### PowerShell Equivalent

```powershell
New-ADGroup `
-Name "GG_IT" `
-SamAccountName "GG_IT" `
-GroupCategory Security `
-GroupScope Global `
-Path "OU=Security Groups,DC=lab,DC=test" `
-Description "Global security group for IT department employees"
```

### Verification

```powershell
Get-ADGroup GG_IT -Properties GroupScope,GroupCategory,Description |
Select-Object Name,GroupScope,GroupCategory,Description
```

Verified result:

```text
Name  GroupScope GroupCategory Description
----  ---------- ------------- -----------
GG_IT Global     Security
```

## 9. Adding the IT User to GG_IT

The user account `momthembu` was added to the IT security group.

### GUI Method

1. Open Active Directory Users and Computers.
2. Navigate to Security Groups.
3. Open the properties of `GG_IT`.
4. Select the Members tab.
5. Click Add.
6. Enter `momthembu`.
7. Click Check Names.
8. Click OK.
9. Apply the changes.

### PowerShell Method

```powershell
Add-ADGroupMember -Identity "GG_IT" -Members "momthembu"
```

### Verification

```powershell
Get-ADGroupMember GG_IT |
Select-Object Name,SamAccountName,ObjectClass
```

Verified result:

```text
Name                 SamAccountName ObjectClass
----                 -------------- -----------
Mcebisi Owen Mthembu momthembu      user
```

## 10. Final Verification

The IT department configuration was verified using Active Directory PowerShell commands.

| Verification | Result |
|---|---|
| Departments OU created | Successful |
| IT OU created | Successful |
| IT user account created | Successful |
| User Department attribute | IT |
| Security Groups OU created | Successful |
| GG_IT created | Successful |
| Group scope | Global |
| Group category | Security |
| User added to GG_IT | Successful |

## 11. Security and Administration Notes

- Departmental users are organized into their respective OUs.
- Departmental security groups are stored separately in the Security Groups OU.
- Global Security Groups provide a convenient way to assign permissions to users based on their department.
- Permissions can later be assigned to groups instead of individual users.
- OU placement can be used to apply department-specific Group Policy Objects.
- Group membership should be reviewed whenever employees change departments or leave the organization.

**Important:** Creating a security group does not automatically grant access to resources. Permissions must still be assigned to the group on the relevant shared folders, applications or other resources.

## 12. Future Department Configurations

The same structure will be used for the remaining departments.

| Department | OU | Security Group | Status |
|---|---|---|---|
| IT | IT | GG_IT | Completed |
| HR | HR | GG_HR | Pending |
| Finance | Finance | GG_Finance | Pending |
| Sales | Sales | GG_Sales | Pending |
| Operations | Operations | GG_Operations | Pending |

## 13. Conclusion

The IT department has been successfully configured in the `lab.test` Active Directory environment.

The departmental OU, user account and Global Security Group were created and verified. The user account is correctly located in the IT OU, has its Department attribute set to IT, and is a member of `GG_IT`.

This configuration establishes the foundation for department-based access control, Group Policy management and future security monitoring investigations.
