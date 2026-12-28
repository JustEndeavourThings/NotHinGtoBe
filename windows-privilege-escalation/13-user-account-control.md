[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: System weaknesses

# User Account Control (UAC)

| Reference | Details |
|---|---|
| **Summary** | An administrator process can gain full rights without the approval prompt. |
| **Impact** | A program started by an administrator gains high integrity without consent. |
| **Typical severity** | Low to Medium |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | reg, UACME |
| **Remediation** | Set UAC to "Always notify" and use separate administrator accounts. |
| **Practice** | 1 step-by-step test |

## What it is

With UAC, an administrator works with a limited token until a prompt is approved. Microsoft does not treat UAC as a security boundary, so many bypasses exist. A bypass needs an account that is already a local administrator.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Review the UAC level</b></summary>

**Goal:** Find out whether the prompt can be avoided.

**Method:** Read the policy values and the Windows build.

**Steps**

1. Check that UAC is on (`1`):

```cmd
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System /v EnableLUA
```

2. Read the prompt level. `2` is "Always notify" and `5` is the default:

```cmd
reg query HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System /v ConsentPromptBehaviorAdmin
```

3. Read the build number:

```powershell
[Environment]::OSVersion.Version
```

4. Compare the build with the methods listed in the UACME project. Test one only in a lab or with approval.

</details>

## Mitigation

- Set the level to "Always notify".
- Do not use administrator accounts for daily work.
- Install updates.

---

Previous: [Server Operators](12-server-operators.md) | Next: [Weak service and file permissions](14-weak-permissions.md)
