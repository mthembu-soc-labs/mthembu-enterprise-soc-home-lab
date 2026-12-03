# Group Policy - Automatic Departmental Network Drive Mapping

## 1. Overview

Implemented automatic departmental network-drive mapping using Group Policy Preferences (GPP).

The objective is to ensure that employees automatically receive their departmental network drive when signing into a domain-joined workstation.

Employees do not need to manually map network drives.

**Domain:** lab.test  
**Domain Controller:** DC01  
**Client Workstation:** CLIENT01  
**Network Share:** `\\DC01\CompanyData`

## 2. Group Policy Object

Created the following Group Policy Object:

**GPO Name:** GPO - Department Network Drive Mapping

**Linked OU:** Departments

The GPO is linked to the Departments OU, which contains:

- IT
- Finance
- HR
- Sales
- Operations

## 3. GPO Configuration

Configured the following policy location:

```text
User Configuration
└── Preferences
    └── Windows Settings
        └── Drive Maps
```

Used Group Policy Preferences to create departmental network-drive mappings.

### Drive Mapping Configuration

All departments use drive letter X:.

| Department | Drive | Network Location | Security Group |
|---|---|---|---|
| IT | X: | `\\DC01\CompanyData\IT` | GG_IT |
| Finance | X: | `\\DC01\CompanyData\Finance` | GG_Finance |
| HR | X: | `\\DC01\CompanyData\HR` | GG_HR |
| Sales | X: | `\\DC01\CompanyData\Sales` | GG_Sales |
| Operations | X: | `\\DC01\CompanyData\Operations` | GG_Operations |

### Drive Mapping Settings

Each mapped drive was configured with:

| Setting | Configuration |
|---|---|
| Action | Update |
| Drive Letter | X: |
| Reconnect | Enabled |
| Item-level targeting | Enabled |
| Target type | Security Group |
| Target condition | User is a member of the relevant departmental group |

Each mapping uses its corresponding departmental security group.

This ensures that users receive only the drive mapping intended for their department.

## 4. Automatic Deployment

The GPO is processed when domain users sign in.

On CLIENT01, Group Policy was refreshed using:

```powershell
gpupdate /force
```

The user then signed out and signed back in to allow the user policy and drive mapping to apply.

## 5. Verification and Testing

Tested automatic drive mapping using the Finance domain account:

**Username:** `LAB\bmahlangu`

**Expected mapped drive:**

```text
X: Finance Department
\\DC01\CompanyData\Finance
```

### Test Result

Successfully confirmed that the Finance user automatically received the Finance departmental network drive after signing in to CLIENT01.

The user could access the Finance folder as expected.

The GPO therefore successfully deployed the departmental network drive without requiring manual configuration by the employee.

## 6. Expected Deployment Matrix

| Security Group | Automatically Assigned Drive |
|---|---|
| GG_IT | X: → IT |
| GG_Finance | X: → Finance |
| GG_HR | X: → HR |
| GG_Sales | X: → Sales |
| GG_Operations | X: → Operations |

*Finance has been tested successfully. The other departmental mappings are configured and are available for individual deployment testing.*

## 7. Outcome

Successfully implemented:

- Centralised Group Policy drive mapping.
- Automatic network-drive deployment.
- Security-group-based item-level targeting.
- Department-specific network-drive assignments.
- Automatic reconnection at user sign-in.
- Successful Finance deployment test.

This demonstrates centralised workstation management using Active Directory Group Policy.

---

**Status:** Configured and Finance deployment verified
