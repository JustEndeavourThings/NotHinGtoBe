[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: User privileges

# SeDebugPrivilege

| Reference | Details |
|---|---|
| **Summary** | The user can read and control processes that belong to other users. |
| **Impact** | Disclosure of credentials from process memory and command execution as `SYSTEM`. |
| **Typical severity** | High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-522](https://cwe.mitre.org/data/definitions/522.html) |
| **Tools** | ProcDump, Mimikatz |
| **Remediation** | Remove the privilege from developers and support staff, and enable LSA protection. |
| **Practice** | 1 step-by-step test |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Commands explained](#commands-explained) · [Tests](#tests) · [Reading the results](#reading-the-results) · [From SeDebugPrivilege to SYSTEM](#from-sedebugprivilege-to-system) · [Mitigation](#mitigation)

## What it is

`SeDebugPrivilege` is for debugging system parts. An account that has it can read the memory of LSASS, which holds logon secrets.

## Why it works

Windows protects processes of other users with a DACL. `SeDebugPrivilege` skips that check. LSASS is the most valuable target, because it holds the secrets of users who are logged on. Developers sometimes receive the privilege through the Group Policy setting **Debug programs**, without being local administrators.

The privilege shows only in an elevated terminal. If it is missing, open the terminal with **Run as administrator** and check again.

## Commands explained

| Command | Meaning |
|---|---|
| `procdump -ma lsass.exe FILE` | Write a full copy of the process memory to a file |
| `log` | Save the Mimikatz output to a text file |
| `sekurlsa::minidump PATH` | Read from a dump instead of the live system |
| `sekurlsa::logonpasswords` | Show the logon secrets in the dump |

With a graphical session, Task Manager can do the same: **Details**, right-click `lsass.exe`, **Create dump file**.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Confirm access to protected processes</b></summary>

**Goal:** Prove that the user can read privileged process memory.

**Method:** Create a memory dump of LSASS and read it on your own machine.

**Steps**

1. Confirm the privilege with `whoami /priv`.
2. Get approval. The dump contains real credentials.
3. Create the dump:

```cmd
procdump.exe -accepteula -ma lsass.exe lsass.dmp
```

4. Move it over an encrypted channel and read it on an isolated machine:

```
sekurlsa::minidump lsass.dmp
sekurlsa::logonpasswords
```

5. Report account names only. Delete the dump from both machines.

If security software blocks the dump, record that as a positive result.

</details>

## Reading the results

| Section | Content |
|---|---|
| `msv` | NTLM hash. It can be used for pass-the-hash |
| `wdigest` | Clear text password on old systems. `(null)` is normal on current ones |
| `kerberos` | Kerberos keys and tickets |

If Mimikatz answers with error `0x00000002`, it did not find the file. Give the full path to the dump.

## From SeDebugPrivilege to SYSTEM

The privilege also allows a new process to be started as the child of a `SYSTEM` process, such as `winlogon.exe`. The child inherits the token of its parent. A dump is normally enough evidence, so use this only when the client asks for proof of command execution.

## Mitigation

- Give the privilege only to accounts that need it, for a limited time.
- Turn on LSA protection (`RunAsPPL`) and Credential Guard.
- Alert on processes that open LSASS.

---

Previous: [SeImpersonate and SeAssignPrimaryToken](07-seimpersonate.md) | Next: [SeTakeOwnershipPrivilege](09-setakeownership.md)
