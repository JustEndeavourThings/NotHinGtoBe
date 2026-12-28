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

## What it is

The DNS service supports plugin DLLs. Members of DnsAdmins can set the path of the plugin. When the service restarts, it loads the DLL as `SYSTEM`. DNS usually runs on a domain controller.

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

## Mitigation

- Keep DnsAdmins empty, or limit it to domain administrators.
- Alert on changes to `ServerLevelPluginDll`.
- Keep the global query block list on.

---

Previous: [Event Log Readers](08-event-log-readers.md) | Next: [Hyper-V Administrators](10-hyper-v-administrators.md)
