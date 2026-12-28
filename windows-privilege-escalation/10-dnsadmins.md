[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Privileged groups

# DnsAdmins

| Reference | Details |
|---|---|
| **Summary** | Group members can make the DNS service load a DLL. |
| **Impact** | Command execution as `SYSTEM` on the domain controller that runs DNS. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html), [CWE-427](https://cwe.mitre.org/data/definitions/427.html) |
| **Tools** | dnscmd |
| **Remediation** | Keep the group empty and monitor DNS plugin settings. |
| **Practice** | 3 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [Why it works](#why-it-works) · [Checking the right to restart DNS](#checking-the-right-to-restart-dns) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Why WPAD matters](#why-wpad-matters) · [Mitigation](#mitigation)

## What it is

The DNS service supports plugin DLLs. Members of DnsAdmins can set the path of the plugin. When the service restarts, it loads the DLL as `SYSTEM`. DNS usually runs on a domain controller.

## Why it works

1. The DNS service runs as `SYSTEM`, normally on a domain controller.
2. It can load one extra DLL, whose path is stored in the registry value `ServerLevelPluginDll`.
3. DnsAdmins may set this value through the DNS management interface. Windows does not check the DLL.
4. The DLL is loaded the next time the service starts.

Membership does not automatically give the right to restart DNS. A tester must check that right separately, or wait for a restart.

## Checking the right to restart DNS

1. Find the SID of the user with `whoami /user`.
2. Read the service permissions with `sc.exe sdshow DNS`.
3. Look for an entry that contains the SID or one of its groups:

| Code | Right |
|---|---|
| `RP` | Start the service |
| `WP` | Stop the service |
| `DC` | Change the service settings |

In PowerShell, write `sc.exe`, because `sc` is a short name for `Set-Content`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Confirm the risk without a change</b></summary>

**Goal:** Show that the path exists without risking DNS.

**Method:** Check membership, the current setting and the right to restart the service.

**Steps**

1. Check membership:

```powershell
Get-ADGroupMember -Identity DnsAdmins
```

2. Check whether a plugin is already set:

```cmd
reg query \\DC01\HKLM\SYSTEM\CurrentControlSet\Services\DNS\Parameters /v ServerLevelPluginDll
```

3. Check who can stop and start the service:

```cmd
sc.exe sdshow DNS
```

4. Report membership plus restart rights. This is normally enough evidence.

</details>

<details>
<summary><b>Test 2: Load a test DLL in a lab</b></summary>

**Goal:** Prove command execution.

**Method:** Set the plugin, restart DNS, then remove the setting.

**Steps**

1. Use a lab or an approved maintenance window. An incorrect DLL stops DNS for the whole domain.
2. Set the path to a harmless test DLL:

```cmd
dnscmd.exe /config /serverlevelplugindll C:\Test\test.dll
```

3. Restart the service:

```cmd
sc.exe stop dns
sc.exe start dns
```

4. Remove the setting, restart DNS and test name resolution:

```cmd
reg delete HKLM\SYSTEM\CurrentControlSet\Services\DNS\Parameters /v ServerLevelPluginDll
```

</details>

<details>
<summary><b>Test 3: Check for WPAD control</b></summary>

**Goal:** Find out whether a member could redirect proxy traffic.

**Method:** Check the DNS block list and the WPAD record.

**Steps**

1. Read the block list. It should contain `wpad` and `isatap`:

```powershell
Get-DnsServerGlobalQueryBlockList
```

2. Check whether a WPAD record exists:

```powershell
Resolve-DnsName wpad.example.local
```

3. Report if the list is off or incomplete.

</details>

## Reading the results

| Message | Meaning |
|---|---|
| `Registry property serverlevelplugindll successfully reset` | The value was set |
| `ERROR_ACCESS_DENIED 5` | The user is not a member, or has not logged on again since joining |
| DNS does not start | The DLL did not answer as the service expects. Remove the value at once |

## Why WPAD matters

Windows clients can search for a host named `wpad` to find a proxy. The DNS block list stops this name from being answered. A DNS administrator can turn the list off and create the record, which would send web traffic and logins to another host. Reporting the right to do so is enough. If it is tested, restore the list and delete the record.

## Mitigation

- Keep DnsAdmins empty, or limit it to domain administrators.
- Alert on changes to `ServerLevelPluginDll`.
- Keep the global query block list on.

---

Previous: [Event Log Readers](09-event-log-readers.md) | Next: [Hyper-V Administrators](11-hyper-v-administrators.md)
