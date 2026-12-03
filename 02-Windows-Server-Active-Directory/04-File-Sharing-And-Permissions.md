# Departmental File Sharing and NTFS Permissions

## 1. Overview

This configuration implements a centralised departmental file-sharing system using Windows Server 2022 and Active Directory.

The objective is to provide employees with access to their respective departmental folders while preventing unauthorised access to other departments' information.

**Server:** DC01  
**Operating System:** Windows Server 2022 Standard Evaluation  
**Domain:** lab.test  
**File Server Path:** `C:\CompanyData`  
**Network Share:** `\\DC01\CompanyData`

## 2. Departmental Folder Structure

Created the following folder structure on DC01:

```text
C:\CompanyData
│
├── IT
├── Finance
├── HR
├── Sales
└── Operations
```

Each department has a dedicated folder.

## 3. NTFS Permissions Configuration

Configured NTFS permissions individually on each departmental folder.

Inheritance was disabled, and unnecessary broad Users permissions were removed.

The following permissions were assigned:

| Department | Active Directory Group | Permission |
|---|---|---|
| IT | GG_IT | Modify |
| Finance | GG_Finance | Modify |
| HR | GG_HR | Modify |
| Sales | GG_Sales | Modify |
| Operations | GG_Operations | Modify |

Additional permissions:

| Principal | Permission |
|---|---|
| SYSTEM | Full Control |
| BUILTIN\Administrators | Full Control |
| CREATOR OWNER | Full Control (inherited by created objects) |

### Permission design

- Modify allows departmental users to create, edit, rename and delete files and folders.
- Full Control is reserved for administrative and system accounts.
- Departmental security groups provide controlled access to their respective folders.
- NTFS permissions enforce access restrictions at folder level.

### NTFS Permission Verification

Used PowerShell to inspect the permissions:

```powershell
$Departments = "IT","Finance","HR","Sales","Operations"

foreach ($Department in $Departments) {
    Write-Host "`nDepartment: $Department" -ForegroundColor Cyan
    Get-Acl "C:\CompanyData\$Department" |
        Select-Object -ExpandProperty Access |
        Format-Table IdentityReference,FileSystemRights,AccessControlType,IsInherited -AutoSize
}
```

All five departmental groups were confirmed to have Allow - Modify permissions.

## 4. SMB Network Share Configuration

Created a central SMB network share on DC01.

**Share name:** CompanyData  
**Local path:** `C:\CompanyData`  
**Network path:** `\\DC01\CompanyData`

### Share Permissions

| Principal | Permission |
|---|---|
| Authenticated Users | Change |
| BUILTIN\Administrators | Full Control |

Authenticated Users has Change permission, which includes read access.

Departmental restrictions are enforced through the NTFS permissions configured on individual folders.

### SMB Share Verification

Executed:

```powershell
Get-SmbShare -Name "CompanyData" |
Format-List Name,Path,Description,ShareState
```

Result confirmed:

- Share name: CompanyData
- Path: C:\CompanyData
- Share state: Online

Verified share permissions using:

```powershell
Get-SmbShareAccess -Name "CompanyData" |
Format-Table AccountName,AccessControlType,AccessRight -AutoSize
```

The expected share permissions were confirmed.

## 5. Departmental Access Testing

Performed access tests from CLIENT01 using domain user accounts.

### Finance Department Test

Test account: `LAB\bmahlangu`

Tested access to:

```text
\\DC01\CompanyData\Finance
```

**Result:** Successful access.

Tested access to other departmental folders, including IT and HR.

**Result:** Access denied as expected.

This confirmed that departmental NTFS permissions were enforcing access restrictions.

## 6. Expected Access Matrix

| User Group | IT | Finance | HR | Sales | Operations |
|---|---|---|---|---|---|
| GG_IT | Allow | Deny | Deny | Deny | Deny |
| GG_Finance | Deny | Allow | Deny | Deny | Deny |
| GG_HR | Deny | Deny | Allow | Deny | Deny |
| GG_Sales | Deny | Deny | Deny | Allow | Deny |
| GG_Operations | Deny | Deny | Deny | Deny | Allow |

*This matrix represents the intended access design. Finance access and cross-department denial were tested; the other department combinations remain available for further testing.*

## 7. Outcome

Successfully implemented:

- Centralised departmental file storage.
- Five departmental folders.
- Role-based access control using Active Directory security groups.
- NTFS permissions and administrative access.
- SMB network sharing.
- Departmental access restrictions.
- Successful Finance access and unauthorised-access testing.

This configuration establishes the foundation for future security monitoring and access-control investigations using Wazuh SIEM.

---

**Status:** Completed
