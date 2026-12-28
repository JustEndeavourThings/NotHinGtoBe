[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Credentials

# Other files

| Reference | Details |
|---|---|
| **Summary** | Manual and automatic search for sensitive files, Sticky Notes and system copies. |
| **Impact** | Disclosure of passwords, SSH keys and password hashes. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-312](https://cwe.mitre.org/data/definitions/312.html), [CWE-552](https://cwe.mitre.org/data/definitions/552.html) |
| **Tools** | Snaffler, findstr, DB Browser for SQLite, PSSQLite |
| **Remediation** | Remove secrets from files and limit access to shares. |
| **Practice** | 3 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [File types to look for](#file-types-to-look-for) · [Search commands explained](#search-commands-explained) · [Tests](#tests) · [Other files of interest](#other-files-of-interest) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

[Credential hunting](22-credential-hunting.md) covers well-known places. This page covers everything else: documents, keys, disk images and databases on the host and on network shares.

A common finding is a share that **all Domain Users** can read. Employees believe that their folder is private and keep passwords in it.

## File types to look for

| Extension | Content |
|---|---|
| `.kdbx` | KeePass password database |
| `.ppk`, `.pem`, `id_rsa` | Private keys |
| `.vmdk`, `.vhd`, `.vhdx` | Virtual disks. They can contain the password hives of a computer |
| `.xlsx`, `.docx`, `.txt` | Password lists and instructions |
| `.config`, `.ini`, `.xml` | Application settings |
| `.rdp`, `.vnc`, `.cred` | Remote access settings |

## Search commands explained

| Command | What it does |
|---|---|
| `findstr /SI /M "password" *.xml *.ini *.txt` | Show only the names of files that contain the word |
| `findstr /SI password *.xml *.ini *.txt *.config` | Show the matching line as well |
| `findstr /SPIN "password" *.*` | `P` skips binary files, `N` adds the line number |
| `Select-String -Path C:\Users\USER\Documents\*.txt -Pattern password` | The same search in PowerShell |
| `dir /S /B *pass*.txt *cred* *vnc* *.config` | Find files by name |
| `where /R C:\ *.config` | Find files by extension |

`S` includes subfolders and `I` ignores upper and lower case.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Search files by name and content</b></summary>

**Goal:** Find passwords that a normal user can read.

**Method:** Search by extension first, then read the content.

**Steps**

1. Find interesting files:

```powershell
Get-ChildItem C:\ -Recurse -Include *.rdp,*.config,*.vnc,*.cred,*.kdbx,*.ppk -ErrorAction Ignore | Select FullName
```

2. Search the text files of the user:

```cmd
cd %USERPROFILE%\Documents
findstr /SPIN "password" *.txt *.ini *.xml *.config
```

3. Note the file, the account it belongs to and who can read it:

```cmd
icacls FILE
```

</details>

<details>
<summary><b>Test 2: Search shares with Snaffler</b></summary>

**Goal:** Find sensitive files on network shares.

**Method:** Run Snaffler as a domain user. It lists hosts and shares, then rates the files.

**Steps**

1. Agree on the scope, because the tool contacts many hosts.
2. Run it:

```cmd
Snaffler.exe -s -d example.local -o snaffler.log -v data
```

3. Read the most important results first. They are marked black and red.
4. Open only the files that you need as evidence.

</details>

<details>
<summary><b>Test 3: Read Sticky Notes</b></summary>

**Goal:** Check whether a user keeps passwords in the Sticky Notes app.

**Method:** The notes are stored in a SQLite database that is not encrypted. Read the table `Note`.

**Steps**

1. Look for the files:

```powershell
$folder = "$env:LOCALAPPDATA\Packages\Microsoft.MicrosoftStickyNotes_8wekyb3d8bbwe\LocalState"
Get-ChildItem $folder -Filter plum.sqlite*
```

2. Copy all three files. New notes are often still in `plum.sqlite-wal`:

| File | Content |
|---|---|
| `plum.sqlite` | Main database |
| `plum.sqlite-wal` | Recent changes |
| `plum.sqlite-shm` | Index for the recent changes |

3. Open `plum.sqlite` in DB Browser for SQLite and run:

```sql
SELECT Text FROM Note;
```

4. Or read it on the host with the PSSQLite module:

```powershell
Import-Module .\PSSQLite.psd1
Invoke-SqliteQuery -Database "$folder\plum.sqlite" -Query "SELECT Text FROM Note" | Format-Table -Wrap
```

5. Without these tools, search the text on Linux:

```bash
strings plum.sqlite-wal | grep -i pass
```

6. Delete your copies after the test.

</details>

## Other files of interest

| File | Why |
|---|---|
| `C:\Windows\repair\SAM`, `SYSTEM`, `SECURITY` | Old copies of the password hives on legacy systems |
| `C:\Windows\System32\config\*.sav` | Saved copies of registry hives on legacy systems |
| `C:\pagefile.sys` | Memory that was written to disk. It is locked while Windows runs |
| `C:\Windows\debug\NetSetup.log` | Details of the domain join |
| `C:\Windows\System32\CCM\logs\*.log` | Logs of Configuration Manager |
| `%USERPROFILE%\ntuser.dat` | Registry settings of the user |
| `C:\Windows\System32\drivers\etc\hosts` | Names of internal systems |
| `C:\ProgramData\Configs\*` | Settings of some applications |
| `C:\Program Files\Windows PowerShell\*` | Scripts and modules |

## Reading the results

- Tools search for known words and extensions. They miss notes in other languages and files with unusual names, so also look by hand.
- The word "password" in help files and program folders is normal.
- `\id=...` before a text in Sticky Notes is only an internal number.

## Mitigation

- Give employees a password manager.
- Limit shares to the people who need them, and review them regularly.
- Protect backups and virtual disks like the original system.
- Search shares with the same tools and fix the results.

---

Previous: [Credential hunting](22-credential-hunting.md) | Next: [Further credential theft](24-further-credential-theft.md)
