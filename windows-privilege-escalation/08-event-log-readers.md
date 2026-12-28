[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Privileged groups

# Event Log Readers

| Reference | Details |
|---|---|
| **Summary** | Group members can read passwords that appear in logged command lines. |
| **Impact** | Disclosure of credentials used in scripts and commands. |
| **Typical severity** | Medium |
| **CWE** | [CWE-532](https://cwe.mitre.org/data/definitions/532.html) |
| **Tools** | wevtutil, Get-WinEvent |
| **Remediation** | Do not pass passwords on the command line. |
| **Practice** | 1 step-by-step test |

## What it is

When command-line logging is on, event 4688 records each new process with its arguments. Commands such as `net use /user:NAME PASSWORD` then store a password in the log.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Search logs for credentials</b></summary>

**Goal:** Find passwords in process events.

**Method:** Filter the log for `/user`.

**Steps**

1. Confirm membership:

```cmd
net localgroup "Event Log Readers"
```

2. Search the Security log:

```cmd
wevtutil qe Security /rd:true /f:text | findstr "/user"
```

3. Read the PowerShell log too:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-PowerShell/Operational" | Where-Object Message -match "password" | Select -First 20 TimeCreated,Message
```

Reading the Security log with `Get-WinEvent` can need more rights than `wevtutil`.

</details>

## Mitigation

- Use credential managers or managed service accounts in scripts.
- Keep command-line logging on, but limit who can read the logs.
- Change any password found in a log.

---

Previous: [Backup Operators](07-backup-operators.md) | Next: [DnsAdmins](09-dnsadmins.md)
