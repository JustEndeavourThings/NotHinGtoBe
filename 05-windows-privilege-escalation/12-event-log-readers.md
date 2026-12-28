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

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Commands explained](#commands-explained) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

When command-line logging is on, event 4688 records each new process with its arguments. Commands such as `net use /user:NAME PASSWORD` then store a password in the log.

## Why it works

Many companies turn on command-line logging to find attacks. The log then also contains every password that an administrator typed as an argument. A member of this group does not need administrator rights to read it, so the log becomes a password store.

## Commands explained

| Option of `wevtutil` | Meaning |
|---|---|
| `qe Security` | Query events in the Security log |
| `/rd:true` | Newest events first |
| `/f:text` | Print as text instead of XML |
| `/r:HOST /u:USER /p:PASSWORD` | Read a remote host. The password is then visible in that command line too |

Useful search words are `/user`, `/pass`, `-p` and `cmdkey`. In event 4688, the command line is the ninth value, `Properties[8]` in PowerShell.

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

## Reading the results

A line such as `net use T: \\HOST\share /user:NAME PASSWORD` shows three things: a target host, an account and its password. Check the date of the event before you test the login, because the password may have changed.

The PowerShell **Operational** log can often be read by normal users. If script block logging is on, it holds the full text of scripts.

## Mitigation

- Use credential managers or managed service accounts in scripts.
- Keep command-line logging on, but limit who can read the logs.
- Change any password found in a log.

---

Previous: [Backup Operators](11-backup-operators.md) | Next: [DnsAdmins](13-dnsadmins.md)
