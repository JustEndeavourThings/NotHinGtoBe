[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: User privileges

# SeImpersonate and SeAssignPrimaryToken

| Reference | Details |
|---|---|
| **Summary** | A service account can act as a more privileged user that connects to it. |
| **Impact** | Escalation from a service account, such as IIS or SQL Server, to `SYSTEM`. |
| **Typical severity** | High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | PrintSpoofer, RoguePotato, JuicyPotato |
| **Remediation** | Run services with accounts that do not need this privilege, and disable the Print Spooler where it is not used. |
| **Practice** | 1 step-by-step test |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Tool options explained](#tool-options-explained) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

Service accounts often hold `SeImpersonatePrivilege`. If such an account can make a `SYSTEM` process connect to it, it can use the received token to run commands as `SYSTEM`. "Potato" tools and PrintSpoofer create this connection.

| Tool | Typical systems |
|---|---|
| JuicyPotato | Up to Windows Server 2016 and Windows 10 version 1803 |
| RoguePotato | Windows 10 version 1809, Server 2019 and later |
| PrintSpoofer | Windows 10 and Server 2016 or 2019 with the Print Spooler running |

## Why it works

A web or database server must act for the user who connects, so Windows gives service accounts `SeImpersonatePrivilege`. IIS, SQL Server and Jenkins are common examples.

1. An attacker gains commands as the service account, for example through a web shell or `xp_cmdshell`.
2. A tool makes a `SYSTEM` process connect to a pipe or port that the attacker controls.
3. The connection carries a `SYSTEM` token.
4. The service account is allowed to use that token, so it starts a new program as `SYSTEM`.

## Tool options explained

| Tool | Option | Meaning |
|---|---|---|
| JuicyPotato | `-l` | Local port for the COM server |
| JuicyPotato | `-p` | Program to start |
| JuicyPotato | `-a` | Arguments for the program |
| JuicyPotato | `-t *` | Try both Windows functions that create a process with a token |
| PrintSpoofer | `-c` | Command to run |
| PrintSpoofer | `-i` | Use the current terminal |

The two functions need different privileges. `CreateProcessWithTokenW` needs `SeImpersonatePrivilege`. `CreateProcessAsUser` needs `SeAssignPrimaryTokenPrivilege`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Escalate from a service account</b></summary>

**Goal:** Prove that a service account can become `SYSTEM`.

**Method:** Confirm the privilege, then run one harmless command as `SYSTEM`.

**Steps**

1. Confirm the privilege:

```cmd
whoami /priv
```

2. On a SQL Server, check it through `xp_cmdshell`:

```
enable_xp_cmdshell
xp_cmdshell whoami /priv
```

3. Check that the Print Spooler is running:

```cmd
sc query Spooler
```

4. Run one command:

```cmd
PrintSpoofer64.exe -i -c "cmd /c whoami"
```

5. Record the result. Turn `xp_cmdshell` off if you turned it on.

</details>

## Reading the results

- `nt authority\system` in the output proves the escalation.
- No connection often means that the wrong tool was chosen for the Windows version, or that the Print Spooler is off.
- If the privilege is missing on a service account, someone may have hardened the service. Record that as positive.

## Mitigation

- Use managed or virtual service accounts with low rights.
- Remove the privilege from accounts that do not need it.
- Disable the Print Spooler on servers that do not print.
- Send an alert when a service account starts `cmd.exe` or `powershell.exe`.

---

Previous: [Windows privileges overview](06-privileges-overview.md) | Next: [SeDebugPrivilege](08-sedebug.md)
