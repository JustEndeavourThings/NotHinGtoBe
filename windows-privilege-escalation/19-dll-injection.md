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
| **Practice** | 2 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [What a DLL is](#what-a-dll-is) · [How injection works](#how-injection-works) · [The DLL search order](#the-dll-search-order) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

| Technique | Meaning |
|---|---|
| Injection | Code is placed in another running process |
| Reflective injection | The DLL is loaded from memory, not from disk |
| Hijacking | The program finds the wrong DLL because of its search order |

With safe search mode, Windows looks in the program folder, the system folders, the current folder and then the folders in `PATH`.

## What a DLL is

A Dynamic Link Library is a file with functions that several programs share. A program loads it when it needs a function. The code of the DLL then runs **inside** that program, with the same rights. This is why control over a DLL means control over the program.

## How injection works

Injection has legitimate uses, such as updating a running program. The classic method has these stages:

| Stage | Windows function |
|---|---|
| Open the target process | `OpenProcess` |
| Reserve memory in it | `VirtualAllocEx` |
| Write the DLL path to that memory | `WriteProcessMemory` |
| Find the address of the load function | `GetProcAddress` for `LoadLibrary` |
| Start a thread that loads the DLL | `CreateRemoteThread` |

**Manual mapping** and **reflective injection** place the DLL in memory without `LoadLibrary`. The loader does the work of Windows: it copies the sections, connects imported functions and starts `DllMain`.

Defenders can see injection through remote threads (Sysmon event 8), access to other processes (event 10) and executable memory that belongs to no file.

## The DLL search order

If a program gives only a name and not a full path, Windows searches in this order. Safe search mode is on by default.

| Place | Safe mode on | Safe mode off |
|---|---|---|
| Program folder | 1 | 1 |
| System folder | 2 | 3 |
| 16-bit system folder | 3 | 4 |
| Windows folder | 4 | 5 |
| Current folder | 5 | 2 |
| Folders in `PATH` | 6 | 6 |

The setting is `SafeDllSearchMode` under `HKLM\SYSTEM\CurrentControlSet\Control\Session Manager`. The value `1` turns it on.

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

<details>
<summary><b>Test 2: Check whether an existing DLL can be replaced</b></summary>

**Goal:** Show that a program loads a DLL from a folder that users can change.

**Method:** Watch which DLLs are loaded, then build a proxy DLL in a lab.

**Steps**

1. In Process Monitor, set **Process Name** to the program and **Operation** to `Load Image`. Start the capture before the program.
2. Note the path of each DLL that is not in a Windows folder.
3. Check the folder with `icacls`.
4. In a lab, rename the original from `library.dll` to `library.o.dll`.
5. Build a test DLL named `library.dll` that has the same function. It calls the original and returns its result:

```c
#include <windows.h>
typedef int (*AddFunc)(int, int);

__declspec(dllexport) int Add(int a, int b) {
    HMODULE original = LoadLibraryA("library.o.dll");
    if (!original) return -1;
    AddFunc add = (AddFunc)GetProcAddress(original, "Add");
    OutputDebugStringA("Proxy DLL was loaded");
    return add ? add(a, b) : -1;
}
```

6. Start the program. It should work normally and the debug message proves that your DLL was used.
7. Restore the original file name.

This method is called **DLL proxying**. The program keeps working, because calls are passed to the original.

</details>

## Reading the results

- `NAME NOT FOUND` for a `.dll` path means that Windows looked there and continued. It matters only if users can write to that folder.
- A 32-bit program needs a 32-bit DLL. The wrong type gives an error.
- If a missing DLL is supplied, Windows calls its `DllMain` with `DLL_PROCESS_ATTACH` as soon as it is loaded.
- If no events appear, close the program, start the capture and open the program again.

## Mitigation

- Use full paths and signed DLLs.
- Do not let users write to program folders or folders in the system `PATH`.
- Monitor unsigned DLLs in privileged processes.

---

Previous: [Vulnerable third-party services](18-vulnerable-services.md) | Next: [Credential hunting](20-credential-hunting.md)
