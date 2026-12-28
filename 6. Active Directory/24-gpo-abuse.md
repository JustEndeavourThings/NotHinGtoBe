[Home](../README.md) / [Active Directory](README.md) / Active Directory: Vulnerabilities and misconfigurations

# Group Policy abuse

| Reference | Details |
|---|---|
| **Summary** | A normal user can change a policy that applies to other users or computers. |
| **Impact** | Command execution on every computer that receives the policy. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-732](https://cwe.mitre.org/data/definitions/732.html) |
| **Tools** | PowerView, BloodHound, Group3r, SharpGPOAbuse |
| **Remediation** | Limit policy editing to a small administration group. |
| **Practice** | 1 step-by-step test |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

A Group Policy Object sets rules for many computers. A person who can edit it can add a local administrator, a scheduled task or a user right on all of them.

## Why it works

Computers read their policies from the domain controller about every 90 minutes and apply them as `SYSTEM`. They trust the content completely. The right to edit a policy is therefore the right to run commands on every linked computer.

Rights are often wrong because a help desk group received "Edit settings" for one policy, which was later linked to more computers.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Find policies that normal users can edit</b></summary>

**Goal:** List weak policy permissions.

**Method:** Compare the rights on each policy with the SID of **Domain Users**.

**Steps**

1. List the policies:

```powershell
Get-DomainGPO | Select displayname
```

2. Search for rights:

```powershell
$sid = Convert-NameToSid "Domain Users"
Get-DomainGPO | Get-ObjectAcl | Where-Object { $_.SecurityIdentifier -eq $sid }
```

3. Convert the ID to a name:

```powershell
Get-GPO -Guid GPO_GUID
```

4. In BloodHound, open the policy and read **Affected Objects**.
5. Report `WriteProperty`, `WriteDacl` and `WriteOwner` with the number of affected computers.

A change affects every linked computer at once, so test it only on a policy created for this purpose.

</details>

## Reading the results

- `CreatorOwner` or administrator groups in the result are normal.
- A policy without a link affects nobody, but it can be linked later.
- If a policy is linked to the domain controllers, the finding is critical.
- Group3r prints the policy first, then its settings, then the findings, each further to the right.

## Mitigation

- Allow only a small group to edit policies.
- Use separate policies for domain controllers and administration hosts.
- Alert on event 5136 for policy objects.

---

Previous: [Miscellaneous misconfigurations](23-misconfigurations.md) | Next: [Domain trusts](25-trusts.md)
