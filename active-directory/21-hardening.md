[Home](../README.md) / [Active Directory](README.md) / Active Directory: Defense

# Active Directory hardening

> Controls that stop the attacks in this folder.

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

---

Previous: [Cross-forest attacks](20-cross-forest.md) | Next: [Active Directory auditing](22-auditing.md)
