[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: System weaknesses

# Vulnerable third-party services

| Reference | Details |
|---|---|
| **Summary** | Installed software with known flaws runs with high rights. |
| **Impact** | Escalation to `SYSTEM` on a fully patched Windows host. |
| **Typical severity** | High |
| **CWE** | [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html), [CWE-78](https://cwe.mitre.org/data/definitions/78.html) |
| **Tools** | Get-Package, netstat, searchsploit |
| **Remediation** | Keep an inventory of software and update or remove old programs. |
| **Practice** | 1 step-by-step test |

## What it is

Backup, VPN and management programs often run a service as `SYSTEM`. A flaw in that service affects the whole host. One example is Druva inSync 6.6.3, whose local service on port 6064 accepted commands from any user.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Review installed software</b></summary>

**Goal:** Find programs with known vulnerabilities.

**Method:** List programs, versions and local services, then compare them with advisories.

**Steps**

1. List the programs without `wmic product`, which can start repairs:

```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*,HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\* | Select DisplayName,DisplayVersion | Sort DisplayName
```

2. Match local ports with processes and services:

```powershell
netstat -ano | findstr LISTENING
Get-Process -Id PID
Get-CimInstance Win32_Service | Where-Object ProcessId -eq PID | Select Name,StartName,PathName
```

3. Search for public vulnerabilities:

```bash
searchsploit PRODUCT VERSION
```

4. Read a public proof of concept fully. Replace its command with `whoami`, and do not create accounts on client systems.

</details>

## Mitigation

- Keep a software inventory with an owner for each program.
- Allow only approved programs.
- Update or remove old software.

---

Previous: [Kernel exploits and old systems](15-kernel-exploits.md) | Next: [DLL injection and hijacking](17-dll-injection.md)
