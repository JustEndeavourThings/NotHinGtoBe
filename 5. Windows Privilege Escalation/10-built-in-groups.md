[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Privileged groups

# Windows built-in groups

> Groups with special rights and the risk of each one.

**On this page:** [What it is](#what-it-is) · [Groups and their risk](#groups-and-their-risk) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

Windows contains groups for common administration tasks. They were made so that a person can do one task without being a full administrator. Several of them still lead to full control, especially on a domain controller.

Companies often add a vendor or service account to such a group for a project and forget it. Report each member that is not needed.

## Groups and their risk

| Group | What members can do | Page |
|---|---|---|
| Administrators, Domain Admins, Enterprise Admins | Full control | |
| Server Operators | Change services, use shares and back up files on domain controllers | [Server Operators](16-server-operators.md) |
| Backup Operators | Log in to domain controllers and copy any file, including the password database | [Backup Operators](11-backup-operators.md) |
| Print Operators | Log in to domain controllers and load drivers | [Print Operators](15-print-operators.md) |
| Hyper-V Administrators | Control virtual machines, including virtual domain controllers | [Hyper-V Administrators](14-hyper-v-administrators.md) |
| DnsAdmins | Make the DNS service load a DLL | [DnsAdmins](13-dnsadmins.md) |
| Event Log Readers | Read logs that may contain passwords | [Event Log Readers](12-event-log-readers.md) |
| Account Operators | Change accounts and groups that are not protected | |
| Remote Desktop Users | Log in with RDP | |
| Remote Management Users | Log in with PowerShell Remoting | |
| Group Policy Creator Owners | Create policies. They need another right to link them | |
| Schema Admins | Change the structure of Active Directory | |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Review group membership</b></summary>

**Goal:** Find accounts with more rights than they need.

**Method:** Check your own groups first, then the members of each special group.

**Steps**

1. Check your own account:

```cmd
whoami /groups
```

2. List the local groups and the members of one group:

```cmd
net localgroup
net localgroup "Backup Operators"
```

3. In a domain, check a domain group:

```cmd
net group "Domain Admins" /domain
```

4. Ask the client why each unusual member is needed.

</details>

## Reading the results

- A new membership works only after the user logs in again.
- `Group used for deny only` means that UAC has removed the administrator rights from this terminal.
- A group can be inside another group. The `net` commands do not show all nested members. See [Credentialed enumeration](../6.%20Active%20Directory/README.md).

## Mitigation

- Keep these groups empty where possible.
- Use separate accounts for administration, and remove access when a project ends.
- Alert on changes of membership: events 4728, 4732 and 4756.

---

Previous: [SeTakeOwnershipPrivilege](09-setakeownership.md) | Next: [Backup Operators](11-backup-operators.md)
