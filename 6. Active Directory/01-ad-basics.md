[Home](../README.md) / [Active Directory](README.md) / Active Directory: Start here

# Active Directory basics

> Domains, objects and the authentication protocols they use.

**On this page:** [What Active Directory is](#what-active-directory-is) · [Key terms](#key-terms) · [Authentication](#authentication) · [Testing order](#testing-order) · [Structure](#structure) · [Privileged groups](#privileged-groups) · [Token and ACL](#token-and-acl)

## What Active Directory is

Active Directory is the central directory of a Windows network. It stores users, computers, groups and policies, and it decides who may log in and use a resource. Every domain user can read most of it. This is needed for normal work, but it also means that one simple account can show a tester the structure of the whole company.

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

1. [Initial enumeration](05-initial-enumeration.md) without an account.
2. Get a first account: [LLMNR poisoning](06-llmnr-poisoning.md) or [Password spraying](07-password-spraying.md).
3. [Enumeration with an account](09-credentialed-enumeration.md).
4. Look for [Kerberoasting](13-kerberoasting.md), [weak rights](17-acl-abuse.md) and [other weak settings](23-misconfigurations.md).
5. Move between hosts: [Privileged access](19-privileged-access.md).
6. Check [trusts](25-trusts.md) with other domains.
7. Report with the [hardening](28-hardening.md) list.

## Structure

| Part | Explanation |
|---|---|
| Object | One entry, such as a user, computer, printer or group |
| Attribute | One property of an object, such as its name or description |
| Schema | The rules for which objects and attributes may exist |
| Domain tree | Domains that share a name, such as `example.local` and `child.example.local` |
| Global Catalog | A partial copy of all objects in the forest, for fast searches |
| Read-only domain controller (RODC) | A copy for less secure locations. It stores only selected passwords |
| Member server | A domain computer that is not a domain controller |

The database has several **partitions**. The domain partition holds users and computers of one domain. The configuration partition describes the forest and the schema partition holds the rules. The last two are copied to every domain controller in the forest.

## Privileged groups

| Group | Rights |
|---|---|
| Domain Admins | Full control of one domain |
| Enterprise Admins | Full control of the forest. It exists only in the root domain |
| Administrators | Full control of domain controllers |
| Account Operators | Create and change most accounts and groups |
| Server Operators | Manage domain controllers |

## Token and ACL

These terms are often confused. An **access token** describes the user: SID, groups and privileges. An **ACL** belongs to an object and lists who may do what. Windows compares the two at each access.

---

Previous: [Windows hardening](../5.%20Windows%20Privilege%20Escalation/32-hardening.md) | Next: [Tools](02-tools.md)
