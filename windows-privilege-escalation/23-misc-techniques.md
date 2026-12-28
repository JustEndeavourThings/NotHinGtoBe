[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Other techniques

# Other techniques

| Reference | Details |
|---|---|
| **Summary** | Installer policy, scheduled tasks, description fields and virtual disks. |
| **Impact** | Escalation to `SYSTEM` or disclosure of local password hashes. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-732](https://cwe.mitre.org/data/definitions/732.html) |
| **Tools** | reg, schtasks, icacls, Snaffler |
| **Remediation** | Turn off the installer policy and review tasks, descriptions and backup files. |
| **Practice** | 4 step-by-step tests |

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

## Mitigation

- Set `AlwaysInstallElevated` to `0`.
- Allow only administrators to change task files.
- Do not store passwords in descriptions.
- Encrypt backups and limit access to them.

---

Previous: [Attacks that need a user](22-user-interaction.md) | Next: [Windows hardening](24-hardening.md)
