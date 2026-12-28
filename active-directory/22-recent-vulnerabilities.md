[Home](../README.md) / [Active Directory](README.md) / Active Directory: Vulnerabilities and misconfigurations

# Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam

| Reference | Details |
|---|---|
| **Summary** | Known vulnerabilities that lead from a normal user to domain control. |
| **Impact** | Full control of the domain. |
| **Typical severity** | Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html) |
| **Tools** | NetExec, rpcdump.py |
| **Remediation** | Install the updates and apply the extra settings that each one needs. |
| **Practice** | 3 step-by-step tests |

**On this page:** [Overview](#overview) · [How each one works](#how-each-one-works) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Signs in the logs](#signs-in-the-logs) · [Mitigation](#mitigation)

## Overview

| Name | Reference | Needs |
|---|---|---|
| noPac (SamAccountName spoofing) | CVE-2021-42278, CVE-2021-42287 | A domain account and the right to add a computer |
| PrintNightmare | CVE-2021-34527, CVE-2021-1675 | A domain account and the Print Spooler on the target |
| PetitPotam | CVE-2021-36942 | Network access, plus AD CS web enrollment for a full attack |

> **Warning:** Use the checks below on live systems. The full exploits can create computer accounts, crash the Print Spooler or leave files behind. Run them only in a lab or with written approval.

## How each one works

**noPac** combines two flaws:

1. A normal user may add a computer account. By default ten are allowed.
2. The user renames it to the name of a domain controller, without the `$` at the end.
3. The user requests a TGT for that name and renames the account back.
4. The user requests a service ticket. The KDC no longer finds the name and adds the `$` itself.
5. The ticket is now valid for the real domain controller.

**PrintNightmare** uses the function that installs printer drivers. The Print Spooler did not check the rights correctly, so a normal user could load a DLL as `SYSTEM`, also over the network.

**PetitPotam** forces a domain controller to log in to another host through the file encryption protocol. If this login is relayed to the web page of a certificate server, the attacker receives a certificate for the domain controller. With the certificate, a TGT and then domain hashes can be requested.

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

## Reading the results

| Result | Meaning |
|---|---|
| noPac check: both tickets have the same size | Probably patched |
| noPac check: the ticket without PAC is smaller | Vulnerable |
| Machine account quota `0` | Normal users cannot add computers. noPac is much harder |
| `MS-RPRN` or `MS-PAR` in the list | The Print Spooler can be reached |
| Web enrollment answers over HTTP | Relay is possible if EPA is not required |

The update for PetitPotam closed one function only. The settings on the certificate server are the real protection.

## Signs in the logs

- New computer accounts from a normal user: event 4741.
- A computer account that is renamed: event 4781.
- Certificate requests for a domain controller from an unknown address: events 4886 and 4887.
- Unknown services on a domain controller: event 7045.

## Mitigation

- Install the updates on all domain controllers.
- Set the machine account quota to 0.
- Turn off the Print Spooler on domain controllers.
- On AD CS, turn off web enrollment, or require HTTPS and EPA.
- Require SMB and LDAP signing.

---

Previous: [Example attack path](21-attack-path.md) | Next: [Miscellaneous misconfigurations](23-misconfigurations.md)
