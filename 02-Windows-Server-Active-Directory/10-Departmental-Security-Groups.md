# Departmental Security Groups Configuration

## 1. Overview

This document covers the creation and verification of departmental Global Security Groups in the `lab.test` Active Directory domain.

The purpose is to organize users into security groups according to their departments. This allows administrators to manage resource access through group membership rather than assigning permissions individually to every user.

The five departmental security groups are:

- IT
- Finance
- Human Resources
- Sales
- Operations

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Operating System | Windows Server 2022 |
| Domain | lab.test |
| Domain Controller IP | 192.168.234.128 |
| Management Tool | Active Directory Users and Computers |
| PowerShell Module | ActiveDirectory |

## 3. Organizational Location

All departmental security groups are stored in the dedicated `Security Groups` OU.

**Distinguished Name:**

```text
OU=Security Groups,DC=lab,DC=test
```

This separates security groups from departmental user accounts and makes group administration easier.

## 4. Departmental Security Group Register

The following groups were created:

| Department | Group Name | Group Scope | Group Category |
|---|---|---|---|
| IT | GG_IT | Global | Security |
| Finance | GG_Finance | Global | Security |
| HR | GG_HR | Global | Security |
| Sales | GG_Sales | Global | Security |
| Operations | GG_Operations | Global | Security |

### Group naming convention

The prefix `GG_` represents a Global Security Group.

- `GG` = Global Group
- `IT` = Information Technology
- `Finance` = Finance Department
- `HR` = Human Resources
- `Sales` = Sales Department
- `Operations` = Operations Department

## 5. Creating Security Groups

The groups were created manually using Active Directory Users and Computers.

### Procedure

1. Open Server Manager.
2. Navigate to Tools.
3. Open Active Directory Users and Computers.
4. Expand the `lab.test` domain.
5. Open the `Security Groups` OU.
6. Right-click the OU.
7. Select New → Group.
8. Enter the departmental group name.
9. Select Global as the group scope.
10. Select Security as the group category.
11. Click OK.

The process was repeated for all four additional departmental groups. The existing IT group was retained.

## 6. Group Membership Configuration

Each departmental user was added to the corresponding security group.

| Department | User Full Name | SamAccountName | Security Group |
|---|---|---|---|
| IT | Mcebisi Owen Mthembu | momthembu | GG_IT |
| Finance | Busisiwe Mahlangu | bmahlangu | GG_Finance |
| HR | Phumla Mthembu | pmthembu | GG_HR |
| Sales | Mvelo Mahlangu | mmahlangu | GG_Sales |
| Operations | Sabelo Mthembu | smthembu | GG_Operations |

### GUI procedure

1. Open the required security group's properties.
2. Select the Members tab.
3. Click Add.
4. Enter the relevant username.
5. Select Check Names.
6. Confirm the account.
7. Click Apply and OK.

## 7. PowerShell Verification

PowerShell was used to verify that all five groups existed in the correct OU.

### Verify group existence, scope and category

```powershell
Get-ADGroup -Filter 'Name -like "GG_*"' `
-SearchBase "OU=Security Groups,DC=lab,DC=test" `
-Properties GroupScope,GroupCategory |
Select-Object Name,GroupScope,GroupCategory
```

### Expected result

```text
Name          GroupScope GroupCategory
----          ---------- -------------
GG_Finance    Global     Security
GG_HR         Global     Security
GG_IT         Global     Security
GG_Operations Global     Security
GG_Sales      Global     Security
```

### Verify group memberships

```powershell
$Groups = "GG_IT","GG_Finance","GG_HR","GG_Sales","GG_Operations"

$Results = foreach ($Group in $Groups) {
    Get-ADGroupMember -Identity $Group |
    Select-Object @{Name="Group";Expression={$Group}},
                  Name,SamAccountName,ObjectClass
}

$Results | Format-Table -AutoSize
```

This command retrieves each group's members and displays the group name alongside each account.

## 8. Verification Results

| Verification | Result |
|---|---|
| GG_IT exists | Successful |
| GG_Finance exists | Successful |
| GG_HR exists | Successful |
| GG_Sales exists | Successful |
| GG_Operations exists | Successful |
| Group scope is Global | Verified |
| Group category is Security | Verified |
| Departmental memberships | Verified |

## 9. Security and Access Control Considerations

Global Security Groups provide a centralized way to manage departmental access.

Instead of assigning permissions directly to individual users, administrators can assign permissions to the relevant departmental security group.

For example:

- `GG_Finance` can receive access to Finance shared resources.
- `GG_HR` can receive access to HR shared resources.
- `GG_Sales` can receive access to Sales shared resources.
- `GG_Operations` can receive access to Operations shared resources.
- `GG_IT` can receive access to IT administration resources.

**Important:** Group creation and membership alone do not grant access to shared folders. Appropriate share permissions and NTFS permissions must still be configured.

## 10. Future Implementation

The next Active Directory tasks will include:

1. Creating the remaining departmental OUs.
2. Creating the four remaining departmental user accounts.
3. Configuring the Department attribute for each account.
4. Verifying account placement and group memberships.
5. Implementing departmental shared folders and access permissions.
6. Testing authorized and unauthorized access.

## 11. Conclusion

Five departmental Global Security Groups were successfully created and verified in the `lab.test` Active Directory environment.

Each group is configured with Global scope and Security category, and the corresponding departmental user membership has been configured.

This establishes the foundation for centralized departmental access control and future security monitoring investigations.
