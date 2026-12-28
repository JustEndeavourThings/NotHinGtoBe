[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: System weaknesses

# Weak service and file permissions

| Reference | Details |
|---|---|
| **Summary** | Users can change programs, services or registry keys that run with high rights. |
| **Impact** | Escalation from a normal user to `SYSTEM`. |
| **Typical severity** | High |
| **CWE** | [CWE-732](https://cwe.mitre.org/data/definitions/732.html), [CWE-428](https://cwe.mitre.org/data/definitions/428.html) |
| **Tools** | SharpUp, AccessChk, icacls |
| **Remediation** | Allow only administrators to change service files, settings and registry keys. |
| **Practice** | 5 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Commands explained](#commands-explained) · [How an unquoted path is searched](#how-an-unquoted-path-is-searched) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

| Weakness | Example |
|---|---|
| Weak file permissions | A user can replace the service program |
| Weak service permissions | A user can change the service path |
| Unquoted path | `C:\Program Files\My App\app.exe` without quotation marks |
| Weak registry permissions | A user can change `ImagePath` |
| Writable startup program | A user can change a program that starts with Windows |

## Why it works

A Windows service has three parts that must all be protected: the program file, the service settings and the registry key that stores them. Windows starts the service with its own account, usually `SYSTEM`, and does not check who changed one of these parts. Software from other vendors causes most findings, because its installer sometimes sets wide permissions.

## Commands explained

| Command | Meaning |
|---|---|
| `icacls FILE` | Show who can read or change a file |
| `accesschk -quvcw SERVICE` | `q` no banner, `u` no errors, `v` details, `c` service, `w` only write access |
| `accesschk "USER" -kvuqsw KEY` | `k` registry key, `s` include subkeys |
| `sc.exe qc SERVICE` | Show path, account and start type |
| `sc.exe query SERVICE` | Show whether the service is running |

| `icacls` code | Meaning |
|---|---|
| `(F)` | Full control |
| `(M)` | Modify, which includes replacing the file |
| `(RX)` | Read and execute. This is normal for users |
| `(I)` | Inherited from the parent folder |

## How an unquoted path is searched

For the path `C:\Program Files\My App\app.exe` without quotation marks, Windows tries:

1. `C:\Program.exe`
2. `C:\Program Files\My.exe`
3. `C:\Program Files\My App\app.exe`

Normal users cannot write to `C:\` or `C:\Program Files` by default. The finding is therefore exploitable only when one of the folders has weak permissions.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Find weak services</b></summary>

**Goal:** List services that a normal user can change.

**Method:** Use a tool to find them, then confirm by hand.

**Steps**

1. Run the audit:

```cmd
SharpUp.exe audit
```

2. Check the program file. Look for `(F)`, `(M)` or `(W)` for `Users` or `Everyone`:

```cmd
icacls "C:\Program Files\App\service.exe"
```

3. Check the service rights:

```cmd
accesschk.exe /accepteula -quvcw SERVICE
```

4. Check the registry keys:

```cmd
accesschk.exe /accepteula "Users" -kvuqsw HKLM\SYSTEM\CurrentControlSet\Services
```

</details>

<details>
<summary><b>Test 2: Find unquoted service paths</b></summary>

**Goal:** Find paths where Windows may start a different program.

**Method:** List automatic services without quotation marks, then check for write access.

**Steps**

1. List them:

```powershell
Get-CimInstance Win32_Service | Where-Object { $_.PathName -notmatch '^"' -and $_.PathName -match ' .*\.exe' -and $_.PathName -notmatch 'C:\\Windows' } | Select Name,PathName,StartMode
```

2. Check whether a normal user can write to a folder in the path. Without write access it is only a hardening point.

</details>

<details>
<summary><b>Test 3: Prove a weak service</b></summary>

**Goal:** Show command execution as `SYSTEM`.

**Method:** Change the setting with approval and restore it.

**Steps**

1. Save the original file or path.
2. Set a harmless command, as shown in [Server Operators](13-server-operators.md).
3. Restart the service, record the result and restore everything.

</details>

<details>
<summary><b>Test 4: Review startup programs</b></summary>

**Goal:** Find startup programs that users can change.

**Method:** List them, then check file permissions.

**Steps**

1. List the programs:

```powershell
Get-CimInstance Win32_StartupCommand | Select Name,Command,Location,User
```

2. Check each file with `icacls`.

</details>

<details>
<summary><b>Test 5: Audit with PowerUp</b></summary>

**Goal:** Check services and common settings from PowerShell.

**Method:** Load the script and run all checks, then single checks.

**Steps**

1. Load the script. The leading dot makes its functions available in the session:

```powershell
. .\PowerUp.ps1
Invoke-AllChecks
```

2. Run single checks:

```powershell
Get-ModifiableServiceFile
Get-ModifiableService
Get-UnquotedService
```

Older versions name the last function `Get-ServiceUnquoted`.

3. Confirm each result with `icacls` and `accesschk`.

</details>

## Reading the results

| Result | Meaning |
|---|---|
| `SERVICE_ALL_ACCESS` for `Authenticated Users` | Any logged-on user controls the service |
| `SERVICE_CHANGE_CONFIG` | The user can change `binPath` |
| `KEY_ALL_ACCESS` on a service key | The user can change `ImagePath` |
| Startup entry under `HKLM\...\Run` | Runs at the logon of every user, with that user's rights |

A weak service still needs a restart. Check whether the user may start and stop it, or whether it starts with Windows.

## Mitigation

- Install programs in `Program Files` and keep the default permissions.
- Put service paths in quotation marks.
- Check permissions after each software installation.

---

Previous: [User Account Control (UAC)](14-user-account-control.md) | Next: [Kernel exploits and old systems](16-kernel-exploits.md)
