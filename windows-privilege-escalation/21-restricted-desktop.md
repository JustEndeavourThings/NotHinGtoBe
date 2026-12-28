[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Other techniques

# Restricted desktop breakout

| Reference | Details |
|---|---|
| **Summary** | A user leaves a locked-down desktop, such as Citrix, and runs other programs. |
| **Impact** | Access to the server behind the published application. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-693](https://cwe.mitre.org/data/definitions/693.html) |
| **Tools** | Dialog boxes, Paint |
| **Remediation** | Use application control and hide drives in file dialogs. |
| **Practice** | 1 step-by-step test |

## What it is

Companies publish single applications through Citrix, Remote Desktop or kiosk mode. If the application can open a file dialog, the user may reach the file system from there.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Leave the published application</b></summary>

**Goal:** Open a file, folder or terminal that should be blocked.

**Method:** Use the file dialog of an allowed program.

**Steps**

1. Open an allowed program, such as Paint, and choose **File > Open**.
2. Enter a local path in the file name field. Set the type to **All Files**:

```
\\127.0.0.1\c$\Users\USER
```

3. Try a share on your test machine if outgoing SMB is allowed.
4. Right-click an allowed program and check whether **Open** starts it.
5. Check whether a shortcut or script file (`.lnk`, `.bat`) can start a program.
6. Record each dialog and program that worked.

After a breakout, continue with the [Enumeration checklist](03-enumeration-checklist.md).

</details>

## Mitigation

- Use AppLocker or App Control for Business with an allow list.
- Hide and block drives in file dialogs with Group Policy.
- Block outgoing SMB from published servers.

---

Previous: [Pillaging](20-pillaging.md) | Next: [Attacks that need a user](22-user-interaction.md)
