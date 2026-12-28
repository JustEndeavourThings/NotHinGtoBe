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

## What it is

A Group Policy Object sets rules for many computers. A person who can edit it can add a local administrator, a scheduled task or a user right on all of them.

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

## Mitigation

- Allow only a small group to edit policies.
- Use separate policies for domain controllers and administration hosts.
- Alert on event 5136 for policy objects.

---

Previous: [Other misconfigurations](16-misconfigurations.md) | Next: [Domain trusts](18-trusts.md)
