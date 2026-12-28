[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Privileged groups

# Print Operators

| Reference | Details |
|---|---|
| **Summary** | Group members can load drivers on a domain controller. |
| **Impact** | Loading a vulnerable driver gives code execution in the Windows kernel. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | whoami, Driver Block Rules |
| **Remediation** | Keep the group empty and turn on the vulnerable driver blocklist. |
| **Practice** | 1 step-by-step test |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Terms explained](#terms-explained) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

The group holds `SeLoadDriverPrivilege` and can log on to domain controllers. A signed but vulnerable driver can then be used to run code as `SYSTEM`. Since Windows 10 version 1803, a driver path under `HKEY_CURRENT_USER` no longer works, which blocks the best-known method.

## Why it works

A driver runs inside the Windows kernel, where no user permissions apply. Windows accepts only signed drivers, but some signed drivers contain serious flaws. `Capcom.sys` is the best-known example: it runs code that a normal program gives it. A user with `SeLoadDriverPrivilege` can load such a driver and then use its flaw.

## Terms explained

| Term | Meaning |
|---|---|
| `ImagePath` | Registry value with the path of the driver |
| `\??\C:\...` | Path form that the kernel uses |
| `Type` = `1` | The entry describes a kernel driver |
| `NtLoadDriver` | The Windows function that loads the driver |

The best-known method wrote these values under `HKEY_CURRENT_USER`, because a user can always write there.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Check the privilege and protections</b></summary>

**Goal:** Assess the risk without loading a driver.

**Method:** Check membership, the privilege, the Windows version and the blocklist.

**Steps**

1. Check the members:

```cmd
net localgroup "Print Operators"
```

2. In an elevated terminal, look for `SeLoadDriverPrivilege`:

```cmd
whoami /priv
```

3. Check the version and the blocklist:

```powershell
[Environment]::OSVersion.Version
Get-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\CI\Config" -Name VulnerableDriverBlocklistEnable
```

4. Load a driver only in a lab, because a mistake can crash the host.

</details>

## Reading the results

- If the privilege is missing in a normal terminal, repeat the check in an elevated one. UAC hides it.
- Before version 1803, membership normally means that the attack is possible.
- On newer versions, report the membership and explain that the public method is blocked.
- In a lab, unload the driver and delete its registry key after the test.

## Mitigation

- Keep the group empty.
- Turn on the Microsoft vulnerable driver blocklist and memory integrity.
- Alert on new drivers (Sysmon event 6).

---

Previous: [Hyper-V Administrators](14-hyper-v-administrators.md) | Next: [Server Operators](16-server-operators.md)
