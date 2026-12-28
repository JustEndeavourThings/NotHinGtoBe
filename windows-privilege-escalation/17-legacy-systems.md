[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: System weaknesses

# Legacy Windows systems

| Reference | Details |
|---|---|
| **Summary** | Unsupported Windows versions and how to test and report them. |
| **Impact** | Known vulnerabilities stay open, so attackers gain an easy foothold. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html) |
| **Tools** | systeminfo, Sherlock, Windows Exploit Suggester |
| **Remediation** | Replace the system, or isolate it until it can be replaced. |
| **Practice** | 1 step-by-step test |

**On this page:** [What it is](#what-it-is) · [Missing protections](#missing-protections) · [Impact](#impact) · [Tests](#tests) · [How to write the recommendation](#how-to-write-the-recommendation) · [Mitigation](#mitigation)

## What it is

A system is **end of life** when Microsoft stops normal security updates. Some companies buy extended updates, so ask before you report that no updates exist.

| System | End of normal support |
|---|---|
| Windows XP | 8 April 2014 |
| Windows Server 2003 | 14 July 2015 |
| Windows 7 | 14 January 2020 |
| Windows Server 2008 and 2008 R2 | 14 January 2020 |
| Windows 8.1 | 10 January 2023 |
| Windows Server 2012 and 2012 R2 | 10 October 2023 |
| Windows 10 | 14 October 2025 |

Old systems are common in hospitals, universities, factories and government. They remain because of cost, special hardware or software that runs nowhere else.

## Missing protections

| Protection | Windows 7 and Server 2008 R2 | Windows 10 and Server 2016 |
|---|---|---|
| Credential Guard | No | Yes |
| Remote Credential Guard | No | Yes |
| Device Guard (code integrity) | No | Yes |
| Control Flow Guard | No | Yes |
| AppLocker | Partial | Yes |
| Built-in Defender antivirus | Partial | Yes |

## Impact

- Public exploits exist for remote access and local escalation.
- Modern browsers and security software may no longer run.
- One old host can become the entry point to newer systems.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Assess an old host safely</b></summary>

**Goal:** Document the risk without an interruption.

**Method:** Read the version and updates first. Exploit only with approval.

**Steps**

1. Ask the client what the host does and whether it may be tested. Old systems can crash during a scan.
2. Read the version and the newest update:

```cmd
systeminfo
wmic qfe list brief
```

3. Save the output and compare it on your own machine:

```bash
python2 windows-exploit-suggester.py --update
python2 windows-exploit-suggester.py --database DATABASE.xls --systeminfo systeminfo.txt
```

4. Check how the host is separated from the network.
5. Report the version, end date, main vulnerabilities and network exposure.

</details>

## How to write the recommendation

| Situation | Useful advice |
|---|---|
| One forgotten server | Turn it off or upgrade it |
| Hundreds of payment terminals | Upgrade in steps and isolate them now |
| Medical or factory device | Place it in its own network, limit access and ask the vendor for a plan |

## Mitigation

- Keep an inventory with the end date of each system.
- Allow only the connections that the system needs.
- Do not use domain administrator accounts on old hosts.
- Buy extended updates if replacement takes longer.

---

Previous: [Kernel exploits and old systems](16-kernel-exploits.md) | Next: [Vulnerable third-party services](18-vulnerable-services.md)
