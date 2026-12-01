# Windows Active Directory Home Lab

A two-VM lab that sets up a Windows Server domain controller and joins a Windows client to the domain.

## Lab environment

| Machine | Operating system | Hostname | IPv4 address |
|---|---|---|---|
| Domain controller | Windows Server 2022 Standard Evaluation | `DC01` | `192.168.234.128` |
| Client | Windows 10 Pro | `CLIENT01` | `192.168.234.129` |

- Subnet: `192.168.234.0/24`
- Gateway: `192.168.234.2`
- Domain: `lab.test`
- NetBIOS domain name: `LAB`
- DNS server for the client: `192.168.234.128`

> These IP addresses are specific to this lab network. Adapt them if your virtual network uses different addresses.

## What was configured

- Renamed the Windows Server VM to `DC01` and assigned it a static IP address.
- Installed Active Directory Domain Services and DNS.
- Promoted `DC01` to the first domain controller in a new forest named `lab.test`.
- Configured `CLIENT01` to use `DC01` for DNS and joined it to `lab.test`.
- Signed in to `CLIENT01` with domain accounts.
- Created the `LabUsers` organizational unit, a regular user named `labuser`, and the global security group `Lab-Staff`.
- Added `labuser` to `Lab-Staff` and verified the group membership on `CLIENT01`.

## Validation

### Network connectivity

From `DC01`, confirmed successful pings to the gateway and client:

```powershell
ping 192.168.234.2
ping 192.168.234.129
