[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Other techniques

# Miscellaneous techniques

| Reference | Details |
|---|---|
| **Summary** | Installer policy, scheduled tasks, description fields and virtual disks. |
| **Impact** | Escalation to `SYSTEM` or disclosure of local password hashes. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-732](https://cwe.mitre.org/data/definitions/732.html) |
| **Tools** | reg, schtasks, icacls, Snaffler |
| **Remediation** | Turn off the installer policy and review tasks, descriptions and backup files. |
| **Practice** | 6 step-by-step tests |

**On this page:** [Why these settings are risky](#why-these-settings-are-risky) · [Built-in programs with extra functions](#built-in-programs-with-extra-functions) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## Why these settings are risky

- **AlwaysInstallElevated** tells Windows Installer to run every `.msi` package as `SYSTEM`. Companies used it so that users could install software. Any user can build a package, so the setting is equal to administrator rights.
- **Scheduled tasks** run at a fixed time with a stored account. If a user can change the script, the user decides what that account runs.
- **Description fields** are visible to normal users, but administrators sometimes use them as notes.
- **Virtual disks** are complete copies of a computer in one file. File permissions of the original system do not protect them.

## Built-in programs with extra functions

Windows contains signed programs that can do more than their main task. Defenders and testers find them in the LOLBAS project.

| Program | Extra function |
|---|---|
| `certutil -urlcache -split -f URL FILE` | Download a file. Defender normally reports this |
| `certutil -encode` and `-decode` | Convert a file to Base64 and back |
| `rundll32.exe FILE,FUNCTION` | Run a function of a DLL |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Check AlwaysInstallElevated</b></summary>

**Goal:** Find out whether any user can install packages as `SYSTEM`.

**Method:** Read two registry values. Both must be `1`.

**Steps**

1. Read the values:

```cmd
reg query HKCU\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
reg query HKLM\SOFTWARE\Policies\Microsoft\Windows\Installer /v AlwaysInstallElevated
```

2. If both are `1`, report it. The values are enough evidence.

</details>

<details>
<summary><b>Test 2: Review scheduled tasks</b></summary>

**Goal:** Find tasks that run a file a user can change.

**Method:** List the tasks, then check the files.

**Steps**

1. List the tasks:

```cmd
schtasks /query /fo LIST /v
```

2. Check the script of each privileged task:

```cmd
icacls C:\Scripts\task.ps1
```

3. Folders such as `C:\Scripts` are often writable. Some tasks are hidden from normal users, so check these folders anyway.

</details>

<details>
<summary><b>Test 3: Check description fields</b></summary>

**Goal:** Find passwords in account and computer descriptions.

**Method:** Read the fields.

**Steps**

1. Read both:

```powershell
Get-LocalUser | Select Name,Description
Get-CimInstance Win32_OperatingSystem | Select Description
```

</details>

<details>
<summary><b>Test 4: Review virtual disks and backups</b></summary>

**Goal:** Find disk files that contain system secrets.

**Method:** Look for disk files on shares and mount an approved one read-only.

**Steps**

1. Search for `.vhd`, `.vhdx` and `.vmdk` files, by hand or with Snaffler.
2. Mount the disk on an isolated Linux machine:

```bash
guestmount -a disk.vhdx -i --ro /mnt/disk
```

3. Copy `SAM`, `SECURITY` and `SYSTEM` from `Windows/System32/config`, then read them:

```bash
secretsdump.py -sam SAM -security SECURITY -system SYSTEM LOCAL
```

4. Delete all copies after the test.

</details>

<details>
<summary><b>Test 5: Prove AlwaysInstallElevated in a lab</b></summary>

**Goal:** Show that a package runs as `SYSTEM`.

**Method:** Build a package that only writes the user name to a file.

**Steps**

1. Create the package:

```bash
msfvenom -p windows/exec CMD='cmd /c whoami > C:\Windows\Temp\proof.txt' -f msi -o proof.msi
```

2. Install it on the lab host as a normal user:

```cmd
msiexec /i C:\Test\proof.msi /quiet /qn /norestart
```

3. Read `proof.txt`, then delete both files.

`/i` installs, `/quiet` and `/qn` show no window, and `/norestart` prevents a restart.

</details>

<details>
<summary><b>Test 6: Check for CVE-2019-1388</b></summary>

**Goal:** Find out whether the certificate window can start a program as `SYSTEM`.

**Method:** Check the update level. The attack also needs a graphical session.

**Steps**

1. Check whether updates from November 2019 or later are installed:

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select -First 5
```

2. If they are missing, report the CVE.

The flaw worked like this: the UAC prompt of an old signed program showed a certificate with a web link. The link opened a browser as `SYSTEM`, and its **Save as** window could start a terminal.

</details>

## Reading the results

| Field in `schtasks` | Meaning |
|---|---|
| `Task To Run` | Program or script. Check its permissions |
| `Run As User` | Account of the task |
| `Next Run Time` | When a change would take effect |

Normal users do not see all tasks. A writable script folder with recent log files is a strong hint that a hidden task uses it. You can check a folder with:

```cmd
accesschk64.exe /accepteula -s -d C:\Scripts
```

To mount one partition of a virtual disk on Linux, use `guestmount --add disk.vhdx --ro -m /dev/sda1 /mnt/disk`. On Windows, `Mount-VHD -Path disk.vhdx -ReadOnly` does the same. 7-Zip can open many `.vmdk` files directly.

## Mitigation

- Set `AlwaysInstallElevated` to `0`.
- Allow only administrators to change task files.
- Do not store passwords in descriptions.
- Encrypt backups and limit access to them.

---

Previous: [Interacting with users](27-interacting-with-users.md) | Next: [Legacy operating systems](29-legacy-systems.md)
