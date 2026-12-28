[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Legacy systems

# Windows desktop versions

| Reference | Details |
|---|---|
| **Summary** | Missing protections and known local exploits on Windows 7. |
| **Impact** | Escalation from a normal user to `SYSTEM` through a missing update. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html), [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | Windows Exploit Suggester, Sherlock |
| **Remediation** | Upgrade to a supported version, or isolate the computer. |
| **Practice** | 2 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [Windows 7 and Windows 10](#windows-7-and-windows-10) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

Windows 7 left normal support on 14 January 2020. It still runs in shops, factories and offices with old software.

## Windows 7 and Windows 10

| Feature | Windows 7 | Windows 10 |
|---|---|---|
| Microsoft Passport (login with a second factor) | No | Yes |
| BitLocker | Partial | Yes |
| Credential Guard | No | Yes |
| Remote Credential Guard | No | Yes |
| Device Guard | No | Yes |
| AppLocker | Partial | Yes |
| Windows Defender | Partial | Yes |
| Control Flow Guard | No | Yes |

Windows 10 left normal support on 14 October 2025, so it is now a legacy system too.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Compare updates with Windows Exploit Suggester</b></summary>

**Goal:** Find missing updates without a tool on the target.

**Method:** Copy the output of `systeminfo` and compare it on your own machine.

**Steps**

1. Save the output on the host:

```cmd
systeminfo > systeminfo.txt
```

2. On your machine, download the vulnerability list. It is saved as an Excel file with today's date:

```bash
python2 windows-exploit-suggester.py --update
```

3. Compare both files:

```bash
python2 windows-exploit-suggester.py --database DATABASE.xls --systeminfo systeminfo.txt
```

4. Remove results that only crash the system, need a browser or belong to another version.
5. Confirm the rest by hand.

The tool uses a list that ended in 2017. For newer systems, use WES-NG.

</details>

<details>
<summary><b>Test 2: Prove MS16-032 in a lab</b></summary>

**Goal:** Show that a normal user can become `SYSTEM`.

**Method:** The Secondary Logon service leaks a handle to one of its threads. The script uses it to take a `SYSTEM` token. This is a race between two threads, so the host needs at least two processor cores.

**Steps**

1. Check the number of processors in `systeminfo`.
2. Load the public PowerShell proof of concept and run it:

```powershell
Set-ExecutionPolicy Bypass -Scope Process
Import-Module .\Invoke-MS16-032.ps1
Invoke-MS16-032
```

3. A new window opens. Confirm it with `whoami`.
4. If it fails, run it again, because the timing can be wrong.
5. Close the window and delete the script.

</details>

## Reading the results

| Sign | Meaning |
|---|---|
| `[E]` | A public proof of concept exists |
| `[M]` | A Metasploit module exists |
| `[*]` | Missing update without a known exploit |

A long list is normal for a host with few updates. In the report, name the missing updates as one finding and prove only one example.

## Mitigation

- Plan the upgrade together with the client. A shop with hundreds of terminals needs more time than an office with one old computer.
- Until then, isolate the hosts and limit who can log in.

---

Previous: [Windows Server](30-windows-server.md) | Next: [Windows hardening](32-hardening.md)
