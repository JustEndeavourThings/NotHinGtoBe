[Home](../README.md) / [Active Directory](README.md) / Active Directory: Enumeration

# Security controls

> Review of the protections in a domain before further tests.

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



---

Previous: [Password spraying](05-password-spraying.md) | Next: [Enumeration with an account](07-credentialed-enumeration.md)
