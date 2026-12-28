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
| **Practice** | 3 step-by-step tests |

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

4. Test the ticket offline as shown in [Kerberoasting](08-kerberoasting.md).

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

## Mitigation

- Use different administrator accounts and passwords in each forest.
- Keep SID filtering on and use selective authentication.
- Remove old trusts.

---

Previous: [Child to parent domain](19-child-to-parent.md) | Next: [Active Directory hardening](21-hardening.md)
