[Home](../README.md) / [Active Directory](README.md) / Active Directory: Start here

# Tools

> Purpose of the main Active Directory tools.

**On this page:** [How to choose](#how-to-choose) · [Enumeration](#enumeration) · [Authentication tests](#authentication-tests) · [Audit](#audit)

## How to choose

| Situation | Good first choice |
|---|---|
| Linux test machine, no account | Responder, Kerbrute, enum4linux-ng |
| Linux test machine with an account | NetExec, BloodHound.py, Impacket |
| Windows host in the domain | PowerView, SharpHound, Rubeus |
| No tools may be copied | `net`, `dsquery`, WMI. See [Built-in tools](11-built-in-tools.md) |

Learn what each tool sends to the network. Collecting all BloodHound data, for example, contacts every computer in the domain.

## Enumeration

| Tool | Use |
|---|---|
| BloodHound, SharpHound, BloodHound.py | Collect data and show attack paths |
| PowerView, SharpView | Query users, groups, rights and trusts |
| ldapsearch, windapsearch | LDAP queries from Linux |
| NetExec (successor of CrackMapExec) | Check SMB, WinRM, LDAP and MSSQL on many hosts |
| enum4linux-ng, rpcclient, smbmap | SMB and RPC information |
| Snaffler | Sensitive files on shares |
| adidnsdump | DNS records in Active Directory |

## Authentication tests

| Tool | Use |
|---|---|
| Responder, Inveigh | Answer LLMNR and NBT-NS requests |
| Kerbrute, DomainPasswordSpray | User names and password spraying |
| Rubeus, Impacket | Kerberos tickets and remote access |
| Hashcat | Offline password tests |
| ntlmrelayx.py | NTLM relay tests |
| Mimikatz, secretsdump.py | Stored credentials and DCSync |

## Audit

| Tool | Use |
|---|---|
| PingCastle | Overall security score |
| Group3r | Weak settings in Group Policy |
| ADRecon | Full report of the directory |
| AD Explorer | Browse the directory and save snapshots |

---

Previous: [Active Directory basics](01-ad-basics.md) | Next: [Red team basics](03-red-team-basics.md)
