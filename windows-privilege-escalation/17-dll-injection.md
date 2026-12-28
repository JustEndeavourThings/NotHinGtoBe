[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: System weaknesses

# DLL injection and hijacking

| Reference | Details |
|---|---|
| **Summary** | A privileged program loads a DLL from a place that a user controls. |
| **Impact** | Code runs with the rights of the program, up to `SYSTEM`. |
| **Typical severity** | High |
| **CWE** | [CWE-427](https://cwe.mitre.org/data/definitions/427.html) |
| **Tools** | Process Monitor, Process Explorer |
| **Remediation** | Load DLLs from full paths and protect program folders. |
| **Practice** | 1 step-by-step test |

## What it is

| Technique | Meaning |
|---|---|
| Injection | Code is placed in another running process |
| Reflective injection | The DLL is loaded from memory, not from disk |
| Hijacking | The program finds the wrong DLL because of its search order |

With safe search mode, Windows looks in the program folder, the system folders, the current folder and then the folders in `PATH`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Find a missing DLL</b></summary>

**Goal:** Find a DLL that a privileged program looks for in a writable folder.

**Method:** Watch file access in a copy of the program on a test machine.

**Steps**

1. Install the same version on a test machine where you are an administrator.
2. Open Process Monitor and set these filters:

| Column | Relation | Value |
|---|---|---|
| Process Name | is | the program |
| Result | is | NAME NOT FOUND |
| Path | ends with | .dll |

3. Start the program and list the folders it searches.
4. On the target, check for write access:

```cmd
icacls "C:\Path\To\Folder"
```

5. Prove it with a DLL that only writes a text file, then remove it.

</details>

## Mitigation

- Use full paths and signed DLLs.
- Do not let users write to program folders or folders in the system `PATH`.
- Monitor unsigned DLLs in privileged processes.

---

Previous: [Vulnerable third-party services](16-vulnerable-services.md) | Next: [Credential hunting](18-credential-hunting.md)
