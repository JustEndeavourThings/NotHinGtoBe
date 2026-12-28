[Home](../README.md) / [Active Directory](README.md) / Active Directory: Enumeration

# PowerView reference

> PowerView functions grouped by task.

**On this page:** [Load the script](#load-the-script) · [Domain and policy](#domain-and-policy) · [Users, groups and computers](#users-groups-and-computers) · [Rights](#rights) · [One host](#one-host) · [The whole domain](#the-whole-domain) · [Trusts and tickets](#trusts-and-tickets) · [Helper functions](#helper-functions) · [Examples](#examples)

## Load the script

Dot sourcing runs a script in the present session, so that its functions stay available. The space between the two dots is important:

```powershell
. .\PowerView.ps1
```

`Import-Module .\PowerView.ps1` gives the same result. If you only run `.\PowerView.ps1`, the functions are gone when the script ends.

Older versions use names such as `Get-NetUser`. Newer versions use `Get-DomainUser`, and most old names still work.

## Domain and policy

| Function | Older name | Result |
|---|---|---|
| `Get-Domain` | `Get-NetDomain` | Domain object |
| `Get-DomainController` | `Get-NetDomainController` | Domain controllers |
| `Get-DomainSID` | | SID of the domain |
| `Get-Forest` | `Get-NetForest` | Forest information |
| `Get-ForestDomain` | `Get-NetForestDomain` | All domains in the forest |
| `Get-DomainPolicy` | | Password and Kerberos policy |
| `Get-DomainGPO` | `Get-NetGPO` | Group Policy Objects |
| `Get-DomainOU` | `Get-NetOU` | Organizational units |

## Users, groups and computers

| Function | Older name | Result |
|---|---|---|
| `Get-DomainUser` | `Get-NetUser` | Users. `-SPN` shows service accounts |
| `Get-DomainGroup` | `Get-NetGroup` | Groups |
| `Get-DomainGroupMember` | `Get-NetGroupMember` | Members. `-Recurse` includes nested groups |
| `Get-DomainComputer` | `Get-NetComputer` | Computers |
| `Get-DomainFileServer` | | Likely file servers |
| `Get-DomainDFSShare` | | Distributed file shares |

## Rights

| Function | Result |
|---|---|
| `Get-DomainObjectAcl` | Rights on an object. `-ResolveGUIDs` shows readable names |
| `Find-InterestingDomainAcl` | Rights held by accounts that are not built-in. Older name: `Invoke-ACLScanner` |

## One host

| Function | Result |
|---|---|
| `Get-NetLocalGroup` | Local groups |
| `Get-NetLocalGroupMember` | Members of a local group |
| `Get-NetShare` | Shares |
| `Get-NetSession` | Network sessions |
| `Test-AdminAccess` | Whether you are an administrator there |

## The whole domain

These functions contact many computers and are easy to detect.

| Function | Result |
|---|---|
| `Find-DomainUserLocation` | Where chosen users are logged in |
| `Find-DomainShare` | Shares that you can reach |
| `Find-InterestingDomainShareFile` | Files with interesting names |
| `Find-LocalAdminAccess` | Hosts where you are an administrator |

## Trusts and tickets

| Function | Older name | Result |
|---|---|---|
| `Get-DomainTrust` | `Get-NetDomainTrust` | Trusts of the domain |
| `Get-ForestTrust` | `Get-NetForestTrust` | Trusts of the forest |
| `Get-DomainTrustMapping` | | All trusts that can be reached |
| `Get-DomainForeignUser` | | Users in groups of another domain |
| `Get-DomainForeignGroupMember` | | Groups with members from another domain |
| `Get-DomainSPNTicket` | | Service ticket for one SPN |

## Helper functions

| Function | Result |
|---|---|
| `ConvertTo-SID` | Name to SID |
| `Convert-SidToName` | SID to name |
| `Export-PowerViewCSV` | Save results as CSV |

## Examples

Service accounts with their groups:

```powershell
Get-DomainUser -SPN | Select samaccountname,serviceprincipalname,memberof
```

Users with a description:

```powershell
Get-DomainUser | Where-Object description | Select samaccountname,description
```

Computers with their operating system:

```powershell
Get-DomainComputer | Select dnshostname,operatingsystem | Sort operatingsystem
```

The original project is no longer updated. SharpView offers similar functions as a program.

---

Previous: [Credentialed enumeration](09-credentialed-enumeration.md) | Next: [Living off the land: built-in tools and LDAP filters](11-built-in-tools.md)
