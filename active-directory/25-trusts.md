[Home](../README.md) / [Active Directory](README.md) / Active Directory: Domain trusts

# Domain trusts

> Links between domains that let users of one use resources of the other.

**On this page:** [Types of trust](#types-of-trust) · [Why companies use trusts](#why-companies-use-trusts) · [Tests](#tests) · [Reading the results](#reading-the-results)

## Types of trust

| Type | Meaning |
|---|---|
| Parent-child | Created automatically in a forest, two-way |
| Tree-root | Between a new tree and the forest root |
| External | Between domains of different forests |
| Forest | Between two forest root domains |
| Shortcut | Makes logins in a large forest faster |

**Transitive** means that the trust continues to further domains. **One-way** means that only users of the trusted domain can use resources of the other.

## Why companies use trusts

A trust lets users of one domain work in another without a second account. Trusts appear when companies merge, open regional domains or work with partners. The new partner is often less protected, and its weaknesses then become a risk for the other side too.

| Term | Meaning |
|---|---|
| Trusting domain | Owns the resource |
| Trusted domain | Owns the users |
| Transitive | If A trusts B and B trusts C, then A trusts C |
| SID filtering | Removes foreign SIDs from tickets at the border |

The direction of access is the opposite of the direction of trust.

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

<details>
<summary><b>Test 2: Look into a trusted domain</b></summary>

**Goal:** Learn what your account can read on the other side.

**Method:** Give the name of the other domain to normal queries.

**Steps**

1. Confirm that the domain is in scope.
2. List its users:

```powershell
Get-DomainUser -Domain child.example.local | Select samaccountname
```

3. Query trusts and hosts with a Windows tool:

```cmd
netdom query /domain:example.local trust
netdom query /domain:example.local dc
netdom query /domain:example.local workstation
```

4. In BloodHound, use the query **Map Domain Trusts**.

</details>

## Reading the results

| Field in `Get-ADTrust` | Meaning |
|---|---|
| `Direction : BiDirectional` | Both sides trust each other |
| `IntraForest : True` | Parent-child trust inside the forest |
| `ForestTransitive : True` | Trust between two forests |
| `SIDFilteringQuarantined : False` | Strict filtering is off. This is normal inside a forest |

---

Previous: [Group Policy abuse](24-gpo-abuse.md) | Next: [Child to parent domain](26-child-to-parent.md)
