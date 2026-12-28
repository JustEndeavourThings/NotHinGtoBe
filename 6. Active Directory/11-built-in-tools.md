[Home](../README.md) / [Active Directory](README.md) / Active Directory: Enumeration

# Living off the land: built-in tools and LDAP filters

> Domain queries with commands that are part of Windows.

**On this page:** [Why use them](#why-use-them) · [Host](#host) · [net](#net) · [WMI](#wmi) · [LDAP filters](#ldap-filters) · [Tests](#tests) · [PowerShell notes](#powershell-notes)

## Why use them

Sometimes no tools may be copied, or the client wants to know what a normal user can see. Windows already has everything that is needed for basic questions.

## Host

| Command | Result |
|---|---|
| `hostname`, `ver` | Name and version |
| `set` | Environment variables, such as the domain and logon server |
| `qwinsta` | Logged-on users |
| `netsh advfirewall show allprofiles` | Firewall state |
| `sc query windefend` | Defender service |
| `arp -a`, `route print` | Neighbors and networks |

## net

| Command | Result |
|---|---|
| `net accounts /domain` | Password policy |
| `net group /domain` | Domain groups |
| `net group "Domain Admins" /domain` | Members of the group |
| `net group "domain computers" /domain` | Computers in the domain |
| `net user USER /domain` | Details of a user |
| `net localgroup administrators /domain` | Administrators group of the domain |
| `net view /domain` | Computers that are visible |
| `net share` | Local shares |

Defenders should watch both `net.exe` and `net1.exe`, because they do the same.

## WMI

| Command | Result |
|---|---|
| `wmic computersystem get Name,Domain,Username,Roles /format:List` | Host and role |
| `wmic process list /format:list` | Processes |
| `wmic ntdomain list /format:list` | Domain, domain controller and trusts |
| `wmic useraccount list /format:list` | Accounts that used this host |
| `wmic group list /format:list` | Groups |
| `wmic sysaccount list /format:list` | System accounts |

New Windows versions no longer include `wmic`. Use `Get-CimInstance Win32_ComputerSystem` and similar commands there.

## LDAP filters

A filter has the form `(attribute=value)`. Combine conditions like this:

| Sign | Meaning | Example |
|---|---|---|
| `&` | All must match | `(&(objectClass=user)(adminCount=1))` |
| `\|` | One must match | `(\|(name=a*)(name=b*))` |
| `!` | Must not match | `(!(description=*))` |

Some attributes store several settings in one number. A matching rule compares single bits:

| Rule | Meaning |
|---|---|
| `1.2.840.113556.1.4.803` | All given bits are set |
| `1.2.840.113556.1.4.804` | At least one bit is set |
| `1.2.840.113556.1.4.1941` | Follow nested groups |

| Value of `userAccountControl` | Meaning |
|---|---|
| 2 | Account is disabled |
| 32 | No password required |
| 128 | Password stored with reversible encryption |
| 8192 | Domain controller |
| 65536 | Password never expires |
| 524288 | Unconstrained delegation |
| 4194304 | No Kerberos pre-authentication |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Query the directory with dsquery</b></summary>

**Goal:** Answer common questions without extra tools.

**Method:** Use `dsquery *` with a filter. The tool exists on hosts with the directory role or administration tools.

**Steps**

1. List users and computers:

```cmd
dsquery user
dsquery computer
```

2. Find disabled accounts that once had high rights:

```cmd
dsquery * -filter "(&(objectCategory=person)(objectClass=user)(userAccountControl:1.2.840.113556.1.4.803:=2)(adminCount=1))" -limit 5 -attr sAMAccountName description
```

3. Find accounts whose password never expires:

```cmd
dsquery * -filter "(&(objectCategory=person)(userAccountControl:1.2.840.113556.1.4.803:=65536))" -attr sAMAccountName
```

`-limit` sets the number of results and `-attr` chooses the attributes to show.

</details>

<details>
<summary><b>Test 2: Scan a small network with PowerShell</b></summary>

**Goal:** Check reachability when no scanner is available.

**Method:** Use a ping loop and one connection for each port.

**Steps**

1. Find hosts:

```powershell
1..254 | ForEach-Object { if (Test-Connection "192.0.2.$_" -Count 1 -Quiet) { "192.0.2.$_" } }
```

2. Check ports of one host:

```powershell
foreach ($p in 22,80,135,139,389,445,3389,5985) { if ((Test-NetConnection HOST01 -Port $p -WarningAction SilentlyContinue).TcpTestSucceeded) { "Port $p is open" } }
```

</details>

## PowerShell notes

- **Execution policy** prevents scripts from being started by accident. Microsoft does not treat it as a security boundary.
- **Script block logging** saves the text of scripts in event 4104. Defenders should turn it on.
- **PowerShell 2.0** has no such logging, so it should be removed. Event 400 with `EngineVersion=2.0` shows that someone used it.

---

Previous: [PowerView reference](10-powerview-reference.md) | Next: [How Kerberos works](12-kerberos-explained.md)
