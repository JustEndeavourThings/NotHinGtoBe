[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Windows authorization basics

> How Windows decides what a user or process may do.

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
| `SeImpersonatePrivilege` | Act as another user that connects. See [Token impersonation](04-seimpersonate.md) |
| `SeAssignPrimaryTokenPrivilege` | Start a process with another token |
| `SeDebugPrivilege` | Read and change other processes. See [SeDebugPrivilege](05-sedebug.md) |
| `SeTakeOwnershipPrivilege` | Take ownership of any object. See [SeTakeOwnershipPrivilege](06-setakeownership.md) |
| `SeBackupPrivilege` | Read any file. See [Backup Operators](07-backup-operators.md) |
| `SeRestorePrivilege` | Write any file |
| `SeLoadDriverPrivilege` | Load drivers. See [Print Operators](11-print-operators.md) |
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

Previous: [Metasploit: sessions and database](../network-pentesting/21-metasploit-sessions.md) | Next: [Tools](02-tools.md)
