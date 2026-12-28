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
| **Practice** | 2 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Ways to test](#ways-to-test) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

Companies publish single applications through Citrix, Remote Desktop or kiosk mode. If the application can open a file dialog, the user may reach the file system from there.

## Why it works

A locked desktop usually hides buttons and blocks some paths in File Explorer. It does not always block the same action in another program. The **Open** and **Save as** windows are a small file manager, and nearly every program has them.

The method always has three stages:

1. **Open a dialog box** in an allowed program.
2. **Start a command** from that dialog box.
3. **Raise rights** from the terminal, as on any other host.

## Ways to test

| Way | Why it can work |
|---|---|
| UNC path to the own host | The policy blocks `C:\`, but not `\\127.0.0.1\c$` |
| Network share | Explorer is blocked, but the dialog box opens the share |
| Other file manager, such as Explorer++ | The policy applies only to Windows Explorer |
| Other registry editor | The policy blocks only `regedit.exe` |
| Changed shortcut | The **Target** field can point to another program |
| Script file | Windows starts the interpreter for `.bat` or `.vbs` |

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

<details>
<summary><b>Test 2: Test scripts and shortcuts</b></summary>

**Goal:** Find out whether a user can start a terminal.

**Method:** Use a file that the user may create.

**Steps**

1. Create a text file named `test.bat` with this content:

```cmd
cmd
```

2. Open it. If a terminal appears, scripts are not controlled.
3. Open **Properties** of an existing shortcut and check whether **Target** can be changed to `C:\Windows\System32\cmd.exe`.
4. Restore the shortcut and delete the file.

</details>

## Reading the results

- An opened folder shows a weak path restriction. An opened terminal shows missing application control. Report them separately.
- After a breakout, `AlwaysInstallElevated` and weak services are common next findings. See [Other techniques](25-misc-techniques.md).
- A new administrator account still works with a limited token until UAC is approved. See [User Account Control](14-user-account-control.md).

## Mitigation

- Use AppLocker or App Control for Business with an allow list.
- Hide and block drives in file dialogs with Group Policy.
- Block outgoing SMB from published servers.

---

Previous: [Pillaging](22-pillaging.md) | Next: [Attacks that need a user](24-user-interaction.md)
