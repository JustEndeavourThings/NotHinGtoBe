[Home](../README.md) / [Active Directory](README.md) / Active Directory: Domain trusts

# Cross-forest attacks

| Reference | Details |
|---|---|
| **Summary** | Weak accounts and shared administrators connect two forests. |
| **Impact** | Access from one forest to another. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-521](https://cwe.mitre.org/data/definitions/521.html), [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | GetUserSPNs.py, Rubeus, PowerView |
| **Remediation** | Use separate accounts in each forest and keep SID filtering on. |
| **Practice** | 4 step-by-step tests |

## Why it works

A forest trust is a security boundary, but it still allows logins. Any user of a trusted forest can request service tickets on the other side. People are the second weak point: one administrator often manages both forests with the same password.

| Way across | Condition |
|---|---|
| Kerberoasting | Service account with a weak password |
| Password reuse | Same administrator in both forests |
| Foreign group members | Account of one forest in a group of the other |
| SID history | SID filtering was turned off for a migration |

Only **domain local** groups can contain members from outside the forest.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Kerberoasting across a trust</b></summary>

**Goal:** Check service accounts of the trusted domain.

**Method:** Request tickets with an account of your domain.

**Steps**

1. Confirm that the other forest is in scope.
2. From Linux:

```bash
GetUserSPNs.py -target-domain other.local example.local/USER -request -outputfile other.txt
```

3. From Windows:

```cmd
Rubeus.exe kerberoast /domain:other.local /user:SERVICE_USER /nowrap
```

4. Test the ticket offline as shown in [Kerberoasting](13-kerberoasting.md).

</details>

<details>
<summary><b>Test 2: Find shared administrators</b></summary>

**Goal:** Find accounts of one forest in groups of the other.

**Method:** Read foreign group members.

**Steps**

1. Run the query:

```powershell
Get-DomainForeignGroupMember -Domain other.local
```

2. Convert the SIDs with `Convert-SidToName`.
3. Look for similar administrator names in both forests. Password reuse between them is a common finding.

</details>

<details>
<summary><b>Test 3: Check SID filtering</b></summary>

**Goal:** Find trusts that accept extra SIDs.

**Method:** Read the trust settings.

**Steps**

1. Run the query:

```powershell
Get-ADTrust -Filter * | Select Name,SIDFilteringForestAware,SIDFilteringQuarantined
```

2. Report trusts with SID history turned on that are no longer needed after a migration.

</details>

<details>
<summary><b>Test 4: Collect BloodHound data from both domains</b></summary>

**Goal:** Show group memberships across the trust.

**Method:** Run the collector once for each domain, then import both files.

**Steps**

1. Collect the first domain:

```bash
bloodhound-python -d example.local -dc DC01.example.local -c All -u USER -p 'PASSWORD' -ns DC_IP
```

2. Collect the second one. Give the user name with its home domain:

```bash
bloodhound-python -d other.local -dc DC02.other.local -c All -u USER@example.local -p 'PASSWORD' -ns OTHER_DC_IP
```

3. Import both and run **Users with Foreign Domain Group Membership**.

</details>

## Mitigation

- Use different administrator accounts and passwords in each forest.
- Keep SID filtering on and use selective authentication.
- Remove old trusts.

---

Previous: [Child to parent domain](26-child-to-parent.md) | Next: [Active Directory hardening](28-hardening.md)
