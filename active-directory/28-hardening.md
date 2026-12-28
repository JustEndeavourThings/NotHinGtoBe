[Home](../README.md) / [Active Directory](README.md) / Active Directory: Defense

# Active Directory hardening

> Controls that stop the attacks in this folder.

**On this page:** [Attack and control](#attack-and-control) · [Basics](#basics) · [People, processes and technology](#people-processes-and-technology) · [What to document](#what-to-document) · [Protected Users](#protected-users) · [Settings to check](#settings-to-check) · [Link to MITRE ATT&CK](#link-to-mitre-attck)

## Attack and control

| Attack | Main control |
|---|---|
| LLMNR and NBT-NS poisoning | Turn off both protocols |
| NTLM relay | SMB and LDAP signing, EPA |
| Password spraying | Password block list and MFA |
| Kerberoasting | Group managed service accounts |
| AS-REP roasting | Kerberos pre-authentication for all |
| Pass-the-hash | Windows LAPS, Credential Guard, Protected Users |
| ACL abuse | Regular rights review |
| DCSync | Replication rights for domain controllers only |
| Known vulnerabilities | Monthly updates |
| Trust abuse | SID filtering and separate accounts |

## Basics

1. Keep an inventory of hosts, accounts, trusts and policies.
2. Separate administration into tiers. Domain administrators log in to domain controllers only.
3. Remove old accounts, computers and policies.
4. Train the help desk to check the identity of callers.
5. Test backups of domain controllers.

## People, processes and technology

| Area | Examples |
|---|---|
| People | Password training, separate administrator accounts, no local administrator rights for daily work |
| Processes | Inventory, process for new and leaving staff, regular review of rights |
| Technology | BloodHound reviews, managed service accounts, restricted RDP, MFA, updates |

## What to document

- Naming rules for users, computers and groups
- DNS, DHCP and network plan
- Group Policy Objects and their purpose
- Domain controllers and their FSMO roles
- Important applications and servers
- Trusts with other domains
- Accounts with administrator rights

## Protected Users

Members of this group receive stronger protection:

- No NTLM login and no weak Kerberos encryption (DES or RC4)
- No delegation
- No cached credentials on the host
- A TGT is valid for four hours and cannot be renewed beyond that

Test with a few accounts first. Do not add service or computer accounts, because their logins can fail.

## Settings to check

| Setting | Recommended value |
|---|---|
| `ms-DS-MachineAccountQuota` | 0 |
| `RestrictNullSessAccess` | 1 |
| SMB signing | Required |
| LDAP signing and channel binding | Required |

## Link to MITRE ATT&CK

A **tactic** is the goal of an attacker, a **technique** is the way to reach it, and a **sub-technique** is a special form.

| Activity | ID | Main control |
|---|---|---|
| Collection of public information | T1589 | Review of published data |
| Active scanning | T1595 | Monitoring and network separation |
| Name poisoning and relay | T1557 | Signing, LLMNR off |
| Password spraying | T1110.003 | Lockout, MFA, monitoring |
| Kerberoasting | T1558.003 | Managed service accounts |
| Credential access | TA0006 | LAPS, Credential Guard, least privilege |

---

Previous: [Cross-forest attacks](27-cross-forest.md) | Next: [Active Directory auditing](29-auditing.md)
