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
| [Initial enumeration](./03-initial-enumeration.md) | Discovery of hosts, the domain and user names without an account. | 3 |

### Active Directory: First access

Ways to get a first domain account.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [LLMNR and NBT-NS poisoning](./04-llmnr-poisoning.md) | Hosts ask the local network for unknown names and trust any answer. | High | 2 |
| [Password spraying](./05-password-spraying.md) | One common password is tried against many accounts. | High | 4 |

### Active Directory: Enumeration

Users, rights, controls and attack paths.

| Topic | Summary | Tests |
|---|---|---|
| [Security controls](./06-security-controls.md) | Review of the protections in a domain before further tests. | 2 |
| [Enumeration with an account](./07-credentialed-enumeration.md) | Collection of users, groups, shares, sessions and attack paths. | 4 |

### Active Directory: Kerberos

Weaknesses in tickets and delegation.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Kerberoasting](./08-kerberoasting.md) | Any domain user can request a ticket encrypted with a service account's password. | High | 2 |
| [AS-REP roasting](./09-as-rep-roasting.md) | Accounts without Kerberos pre-authentication return data that can be cracked offline. | Medium to High | 1 |
| [Kerberos delegation](./10-kerberos-delegation.md) | A service can act as other users on further systems. | High to Critical | 1 |

### Active Directory: Permissions

Weak rights on directory objects.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Weak object permissions (ACL)](./11-acl-abuse.md) | A user holds rights over other accounts, groups or computers. | High to Critical | 3 |
| [DCSync](./12-dcsync.md) | An account with replication rights can request password hashes from a domain controller. | Critical | 2 |

### Active Directory: Lateral movement

Remote access between hosts.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Privileged access (RDP, WinRM, SQL)](./13-privileged-access.md) | Normal users have remote access rights to servers and workstations. | Medium to High | 3 |
| [Kerberos double hop](./14-double-hop.md) | Why a WinRM session cannot reach a second host, and safe ways to work with it. | – | 3 |

### Active Directory: Vulnerabilities and misconfigurations

Known vulnerabilities and weak settings.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [noPac, PrintNightmare and PetitPotam](./15-recent-vulnerabilities.md) | Known vulnerabilities that lead from a normal user to domain control. | Critical | 3 |
| [Other misconfigurations](./16-misconfigurations.md) | Exchange rights, passwords in the directory, SYSVOL scripts and DNS records. | Medium to High | 6 |
| [Group Policy abuse](./17-gpo-abuse.md) | A normal user can change a policy that applies to other users or computers. | High to Critical | 1 |

### Active Directory: Domain trusts

Links between domains and forests.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Domain trusts](./18-trusts.md) | Links between domains that let users of one use resources of the other. | – | 1 |
| [Child to parent domain](./19-child-to-parent.md) | Control of a child domain can be extended to the whole forest. | Critical | 1 |
| [Cross-forest attacks](./20-cross-forest.md) | Weak accounts and shared administrators connect two forests. | High to Critical | 3 |

### Active Directory: Defense

Hardening and auditing.

| Topic | Summary | Tests |
|---|---|---|
| [Active Directory hardening](./21-hardening.md) | Controls that stop the attacks in this folder. | – |
| [Active Directory auditing](./22-auditing.md) | Tools and events for a regular security review. | 1 |
