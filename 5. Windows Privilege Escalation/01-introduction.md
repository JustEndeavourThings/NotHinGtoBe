[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Introduction to Windows privilege escalation

> How Windows decides what a user or process may do.

**On this page:** [Typical situations](#typical-situations) · [Accounts to aim for](#accounts-to-aim-for) · [What privilege escalation means](#what-privilege-escalation-means) · [Key terms](#key-terms)

## Typical situations

| Situation | How it can lead to higher rights |
|---|---|
| A service account with `SeDebugPrivilege` | Read the memory of LSASS and find another user's hash |
| A backup share that everyone can read | Open a virtual disk, copy its password hives and use the hash on similar hosts |
| A database password in a script | Log in to SQL Server, run a command and use `SeImpersonatePrivilege` |

## Accounts to aim for

| Account | Meaning |
|---|---|
| `NT AUTHORITY\SYSTEM` | Runs most services and has more rights than an administrator |
| Built-in Administrator | Its password is often the same on several hosts |
| Member of the local Administrators group | Full control after UAC approval |
| Domain user in the local Administrators group | Full control of this host, normal rights elsewhere |
| Domain administrator | Full control of all domain computers |

## What privilege escalation means

Privilege escalation is the step from a limited account to a more powerful one. On Windows the goal is usually one of these:

| Goal | What it gives |
|---|---|
| Local administrator | Control of the host, its files and its stored passwords |
| `NT AUTHORITY\SYSTEM` | The highest local account. Most Windows services run with it |
| Another user | Access to that user's files, sessions and domain rights |

It matters because one host is rarely the final target. On a domain-joined host, `SYSTEM` can also act as the computer account in Active Directory. Password hashes from one host often work on others that were built from the same image.

Common root causes are missing updates, weak permissions on files and shares, passwords in scripts, too many group members and no monitoring.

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

---

Previous: [Biometric bypass](../4.%20iOS%20Pentesting/16-biometric-bypass.md) | Next: [Useful tools](02-useful-tools.md)
