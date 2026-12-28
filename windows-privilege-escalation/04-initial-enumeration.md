[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Initial enumeration

> System, user, network and security checks for the first minutes on a host.

**On this page:** [Why enumeration comes first](#why-enumeration-comes-first) · [Commands explained](#commands-explained) · [Reading the results](#reading-the-results) · [What to find out](#what-to-find-out) · [Tests](#tests) · [Where to look next](#where-to-look-next) · [Reading the password policy](#reading-the-password-policy)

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
- **PATH:** Windows searches these folders from left to right. A folder that users can write to, placed before the Windows folders, can lead to [DLL hijacking](21-dll-injection.md).
- **HOMEDRIVE:** a network drive here may show a share with files of other users.
- **Updates:** a missing update is only a lead. Compare the build number with the Microsoft advisory.

## What to find out

| Data | Why it matters |
|---|---|
| Windows edition | A workstation and a server have different tools and roles |
| Version and build | Decides which exploits apply. A wrong exploit can crash the host |
| Services that run as `SYSTEM` | A weak one gives full control |
| Installed programs | Old versions and saved passwords |
| Users and groups | Administrators and special groups |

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

## Where to look next

| Result | Page |
|---|---|
| `SeImpersonatePrivilege` | [Token impersonation](07-seimpersonate.md) |
| Special group membership | The pages in **Privileged groups** |
| Old system or missing patches | [Kernel exploits and old systems](19-kernel-exploits.md) |
| Third-party software | [Vulnerable services](20-vulnerable-services.md) |
| Nothing obvious | [Credential hunting](22-credential-hunting.md) |

<details>
<summary><b>Test 2: List installed programs</b></summary>

**Goal:** Find software from other vendors.

**Method:** Read the uninstall keys in the registry.

**Steps**

1. Run:

```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | Where-Object DisplayName | Select DisplayName,DisplayVersion
```

2. Check FileZilla, PuTTY and similar programs for saved logins.
3. Avoid `wmic product` and `Win32_Product` on live hosts. They start a repair check of every installed package.

</details>

<details>
<summary><b>Test 3: See who is logged in</b></summary>

**Goal:** Learn whether other people are working on the host.

**Method:** List the sessions.

**Steps**

1. Run:

```cmd
query user
qwinsta
```

2. Read the session type:

| Session | Meaning |
|---|---|
| `console` | The user is at the computer or a virtual console |
| `rdp-tcp#N` | Remote Desktop session |
| `Disc` | Disconnected, but programs may still run |

3. Be careful while an administrator is active, and agree on a time with the client if needed.

</details>

## Reading the password policy

| Line in `net accounts` | Meaning |
|---|---|
| `Minimum password length: 0` | Empty passwords are allowed. Report it |
| `Lockout threshold: Never` | Password guessing is not stopped |
| `Length of password history maintained: None` | Old passwords can be used again |

---

Previous: [Situational awareness](03-situational-awareness.md) | Next: [Communication with processes](05-communication-with-processes.md)
