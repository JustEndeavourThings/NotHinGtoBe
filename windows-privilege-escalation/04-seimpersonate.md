[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: User privileges

# Token impersonation (SeImpersonate)

| Reference | Details |
|---|---|
| **Summary** | A service account can act as a more privileged user that connects to it. |
| **Impact** | Escalation from a service account, such as IIS or SQL Server, to `SYSTEM`. |
| **Typical severity** | High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | PrintSpoofer, RoguePotato, JuicyPotato |
| **Remediation** | Run services with accounts that do not need this privilege, and disable the Print Spooler where it is not used. |
| **Practice** | 1 step-by-step test |

## What it is

Service accounts often hold `SeImpersonatePrivilege`. If such an account can make a `SYSTEM` process connect to it, it can use the received token to run commands as `SYSTEM`. "Potato" tools and PrintSpoofer create this connection.

| Tool | Typical systems |
|---|---|
| JuicyPotato | Up to Windows Server 2016 and Windows 10 version 1803 |
| RoguePotato | Windows 10 version 1809, Server 2019 and later |
| PrintSpoofer | Windows 10 and Server 2016 or 2019 with the Print Spooler running |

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

## Mitigation

- Use managed or virtual service accounts with low rights.
- Remove the privilege from accounts that do not need it.
- Disable the Print Spooler on servers that do not print.
- Send an alert when a service account starts `cmd.exe` or `powershell.exe`.

---

Previous: [Enumeration checklist](03-enumeration-checklist.md) | Next: [SeDebugPrivilege](05-sedebug.md)
