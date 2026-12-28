[Home](../README.md) / [Active Directory](README.md) / Active Directory: Start here

# Active Directory basics

> Domains, objects and the authentication protocols they use.

## Key terms

| Term | Meaning |
|---|---|
| Domain | A group of users and computers with one directory |
| Domain controller (DC) | Server that stores the directory and checks logins |
| Forest | One or more domains that share a schema. It is the security boundary |
| OU | Container used to organize objects and apply policies |
| GPO | Group Policy Object, a set of settings |
| SPN | Service Principal Name, which links a service to an account |
| ACL | List of rights on an object |
| `NTDS.dit` | Database on the DC with all password hashes |
| SYSVOL | Share on the DC with policies and logon scripts |

## Authentication

| Protocol | How it works | Common risk |
|---|---|---|
| Kerberos | The client receives a ticket (TGT), then asks for service tickets (TGS) | Offline password guessing, forged tickets |
| NTLM | The client answers a challenge with its password hash | Relay and pass-the-hash |

## Testing order

1. [Initial enumeration](03-initial-enumeration.md) without an account.
2. Get a first account: [LLMNR poisoning](04-llmnr-poisoning.md) or [Password spraying](05-password-spraying.md).
3. [Enumeration with an account](07-credentialed-enumeration.md).
4. Look for [Kerberoasting](08-kerberoasting.md), [weak rights](11-acl-abuse.md) and [other weak settings](16-misconfigurations.md).
5. Move between hosts: [Privileged access](13-privileged-access.md).
6. Check [trusts](18-trusts.md) with other domains.
7. Report with the [hardening](21-hardening.md) list.

---

Previous: [Windows hardening](../windows-privilege-escalation/24-hardening.md) | Next: [Tools](02-tools.md)
