[Home](../README.md) / [Active Directory](README.md) / Active Directory: Enumeration

# Security controls

> Review of the protections in a domain before further tests.

## Why this is checked first

Controls differ between hosts of the same company. Knowing them explains why a command fails and shows which hosts are protected less. The result is also part of the report.

| Control | What it does |
|---|---|
| Microsoft Defender | Detects known tools and behavior |
| AppLocker | Allows or blocks programs by path, publisher or hash |
| Constrained Language Mode | Limits PowerShell to basic functions |
| LAPS | Gives each host its own local administrator password and changes it regularly |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Check host protections</b></summary>

**Goal:** Know which controls can affect the test.

**Method:** Read the settings only.

**Steps**

1. Check Defender:

```powershell
Get-MpComputerStatus
```

2. Check AppLocker:

```powershell
Get-AppLockerPolicy -Effective | Select -ExpandProperty RuleCollections
```

3. Check the PowerShell language mode. `ConstrainedLanguage` blocks many scripts:

```powershell
$ExecutionContext.SessionState.LanguageMode
```

</details>

<details>
<summary><b>Test 2: Check who can read LAPS passwords</b></summary>

**Goal:** Find groups that can read local administrator passwords.

**Method:** Use LAPSToolkit for the older version of LAPS.

**Steps**

1. List the delegated groups and the hosts:

```powershell
Import-Module .\LAPSToolkit.ps1
Find-LAPSDelegatedGroups
Find-AdmPwdExtendedRights
Get-LAPSComputers
```

2. Report groups that do not need this right, and hosts without LAPS.
3. For the current Windows LAPS, use `Find-LapsADExtendedRights -Identity OU_NAME`.

</details>

## Reading the results

- `RealTimeProtectionEnabled : True` means that Defender is active.
- An AppLocker rule for one PowerShell path does not cover other copies, such as the 32-bit version or `powershell_ise.exe`. Report this gap.
- `FullLanguage` means that PowerShell is not limited.
- In the LAPS results, check each group. Members can read the local administrator password of those hosts.
- A user who joined a computer to the domain may have **All Extended Rights** on it, which includes the LAPS password.

---

Previous: [Password spraying](07-password-spraying.md) | Next: [Enumeration with an account](09-credentialed-enumeration.md)
