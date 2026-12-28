[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: User privileges

# SeTakeOwnershipPrivilege

| Reference | Details |
|---|---|
| **Summary** | The user can become the owner of any file or object. |
| **Impact** | Access to files, registry keys and services that the user should not reach. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-282](https://cwe.mitre.org/data/definitions/282.html) |
| **Tools** | takeown, icacls |
| **Remediation** | Limit the privilege to administrators and audit ownership changes. |
| **Practice** | 1 step-by-step test |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Commands explained](#commands-explained) · [Tests](#tests) · [Files that show impact](#files-that-show-impact) · [Mitigation](#mitigation)

## What it is

The owner of an object can change its permissions. With this privilege a user takes ownership first, then gives themselves access.

## Why it works

Each object has an owner, and the owner may always change the DACL. The privilege grants the right `WRITE_OWNER` on every object. Two steps are therefore needed:

1. Become the owner. This does **not** yet give read access.
2. As the owner, add an entry to the DACL that allows reading.

It is assigned in Group Policy under **User Rights Assignment > Take ownership of files or other objects**. Backup programs sometimes need it.

## Commands explained

| Command | Meaning |
|---|---|
| `dir /q FILE` | Show the owner of the file |
| `takeown /f FILE` | Make the current user the owner |
| `icacls FILE /grant USER:R` | Add read access. `F` gives full control |
| `icacls FILE /save BACKUP` | Save the present permissions |
| `icacls FOLDER /restore BACKUP` | Restore saved permissions |

If `Get-Acl` shows an empty owner, you do not have the right to read it. It does not mean that there is no owner.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Read a protected file</b></summary>

**Goal:** Prove access to a file that is denied.

**Method:** Take ownership, change the permission, then restore both.

**Steps**

1. Confirm the privilege with `whoami /priv`. If it is disabled, a script such as `Enable-Privilege.ps1` can switch it on.
2. Choose a test file with the client. Do not use live application files.
3. Save the current settings:

```cmd
icacls C:\Test\file.txt /save acl-backup.txt
dir /q C:\Test\file.txt
```

4. Take ownership and add read access:

```cmd
takeown /f C:\Test\file.txt
icacls C:\Test\file.txt /grant %USERNAME%:R
```

5. Read the file, then restore the owner and permissions:

```cmd
icacls C:\Test\file.txt /setowner "ORIGINAL_OWNER"
icacls C:\Test /restore acl-backup.txt
```

6. If you cannot restore the owner, tell the client.

</details>

## Files that show impact

- `web.config` of an application
- Copies of `SAM`, `SYSTEM` and `SECURITY`
- `.kdbx` password databases and virtual disks
- Files with names such as `passwords` or `creds`

## Mitigation

- Give this privilege only to administrators.
- Watch for it in Group Policy changes.
- Audit ownership changes on sensitive folders.

---

Previous: [SeDebugPrivilege](08-sedebug.md) | Next: [Windows built-in groups](10-built-in-groups.md)
