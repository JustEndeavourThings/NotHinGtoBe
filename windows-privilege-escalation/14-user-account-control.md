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

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Policy values](#policy-values) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

With UAC, an administrator works with a limited token until a prompt is approved. Microsoft does not treat UAC as a security boundary, so many bypasses exist. A bypass needs an account that is already a local administrator.

## Why it works

When an administrator logs on, Windows creates **two tokens**:

| Token | Integrity | Used for |
|---|---|---|
| Limited | Medium | Normal programs |
| Full | High | Programs approved in the UAC prompt |

Some Windows programs are trusted and receive the full token without a prompt. If one of them loads a file or reads a setting that the limited user can change, the user's code also runs with the full token.

One known example is `SystemPropertiesAdvanced.exe` on older Windows 10 builds. Its 32-bit version looked for the missing file `srrstr.dll`, also in a `PATH` folder of the user.

## Policy values

| Value in `Policies\System` | Default | Meaning |
|---|---|---|
| `EnableLUA` | 1 | UAC is on |
| `ConsentPromptBehaviorAdmin` | 5 | Prompt only for programs that are not part of Windows |
| `ConsentPromptBehaviorUser` | 3 | Normal users must enter administrator credentials |
| `PromptOnSecureDesktop` | 1 | The prompt appears on a protected desktop |
| `FilterAdministratorToken` | 0 | The built-in administrator (RID 500) has no prompt |
| `LocalAccountTokenFilterPolicy` | 0 or missing | Remote logons of local administrators are limited |

`ConsentPromptBehaviorAdmin` set to `2` is "Always notify". Set to `0`, it raises rights without any prompt.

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

## Reading the results

- `Mandatory Label\Medium Mandatory Level` in `whoami /groups` means that the terminal uses the limited token.
- After an elevation the label is `High`, and `whoami /priv` shows a much longer list.
- If the user is not in the Administrators group, a UAC bypass is not possible. Look for another weakness.

## Mitigation

- Set the level to "Always notify".
- Do not use administrator accounts for daily work.
- Install updates.

---

Previous: [Server Operators](13-server-operators.md) | Next: [Weak service and file permissions](15-weak-permissions.md)
