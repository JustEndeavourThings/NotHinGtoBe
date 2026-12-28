[Home](../README.md) / [Active Directory](README.md) / Active Directory: Lateral movement

# Privileged access (RDP, WinRM, SQL)

| Reference | Details |
|---|---|
| **Summary** | Normal users have remote access rights to servers and workstations. |
| **Impact** | Movement between hosts and access to more credentials. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-250](https://cwe.mitre.org/data/definitions/250.html) |
| **Tools** | BloodHound, PowerView, evil-winrm, PowerUpSQL |
| **Remediation** | Limit remote access to administration groups and hosts. |
| **Practice** | 3 step-by-step tests |

## BloodHound names

| Edge | Access |
|---|---|
| `AdminTo` | Local administrator |
| `CanRDP` | Remote Desktop |
| `CanPSRemote` | PowerShell Remoting (WinRM) |
| `SQLAdmin` | SQL Server administrator |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Find remote access rights</b></summary>

**Goal:** List hosts that a normal user can reach.

**Method:** Read the local groups of the hosts and the BloodHound edges.

**Steps**

1. Read the groups with PowerView:

```powershell
Get-NetLocalGroupMember -ComputerName HOST01 -GroupName "Remote Desktop Users"
Get-NetLocalGroupMember -ComputerName HOST01 -GroupName "Remote Management Users"
```

2. In BloodHound, search for users with WinRM access:

```
MATCH p=(u:User)-[:MemberOf*1..]->(:Group)-[:CanPSRemote]->(c:Computer) RETURN p
```

3. Change `CanPSRemote` to `CanRDP` or `SQLAdmin` for the other types.
4. Report hosts where the whole **Domain Users** group has access.

</details>

<details>
<summary><b>Test 2: Open a WinRM session</b></summary>

**Goal:** Confirm access with a harmless command.

**Method:** Use Windows or Linux.

**Steps**

1. From Windows. A dialog asks for the password:

```powershell
$cred = Get-Credential
Enter-PSSession -ComputerName HOST01 -Credential $cred
hostname
```

2. From Linux:

```bash
evil-winrm -i HOST_IP -u USER
```

</details>

<details>
<summary><b>Test 3: Check SQL Server administrator rights</b></summary>

**Goal:** Show that a database login gives command execution.

**Method:** Find the instances, log in and run one command.

**Steps**

1. Find instances in the domain:

```powershell
Import-Module .\PowerUpSQL.ps1
Get-SQLInstanceDomain
```

2. Log in from Linux:

```bash
mssqlclient.py example.local/USER@HOST_IP -windows-auth
```

3. With approval, turn on the feature and run one command:

```
enable_xp_cmdshell
xp_cmdshell whoami /priv
disable_xp_cmdshell
```

4. If the result shows `SeImpersonatePrivilege`, see [Token impersonation](../windows-privilege-escalation/README.md).

</details>

## Mitigation

- Remove **Domain Users** from remote access groups.
- Use jump hosts and tiers for administration.
- Run SQL Server with a low-privilege account and keep `xp_cmdshell` off.

---

Previous: [DCSync](12-dcsync.md) | Next: [Kerberos double hop](14-double-hop.md)
