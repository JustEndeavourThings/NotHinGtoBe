[Home](../README.md) / [Active Directory](README.md) / Active Directory: Vulnerabilities and misconfigurations

# noPac, PrintNightmare and PetitPotam

| Reference | Details |
|---|---|
| **Summary** | Known vulnerabilities that lead from a normal user to domain control. |
| **Impact** | Full control of the domain. |
| **Typical severity** | Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html) |
| **Tools** | NetExec, rpcdump.py |
| **Remediation** | Install the updates and apply the extra settings that each one needs. |
| **Practice** | 3 step-by-step tests |

## Overview

| Name | Reference | Needs |
|---|---|---|
| noPac (SamAccountName spoofing) | CVE-2021-42278, CVE-2021-42287 | A domain account and the right to add a computer |
| PrintNightmare | CVE-2021-34527, CVE-2021-1675 | A domain account and the Print Spooler on the target |
| PetitPotam | CVE-2021-36942 | Network access, plus AD CS web enrollment for a full attack |

> **Warning:** Use the checks below on live systems. The full exploits can create computer accounts, crash the Print Spooler or leave files behind. Run them only in a lab or with written approval.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Check for noPac</b></summary>

**Goal:** Find out whether the DC is patched.

**Method:** Compare the size of two tickets. The check does not change the domain.

**Steps**

1. Run the check:

```bash
nxc smb DC_IP -u USER -p 'PASSWORD' -M nopac
```

2. Check how many computers a normal user may add. The default is 10:

```bash
nxc ldap DC_IP -u USER -p 'PASSWORD' -M maq
```

</details>

<details>
<summary><b>Test 2: Check for PrintNightmare</b></summary>

**Goal:** Find hosts where the Print Spooler can be reached.

**Method:** Look for the print protocols in the RPC list.

**Steps**

1. Run the check:

```bash
rpcdump.py @DC_IP | grep -E 'MS-RPRN|MS-PAR'
```

2. If they appear, check the patch level and the Point and Print policy with the client.

</details>

<details>
<summary><b>Test 3: Check for coercion and relay</b></summary>

**Goal:** Find out whether a DC login can be relayed to a certificate server.

**Method:** Check three conditions without an attack.

**Steps**

1. Check for coercion:

```bash
nxc smb DC_IP -u USER -p 'PASSWORD' -M coerce_plus
```

2. Find certificate servers:

```bash
nxc ldap DC_IP -u USER -p 'PASSWORD' -M adcs
```

3. Check whether `http://CA_HOST/certsrv/` answers without HTTPS, or without Extended Protection for Authentication (EPA).
4. Report the combination. Together these conditions allow domain compromise.

</details>

## Mitigation

- Install the updates on all domain controllers.
- Set the machine account quota to 0.
- Turn off the Print Spooler on domain controllers.
- On AD CS, turn off web enrollment, or require HTTPS and EPA.
- Require SMB and LDAP signing.

---

Previous: [Kerberos double hop](14-double-hop.md) | Next: [Other misconfigurations](16-misconfigurations.md)
