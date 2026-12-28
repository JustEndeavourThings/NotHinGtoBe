[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Enumeration checklist

> System, user, network and security checks for the first minutes on a host.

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
| `SeImpersonatePrivilege` | [Token impersonation](04-seimpersonate.md) |
| Special group membership | The pages in **Privileged groups** |
| Old system or missing patches | [Kernel exploits and old systems](15-kernel-exploits.md) |
| Third-party software | [Vulnerable services](16-vulnerable-services.md) |
| Nothing obvious | [Credential hunting](18-credential-hunting.md) |

---

Previous: [Tools](02-tools.md) | Next: [Token impersonation (SeImpersonate)](04-seimpersonate.md)
