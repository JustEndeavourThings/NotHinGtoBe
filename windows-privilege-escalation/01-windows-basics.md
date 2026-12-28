[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Windows authorization basics

> How Windows decides what a user or process may do.

**On this page:** [What privilege escalation means](#what-privilege-escalation-means) · [How an access check works](#how-an-access-check-works) · [Reading whoami /priv](#reading-whoami-priv) · [Key terms](#key-terms) · [Important privileges](#important-privileges) · [Important groups](#important-groups)

## What privilege escalation means

Privilege escalation is the step from a limited account to a more powerful one. On Windows the goal is usually one of these:

| Goal | What it gives |
|---|---|
| Local administrator | Control of the host, its files and its stored passwords |
| `NT AUTHORITY\SYSTEM` | The highest local account. Most Windows services run with it |
| Another user | Access to that user's files, sessions and domain rights |

It matters because one host is rarely the final target. On a domain-joined host, `SYSTEM` can also act as the computer account in Active Directory. Password hashes from one host often work on others that were built from the same image.

Common root causes are missing updates, weak permissions on files and shares, passwords in scripts, too many group members and no monitoring.

## How an access check works

1. A user logs on. Windows creates an **access token** with the user SID, group SIDs, privileges and integrity level.
2. Each program that the user starts receives a copy of the token.
3. The program asks to open an object, such as a file or service.
4. Windows compares the token with the entries in the object's DACL, in order.
5. A matching deny entry, placed first by default, stops the request. Matching allow entries grant it. If nothing matches, access is denied.

Privileges work beside this check. For example, `SeBackupPrivilege` lets a program read a file even if the DACL does not allow it. That is why privileges are reviewed first.

## Reading whoami /priv

| Column | Meaning |
|---|---|
| Privilege Name | The right that the token contains |
| Description | A short explanation from Windows |
| State | `Enabled` is active now. `Disabled` is present, and a program can enable it |

A privilege that is **not listed** is not in the token. An administrator sees a short list in a normal terminal, because UAC removes most privileges until the terminal is started with **Run as administrator**.

## Key terms

| Term | Meaning |
|---|---|
| SID | Unique identifier of a user, group or computer |
| Access token | Created at logon. Holds the SID, groups and privileges |
| Security descriptor | Security settings of an object, such as a file or service |
| ACE | One rule that allows or denies access |
| DACL | The list of ACEs of an object |
| Integrity level | Low, medium, high or system. Limits what a process may change |

When a process opens an object, Windows compares the access token with the DACL.

## Important privileges

| Privilege | Why it matters |
|---|---|
| `SeImpersonatePrivilege` | Act as another user that connects. See [Token impersonation](05-seimpersonate.md) |
| `SeAssignPrimaryTokenPrivilege` | Start a process with another token |
| `SeDebugPrivilege` | Read and change other processes. See [SeDebugPrivilege](06-sedebug.md) |
| `SeTakeOwnershipPrivilege` | Take ownership of any object. See [SeTakeOwnershipPrivilege](07-setakeownership.md) |
| `SeBackupPrivilege` | Read any file. See [Backup Operators](08-backup-operators.md) |
| `SeRestorePrivilege` | Write any file |
| `SeLoadDriverPrivilege` | Load drivers. See [Print Operators](12-print-operators.md) |
| `SeTcbPrivilege` | Act as part of the operating system |

Show them with `whoami /priv`. **Disabled** means that the account has the privilege but it is not switched on in this process. A program can switch it on.

## Important groups

| Group | Possible result |
|---|---|
| Backup Operators | Read any file, including the domain database on a domain controller |
| Server Operators | Change services on domain controllers |
| Print Operators | Load drivers on domain controllers |
| DnsAdmins | Load a DLL in the DNS service |
| Hyper-V Administrators | Copy the disks of virtual machines |
| Event Log Readers | Read passwords in logged command lines |
| Account Operators | Change most accounts and groups |
| Group Policy Creator Owners | Create Group Policy Objects |

---

Previous: [Linux host review](../network-pentesting/23-linux-host-review.md) | Next: [Tools](02-tools.md)
