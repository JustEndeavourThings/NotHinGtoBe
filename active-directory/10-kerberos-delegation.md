[Home](../README.md) / [Active Directory](README.md) / Active Directory: Kerberos

# Kerberos delegation

| Reference | Details |
|---|---|
| **Summary** | A service can act as other users on further systems. |
| **Impact** | Impersonation of any user, up to domain administrator. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-441](https://cwe.mitre.org/data/definitions/441.html) |
| **Tools** | PowerView, findDelegation.py, Rubeus |
| **Remediation** | Remove unconstrained delegation and protect privileged accounts. |
| **Practice** | 1 step-by-step test |

## What it is

| Type | Meaning | Main risk |
|---|---|---|
| Unconstrained | The service receives the user's full ticket | Any user that connects can be impersonated |
| Constrained | The service can act as users for named services | Control of the account gives access to those services |
| Resource-based (RBCD) | The target decides who may act as users | Write access to the target object is enough |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Find delegation settings</b></summary>

*This test was not in my original notes. The steps come from general knowledge and have not been run yet, so check each one as you go.*

**Goal:** List accounts and hosts with delegation.

**Method:** Read the settings from the directory.

**Steps**

1. From Linux:

```bash
findDelegation.py example.local/USER -dc-ip DC_IP
```

2. From Windows with PowerView:

```powershell
Get-DomainComputer -Unconstrained | Select dnshostname
Get-DomainUser -TrustedToAuth | Select samaccountname,msds-allowedtodelegateto
Get-DomainComputer -TrustedToAuth | Select dnshostname,msds-allowedtodelegateto
```

3. Ignore domain controllers in the unconstrained list. They have this setting by default.
4. Report other hosts and the services they can reach.

</details>

## Mitigation

- Replace unconstrained delegation with constrained or resource-based delegation.
- Add privileged users to Protected Users, or mark them as sensitive and not delegable.
- Set the machine account quota (`ms-DS-MachineAccountQuota`) to 0.

---

Previous: [AS-REP roasting](09-as-rep-roasting.md) | Next: [Weak object permissions (ACL)](11-acl-abuse.md)
