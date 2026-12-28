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

**On this page:** [What it is](#what-it-is) · [Why it exists](#why-it-exists) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

| Type | Meaning | Main risk |
|---|---|---|
| Unconstrained | The service receives the user's full ticket | Any user that connects can be impersonated |
| Constrained | The service can act as users for named services | Control of the account gives access to those services |
| Resource-based (RBCD) | The target decides who may act as users | Write access to the target object is enough |

## Why it exists

A web server may need to read a database **as the user** who opened the page. For this, the server must act for the user on a second system. This is delegation.

1. The user logs in to the web server.
2. With unconstrained delegation, the user's TGT is sent along.
3. The web server keeps the TGT in memory.
4. It asks the KDC for a database ticket in the name of the user.

If an attacker controls the web server, all stored TGTs can be used. This is why unconstrained delegation is dangerous. Constrained delegation allows only the services in the list `msDS-AllowedToDelegateTo`.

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

## Reading the results

- **Unconstrained** on a host that is not a domain controller: high risk. An administrator who connects leaves a TGT there.
- **`TRUSTED_TO_AUTH_FOR_DELEGATION`**: the account can create a ticket for a user who did not log in with Kerberos.
- A service such as `cifs/HOST01` in the list can often be changed to another service on the same host, because the service name in the ticket is not protected.

## Mitigation

- Replace unconstrained delegation with constrained or resource-based delegation.
- Add privileged users to Protected Users, or mark them as sensitive and not delegable.
- Set the machine account quota (`ms-DS-MachineAccountQuota`) to 0.

---

Previous: [Ticket and hash attacks](15-ticket-attacks.md) | Next: [ACL abuse: weak object permissions](17-acl-abuse.md)
