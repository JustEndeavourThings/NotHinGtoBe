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
| **Practice** | 5 step-by-step tests |

**On this page:** [Common places](#common-places) · [Why it works](#why-it-works) · [Commands explained](#commands-explained) · [What each place contains](#what-each-place-contains) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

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

## Why it works

People and programs need passwords every day, and the easiest place to keep one is a file. Developers write them in configuration files, administrators in scripts, and users in notes. Many of these files can be read by every user of the host. One password is often used in several places.

## Commands explained

| Option of `findstr` | Meaning |
|---|---|
| `/S` | Search subfolders |
| `/I` | Ignore upper and lower case |
| `/M` | Show only the file name |
| `/N` | Show the line number |
| `/C:"text"` | Search for this exact text |

## What each place contains

- **`web.config`**: the connection string of an IIS application, often with a database password. Search the whole disk, because old copies exist.
- **`Unattend.xml`**: answers for an automatic installation. The password is in clear text or Base64, which is only an encoding.
- **PowerShell history**: every typed command since PowerShell 5. Look for `-Password`, `/user:` and `/p:`.
- **Custom dictionary of Chrome**: users add an unknown word to remove the red line, and sometimes this word is a password.
- **`Export-Clixml` files**: a PowerShell credential that is encrypted for one user on one computer.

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

<details>
<summary><b>Test 4: Read a stored PowerShell credential</b></summary>

**Goal:** Show that a script file gives access to a password.

**Method:** Read the file as the same user on the same computer. DPAPI then decrypts it automatically.

**Steps**

1. Find scripts that contain `Import-Clixml`, and note the path of the XML file.
2. Load the credential:

```powershell
$credential = Import-Clixml -Path 'C:\Scripts\pass.xml'
$credential.GetNetworkCredential().UserName
$credential.GetNetworkCredential().Password
```

3. An error about the key means that the file belongs to another user or computer.

</details>

<details>
<summary><b>Test 5: Check the browser dictionary and web.config files</b></summary>

**Goal:** Find two often forgotten password locations.

**Method:** Read the dictionary and search for configuration files.

**Steps**

1. Read the dictionary:

```powershell
Get-Content "$env:LOCALAPPDATA\Google\Chrome\User Data\Default\Custom Dictionary.txt"
```

2. Search for configuration files, then look for `connectionString`:

```powershell
Get-ChildItem C:\ -Include web.config,app.config -Recurse -Force -ErrorAction SilentlyContinue | Select-String "connectionString"
```

</details>

## Reading the results

- Files in `C:\Windows\WinSxS` and the search cache contain the word "password" but no secrets. Skip them.
- After you gain administrator rights, search again. You can now read the folders of all users.
- For each password, note the file, the account, where it works and who can read the file.

## Mitigation

- Give staff a password manager.
- Use managed service accounts instead of passwords in files.
- Scan shares for secrets regularly.

---

Previous: [DLL injection and hijacking](19-dll-injection.md) | Next: [Saved credentials](21-saved-credentials.md)
