[Home](../README.md)

# Active Directory

Enumeration, attacks and defense of Windows domains.

> For learning and authorized testing only. Test systems you own or have written permission to test.

> [!NOTE]
> These pages are rewritten in short form from my course study. The commands have not been run again, so try them in a lab before you use them in a test.

**New here?** Read [Active Directory basics](01-ad-basics.md) first.

### Active Directory: Start here

Domain basics, tools and first checks.

| Topic | Summary | Tests |
|---|---|---|
| [Active Directory basics](./01-ad-basics.md) | Domains, objects and the authentication protocols they use. | – |
| [Tools](./02-tools.md) | Purpose of the main Active Directory tools. | – |
| [Red team basics](./03-red-team-basics.md) | Terms, stages and infrastructure of a red team exercise. | – |
| [External reconnaissance](./04-external-reconnaissance.md) | Public information that helps before the internal test. | 2 |
| [Initial enumeration](./05-initial-enumeration.md) | Discovery of hosts, the domain and user names without an account. | 3 |

### Active Directory: First access

Ways to get a first domain account.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [LLMNR and NBT-NS poisoning](./06-llmnr-poisoning.md) | Hosts ask the local network for unknown names and trust any answer. | High | 2 |
| [Password spraying](./07-password-spraying.md) | One common password is tried against many accounts. | High | 5 |

### Active Directory: Enumeration

Users, rights, controls and attack paths.

| Topic | Summary | Tests |
|---|---|---|
| [Security controls](./08-security-controls.md) | Review of the protections in a domain before further tests. | 2 |
| [Credentialed enumeration](./09-credentialed-enumeration.md) | Collection of users, groups, shares, sessions and attack paths. | 5 |
| [PowerView reference](./10-powerview-reference.md) | PowerView functions grouped by task. | – |
| [Living off the land: built-in tools and LDAP filters](./11-built-in-tools.md) | Domain queries with commands that are part of Windows. | 2 |

### Active Directory: Kerberos

Weaknesses in tickets and delegation.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [How Kerberos works](./12-kerberos-explained.md) | The login process, tickets and keys that the attacks build on. | – | – |
| [Kerberoasting](./13-kerberoasting.md) | Any domain user can request a ticket encrypted with a service account's password. | High | 3 |
| [AS-REP roasting](./14-as-rep-roasting.md) | Accounts without Kerberos pre-authentication return data that can be cracked offline. | Medium to High | 1 |
| [Ticket and hash attacks](./15-ticket-attacks.md) | Use of stolen hashes and tickets, and forged golden and silver tickets. | Critical | 4 |
| [Kerberos delegation](./16-kerberos-delegation.md) | A service can act as other users on further systems. | High to Critical | 1 |

### Active Directory: Permissions

Weak rights on directory objects.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [ACL abuse: weak object permissions](./17-acl-abuse.md) | A user holds rights over other accounts, groups or computers. | High to Critical | 5 |
| [DCSync](./18-dcsync.md) | An account with replication rights can request password hashes from a domain controller. | Critical | 3 |

### Active Directory: Lateral movement

Remote access between hosts.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Privileged access: RDP, WinRM and SQL Server](./19-privileged-access.md) | Normal users have remote access rights to servers and workstations. | Medium to High | 5 |
| [Kerberos double hop problem](./20-double-hop.md) | Why a WinRM session cannot reach a second host, and safe ways to work with it. | – | 3 |
| [Example attack path](./21-attack-path.md) | How single weaknesses combine into control of a forest. | – | – |

### Active Directory: Vulnerabilities and misconfigurations

Known vulnerabilities and weak settings.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam](./22-recent-vulnerabilities.md) | Known vulnerabilities that lead from a normal user to domain control. | Critical | 3 |
| [Miscellaneous misconfigurations](./23-misconfigurations.md) | Exchange rights, passwords in the directory, SYSVOL scripts and DNS records. | Medium to High | 6 |
| [Group Policy abuse](./24-gpo-abuse.md) | A normal user can change a policy that applies to other users or computers. | High to Critical | 1 |

### Active Directory: Domain trusts

Links between domains and forests.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Domain trusts](./25-trusts.md) | Links between domains that let users of one use resources of the other. | – | 2 |
| [Child to parent domain](./26-child-to-parent.md) | Control of a child domain can be extended to the whole forest. | Critical | 3 |
| [Cross-forest attacks](./27-cross-forest.md) | Weak accounts and shared administrators connect two forests. | High to Critical | 4 |

### Active Directory: Defense

Hardening and auditing.

| Topic | Summary | Tests |
|---|---|---|
| [Active Directory hardening](./28-hardening.md) | Controls that stop the attacks in this folder. | – |
| [Active Directory auditing](./29-auditing.md) | Tools and events for a regular security review. | 2 |
