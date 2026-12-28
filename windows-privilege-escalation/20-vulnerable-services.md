[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: System weaknesses

# Vulnerable services

| Reference | Details |
|---|---|
| **Summary** | Installed software with known flaws runs with high rights. |
| **Impact** | Escalation to `SYSTEM` on a fully patched Windows host. |
| **Typical severity** | High |
| **CWE** | [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html), [CWE-78](https://cwe.mitre.org/data/definitions/78.html) |
| **Tools** | Get-Package, netstat, searchsploit |
| **Remediation** | Keep an inventory of software and update or remove old programs. |
| **Practice** | 2 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

Backup, VPN and management programs often run a service as `SYSTEM`. A flaw in that service affects the whole host. One example is Druva inSync 6.6.3, whose local service on port 6064 accepted commands from any user.

## Why it works

A fully updated Windows host can still run old software from other vendors. Windows Update does not cover these programs. Their services often run as `SYSTEM` and trust every local user. Another common flaw is a program folder that normal users can write to. Docker Desktop before version 2.1.0.1 (CVE-2019-15752) started a file from such a folder.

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

## Reading the results

| Question | Why it matters |
|---|---|
| Which account runs the service? | Only a privileged account leads to escalation |
| Is the port local or public? | A public port is also a remote risk |
| Does the version match the advisory? | Similar version numbers are a common mistake |
| Can users write to its folders? | A file could be replaced without any known vulnerability |

<details>
<summary><b>Test 2: Example: Druva inSync 6.6.3</b></summary>

**Goal:** See how one old program leads to `SYSTEM` (CVE-2020-5752).

**Method:** The client service runs as `SYSTEM` and listens on local port 6064. It should start only programs from its own folder, but `..\` in the path leads out of that folder to `cmd.exe`. Use a lab host.

**Steps**

1. Confirm the program, port and service:

```powershell
netstat -ano | findstr 6064
Get-Process -Id PID
Get-Service | Where-Object DisplayName -like 'Druva*'
```

2. Compare the results:

| Item | Expected value |
|---|---|
| Version | 6.6.3 |
| Service | `inSyncCPHService` |
| Process | `inSyncCPHwnet64` |
| Address | `127.0.0.1:6064`, so only local users can reach it |

3. Find the public proof of concept and read it:

```bash
searchsploit druva insync
```

4. Understand the four parts that it sends: a fixed header, the request type, the length of the command and the command itself. The variable `$cmd` holds the command.
5. Change `$cmd` so that it only writes the account name to a file. Do not create users:

```powershell
$cmd = 'whoami > C:\Users\Public\proof.txt'
```

6. Run the script and read `proof.txt`. It should contain `nt authority\system`. The numbers on the screen are only the sizes of the sent parts.
7. Delete the script and the file.

</details>

## Mitigation

- Keep a software inventory with an owner for each program.
- Allow only approved programs.
- Update or remove old software.

---

Previous: [Kernel exploits](19-kernel-exploits.md) | Next: [DLL injection and hijacking](21-dll-injection.md)
