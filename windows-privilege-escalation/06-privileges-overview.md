[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: User privileges

# Windows privileges overview

> Access tokens, user rights and how to read them.

**On this page:** [What it is](#what-it-is) · [Parts of the authorization process](#parts-of-the-authorization-process) · [How an access check works](#how-an-access-check-works) · [User rights](#user-rights) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Where to look next](#where-to-look-next) · [Detection and mitigation](#detection-and-mitigation)

## What it is

A **privilege** lets an account do something on the whole system, such as load a driver or debug a program. A **permission** is different: it belongs to one object, such as a file. A privilege can go past the permissions of many objects, so it is a common way to `SYSTEM`.

## Parts of the authorization process

| Part | Meaning |
|---|---|
| Security principal | A user, computer, process or group. Each has a unique SID |
| Access token | The "badge" of a session: user SID, groups and privileges |
| Security descriptor | Security information of an object |
| DACL | List of who is allowed or denied |
| ACE | One entry in this list |

## How an access check works

1. A user logs on, and Windows creates the access token.
2. Each program that the user starts receives a copy.
3. The program asks to open an object.
4. Windows compares the token with the ACEs in the DACL.
5. A matching deny entry, placed first by default, stops the request. Matching allow entries grant it. Without a match, access is denied.

## User rights

Administrators assign these in Group Policy under **User Rights Assignment**.

| Constant | Setting name | Standard assignment | What it allows |
|---|---|---|---|
| `SeNetworkLogonRight` | Access this computer from the network | Administrators, Authenticated Users | Network access, for example SMB |
| `SeRemoteInteractiveLogonRight` | Allow log on through Remote Desktop Services | Administrators, Remote Desktop Users | RDP login |
| `SeBackupPrivilege` | Back up files and directories | Administrators, Backup Operators | Read files regardless of permissions |
| `SeRestorePrivilege` | Restore files and directories | Administrators, Backup Operators | Write files regardless of permissions |
| `SeSecurityPrivilege` | Manage auditing and security log | Administrators | View and clear the Security log |
| `SeTakeOwnershipPrivilege` | Take ownership of files or other objects | Administrators | Become the owner of any object |
| `SeDebugPrivilege` | Debug programs | Administrators | Open processes of other users |
| `SeImpersonatePrivilege` | Impersonate a client after authentication | Administrators, service accounts | Act as a user who connects |
| `SeLoadDriverPrivilege` | Load and unload device drivers | Administrators, Print Operators on a DC | Run code in the kernel |
| `SeTcbPrivilege` | Act as part of the operating system | Nobody. `SYSTEM` has it by design | Act as any user |

The first two are **logon rights**. They decide how you may log in and do not appear in `whoami /priv`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Review the privileges of an account</b></summary>

**Goal:** Find a privilege that a normal user should not have.

**Method:** Compare the list with the one of a standard user.

**Steps**

1. In a normal terminal, run:

```cmd
whoami /priv
```

2. If the account is an administrator, repeat it with **Run as administrator**. UAC hides most privileges in a normal terminal.
3. Compare the list with the table below.
4. Open the page for each unusual privilege.

</details>

## Reading the results

| Account | Typical list |
|---|---|
| Standard user | `SeChangeNotifyPrivilege` and `SeIncreaseWorkingSetPrivilege`, sometimes shutdown and time zone rights |
| Administrator, normal terminal | Nearly the same short list |
| Administrator, elevated terminal | More than 20 privileges |
| Service account | Often `SeImpersonatePrivilege` and `SeAssignPrimaryTokenPrivilege` |

| State | Meaning |
|---|---|
| `Enabled` | Active now |
| `Disabled` | Assigned but not switched on. A program can enable it, so it still counts as a finding |
| Not listed | The token does not contain it |

Windows has no built-in command that enables a privilege. Tools do this through the function `AdjustTokenPrivileges`. The script `Enable-Privilege.ps1` is one example.

`SeShutdownPrivilege` on a domain controller is also a risk, because one user could stop the login service of the company. Do not test it.

## Where to look next

| Privilege | Page |
|---|---|
| `SeImpersonatePrivilege`, `SeAssignPrimaryTokenPrivilege` | [SeImpersonate and SeAssignPrimaryToken](07-seimpersonate.md) |
| `SeDebugPrivilege` | [SeDebugPrivilege](08-sedebug.md) |
| `SeTakeOwnershipPrivilege` | [SeTakeOwnershipPrivilege](09-setakeownership.md) |
| `SeBackupPrivilege` | [Backup Operators](11-backup-operators.md) |
| `SeLoadDriverPrivilege` | [Print Operators](15-print-operators.md) |

## Detection and mitigation

- Watch event **4672**, which records sensitive privileges in a new logon. Alert when an unexpected account appears.
- Give each right only to accounts that need it, and review the assignment regularly.

---

Previous: [Communication with processes](05-communication-with-processes.md) | Next: [SeImpersonate and SeAssignPrimaryToken](07-seimpersonate.md)
