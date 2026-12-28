[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Enumeration checklist

> System, user, network and security checks for the first minutes on a host.

**On this page:** [Why enumeration comes first](#why-enumeration-comes-first) · [Commands explained](#commands-explained) · [Reading the results](#reading-the-results) · [Tests](#tests) · [Where to look next](#where-to-look-next)

## Why enumeration comes first

Every later step depends on what you know about the host. The operating system version decides which vulnerabilities apply. The groups and privileges decide which attacks are possible. The services show which programs run with high rights. Repeat the checks after each new account, because another user sees different files and tasks.

## Commands explained

| Command | What it shows | What to look for |
|---|---|---|
| `whoami /all` | User, groups, privileges, integrity level | Special groups and strong privileges |
| `systeminfo` | Version, build, domain, updates, start time | Old build, few updates, long time since restart |
| `wmic qfe list brief` | Installed updates with dates | The date of the newest update |
| `ipconfig /all` | Network cards, DNS servers | A second network card means the host connects two networks |
| `arp -a` | Hosts that were contacted recently | Systems that administrators use from here |
| `route print` | Known networks | Networks that you could not see before |
| `netstat -ano` | Connections, ports, process IDs | Services that listen only on `127.0.0.1` |
| `tasklist /svc` | Processes with their services | Programs that are not part of Windows |
| `set` | Environment variables | `PATH`, home folders and passwords in variables |
| `query user` | Logged-on users | Whether an administrator is active now |
| `net accounts` | Password and lockout policy | Lockout limit before any password test |

## Reading the results

- **Processes:** `smss`, `csrss`, `winlogon`, `lsass` and `svchost` belong to Windows. `MsMpEng.exe` is Microsoft Defender. Focus on everything else.
- **PATH:** Windows searches these folders from left to right. A folder that users can write to, placed before the Windows folders, can lead to [DLL hijacking](19-dll-injection.md).
- **HOMEDRIVE:** a network drive here may show a share with files of other users.
- **Updates:** a missing update is only a lead. Compare the build number with the Microsoft advisory.
- **AppLocker rules:** read `PathConditions` (where), `UserOrGroupSid` (who) and `Action` (allow or deny). `S-1-1-0` is Everyone and `S-1-5-32-544` is the Administrators group.

Test one program against the active AppLocker policy like this:

```powershell
Get-AppLockerPolicy -Local | Test-AppLockerPolicy -Path C:\Windows\System32\cmd.exe -User Everyone
```

The answer is `Allowed`, `Denied` or `DeniedByDefault`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Collect basic information</b></summary>

**Goal:** Understand the host, the user and the defenses.

**Method:** Use built-in commands and save the output.

**Steps**

1. Check your identity, groups and privileges:

```cmd
whoami /all
```

2. Check the system and its patches:

```cmd
systeminfo
wmic qfe list brief
```

3. Check networks and connections:

```cmd
ipconfig /all
arp -a
route print
netstat -ano
```

4. Check users, groups and the password policy:

```cmd
net user
net localgroup
net localgroup administrators
net accounts
query user
```

5. Check running processes with their services, and environment variables:

```cmd
tasklist /svc
set
```

</details>

<details>
<summary><b>Test 2: Check security controls</b></summary>

**Goal:** Learn which protections are active.

**Method:** Read the Defender and AppLocker settings.

**Steps**

1. Read the Defender state:

```powershell
Get-MpComputerStatus | Select RealTimeProtectionEnabled,AntivirusEnabled,IsTamperProtected
```

2. Read the AppLocker rules:

```powershell
Get-AppLockerPolicy -Effective | Select -ExpandProperty RuleCollections
```

3. Do not turn protections off. Ask the client if a control blocks an agreed test.

</details>

<details>
<summary><b>Test 3: Check local services and named pipes</b></summary>

**Goal:** Find services that only the local host can reach.

**Method:** Compare listening ports with processes and read pipe permissions.

**Steps**

1. Look for ports on `127.0.0.1` in `netstat -ano`, then match the process ID with `tasklist`.
2. List the pipes and check one:

```cmd
pipelist.exe /accepteula
accesschk.exe /accepteula -w \pipe\PIPE_NAME -v
```

3. Report pipes of privileged processes that `Everyone` can write to.

</details>

## Where to look next

| Result | Page |
|---|---|
| `SeImpersonatePrivilege` | [Token impersonation](05-seimpersonate.md) |
| Special group membership | The pages in **Privileged groups** |
| Old system or missing patches | [Kernel exploits and old systems](16-kernel-exploits.md) |
| Third-party software | [Vulnerable services](18-vulnerable-services.md) |
| Nothing obvious | [Credential hunting](20-credential-hunting.md) |

---

Previous: [Tools](02-tools.md) | Next: [Processes, tokens and named pipes](04-processes-pipes.md)
