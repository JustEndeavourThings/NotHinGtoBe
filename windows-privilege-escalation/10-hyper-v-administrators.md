[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Privileged groups

# Hyper-V Administrators

| Reference | Details |
|---|---|
| **Summary** | Group members control all virtual machines on the host. |
| **Impact** | Copying a virtual domain controller discloses every domain password hash. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | Hyper-V Manager |
| **Remediation** | Treat this group like Domain Admins when domain controllers are virtual. |
| **Practice** | 1 step-by-step test |

## What it is

A Hyper-V administrator can export or copy virtual disks. If a domain controller is virtual, the disk contains `ntds.dit`. On old, unpatched hosts, file links in the virtual machine folder also allowed local escalation to `SYSTEM`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Check control over a domain controller</b></summary>

**Goal:** Show that the group can reach a virtual domain controller.

**Method:** Read the membership and the list of virtual machines.

**Steps**

1. Check membership:

```powershell
Get-LocalGroupMember "Hyper-V Administrators"
```

2. List the machines and their disks:

```powershell
Get-VM | Get-VMHardDiskDrive | Select VMName,Path
```

3. Report the names of virtual domain controllers. Do not copy a disk unless the client agreed to it.

</details>

## Mitigation

- Limit the group and manage it like a domain administrator group.
- Encrypt virtual disks and use shielded virtual machines where possible.
- Install host updates.

---

Previous: [DnsAdmins](09-dnsadmins.md) | Next: [Print Operators](11-print-operators.md)
