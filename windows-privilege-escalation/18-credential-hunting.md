[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Credentials

# Credential hunting

| Reference | Details |
|---|---|
| **Summary** | Passwords and keys stored in files, history and system settings. |
| **Impact** | Access to further accounts and systems. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-312](https://cwe.mitre.org/data/definitions/312.html), [CWE-522](https://cwe.mitre.org/data/definitions/522.html) |
| **Tools** | findstr, Get-ChildItem, Snaffler |
| **Remediation** | Store secrets in a password manager or vault and scan for exposed files. |
| **Practice** | 3 step-by-step tests |

## Common places

| Place | Content |
|---|---|
| `web.config`, `*.ini`, `*.xml` | Application and database logins |
| `Unattend.xml`, `sysprep.inf` | Installation passwords |
| `ConsoleHost_history.txt` | PowerShell commands |
| Winlogon registry key | Automatic logon |
| `*.kdbx`, `*.ppk`, `id_rsa` | Password databases and keys |
| `*.vhdx`, `*.vmdk` | Virtual disks with system files |
| Sticky Notes `plum.sqlite` | Personal notes |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Search files for passwords</b></summary>

**Goal:** Find stored credentials.

**Method:** Search text and file names in user, web and shared folders.

**Steps**

1. Search file contents:

```cmd
findstr /SIM /C:"password" *.txt *.ini *.cfg *.config *.xml
```

2. Search file names:

```powershell
Get-ChildItem C:\ -Recurse -Include *.rdp,*.config,*.vnc,*.cred,*.kdbx,*.ppk -ErrorAction Ignore
```

3. Search shares:

```cmd
Snaffler.exe -s -o snaffler.log
```

4. Mask passwords in your report.

</details>

<details>
<summary><b>Test 2: Read PowerShell history</b></summary>

**Goal:** Find passwords in earlier commands.

**Method:** Read the history file of each user you can access.

**Steps**

1. Read your own file:

```powershell
Get-Content (Get-PSReadLineOption).HistorySavePath
```

2. Read others where permissions allow:

```powershell
Get-ChildItem C:\Users\*\AppData\Roaming\Microsoft\Windows\PowerShell\PSReadLine\ConsoleHost_history.txt -ErrorAction Ignore | Get-Content
```

</details>

<details>
<summary><b>Test 3: Read Sticky Notes</b></summary>

**Goal:** Find passwords that users saved as notes.

**Method:** Query the database of the app.

**Steps**

1. Copy the three `plum.sqlite*` files from this folder:

```
%LOCALAPPDATA%\Packages\Microsoft.MicrosoftStickyNotes_8wekyb3d8bbwe\LocalState\
```

2. Open them with DB Browser for SQLite and run:

```sql
SELECT Text FROM Note;
```

3. Without the program, use `strings plum.sqlite-wal`.

</details>

## Mitigation

- Give staff a password manager.
- Use managed service accounts instead of passwords in files.
- Scan shares for secrets regularly.

---

Previous: [DLL injection and hijacking](17-dll-injection.md) | Next: [Saved credentials](19-saved-credentials.md)
