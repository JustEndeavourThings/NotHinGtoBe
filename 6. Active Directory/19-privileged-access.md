[Home](../README.md) / [Active Directory](README.md) / Active Directory: Lateral movement

# Privileged access: RDP, WinRM and SQL Server

| Reference | Details |
|---|---|
| **Summary** | Normal users have remote access rights to servers and workstations. |
| **Impact** | Movement between hosts and access to more credentials. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-250](https://cwe.mitre.org/data/definitions/250.html) |
| **Tools** | BloodHound, PowerView, evil-winrm, PowerUpSQL |
| **Remediation** | Limit remote access to administration groups and hosts. |
| **Practice** | 5 step-by-step tests |

**On this page:** [BloodHound names](#bloodhound-names) · [Why it matters](#why-it-matters) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## BloodHound names

| Edge | Access |
|---|---|
| `AdminTo` | Local administrator |
| `CanRDP` | Remote Desktop |
| `CanPSRemote` | PowerShell Remoting (WinRM) |
| `SQLAdmin` | SQL Server administrator |

## Why it matters

A user does not need administrator rights to be useful on another host. Remote Desktop or PowerShell access is enough to read files, look for passwords and test local weaknesses. Such rights are often given to a large group for one project and never removed.

| Method | Port | Needed right |
|---|---|---|
| RDP | 3389 | Remote Desktop Users |
| WinRM | 5985 (HTTP), 5986 (HTTPS) | Remote Management Users or administrator |
| WMI | 135 and high ports | Administrator |
| SQL Server | 1433 | Login on the database |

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

4. If the result shows `SeImpersonatePrivilege`, see [Token impersonation](../5.%20Windows%20Privilege%20Escalation/README.md).

</details>

<details>
<summary><b>Test 4: Run commands on several hosts</b></summary>

**Goal:** Confirm PowerShell access to agreed hosts.

**Method:** Use a session for several commands, or one direct command.

**Steps**

1. Run one command on two hosts:

```powershell
Invoke-Command -ComputerName HOST01,HOST02 -Credential $cred -ScriptBlock { hostname; whoami }
```

2. Keep a session open, use it and close it:

```powershell
$s = New-PSSession -ComputerName HOST01 -Credential $cred
Invoke-Command -Session $s -ScriptBlock { Get-Process | Select -First 3 }
Remove-PSSession $s
```

3. If WinRM is off, do not turn it on with `Enable-PSRemoting` without approval, because it changes the host.

</details>

<details>
<summary><b>Test 5: Find hosts with administrator access</b></summary>

**Goal:** List hosts where your account is a local administrator.

**Method:** Try a harmless administrator action on each host.

**Steps**

1. With PowerView. This contacts every computer:

```powershell
Find-LocalAdminAccess
```

2. With WMI for one host:

```powershell
Get-WmiObject Win32_OperatingSystem -ComputerName HOST01 | Select CSName,Version
```

3. An answer means that the account may use WMI on that host.

</details>

## Reading the results

- In PowerUpSQL, `IsSysadmin : Yes` means full control of the database server.
- `Access is denied` can also mean that UAC limits a local account over the network. The built-in administrator is normally not limited.
- WinRM access that works for a normal user is worth a separate finding.

## Mitigation

- Remove **Domain Users** from remote access groups.
- Use jump hosts and tiers for administration.
- Run SQL Server with a low-privilege account and keep `xp_cmdshell` off.

---

Previous: [DCSync](18-dcsync.md) | Next: [Kerberos double hop problem](20-double-hop.md)
