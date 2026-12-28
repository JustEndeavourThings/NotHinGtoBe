[Home](../README.md) / [Active Directory](README.md) / Active Directory: Domain trusts

# Domain trusts

> Links between domains that let users of one use resources of the other.

## Types of trust

| Type | Meaning |
|---|---|
| Parent-child | Created automatically in a forest, two-way |
| Tree-root | Between a new tree and the forest root |
| External | Between domains of different forests |
| Forest | Between two forest root domains |
| Shortcut | Makes logins in a large forest faster |

**Transitive** means that the trust continues to further domains. **One-way** means that only users of the trusted domain can use resources of the other.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Map the trusts</b></summary>

**Goal:** List all trusts and their direction.

**Method:** Query the directory.

**Steps**

1. Use one of these:

```powershell
Get-ADTrust -Filter * | Select Name,Direction,ForestTransitive,IntraForest,SIDFilteringQuarantined
Get-DomainTrustMapping
```

2. Or a built-in command:

```cmd
nltest /domain_trusts /all_trusts
```

3. Check that each trusted domain is in scope before you query it. It may belong to another company.
4. Note trusts that nobody needs any more.

</details>



---

Previous: [Group Policy abuse](17-gpo-abuse.md) | Next: [Child to parent domain](19-child-to-parent.md)
