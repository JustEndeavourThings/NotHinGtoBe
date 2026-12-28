[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Situational awareness

> Networks, neighbors and protections to understand before any other step.

**On this page:** [What it is](#what-it-is) · [Network information](#network-information) · [Protections](#protections) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Next step](#next-step)

## What it is

Situational awareness means that you know **where you are** before you act. On a new host, answer three questions first:

1. Which networks is this host connected to?
2. Which other systems does it talk to?
3. Which protections watch or block programs here?

The answers show new targets, prevent mistakes and explain why a tool may fail.

## Network information

| Information | Why it matters |
|---|---|
| Network interfaces | A host with two or more networks is **dual-homed**. It can give access to systems that you could not reach before |
| Routing table | Shows known networks and the gateway for each one |
| ARP cache | Shows hosts that were contacted recently. Administrators may use RDP or WinRM to reach them |
| DNS servers and domain | In a domain, the DNS server is often a domain controller |

## Protections

| Protection | What it does |
|---|---|
| Antivirus | Detects known files and scripts |
| EDR | Watches behavior and can report normal commands such as `net.exe` or `tasklist` |
| AppLocker | Controls which programs, scripts and installers a user may run |

A blocked tool is a positive result for the client. Record it, and ask before you continue in another way.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Map the networks of the host</b></summary>

**Goal:** Find other networks and systems that this host can reach.

**Method:** Read the interfaces, ARP cache and routes with built-in commands.

**Steps**

1. List the interfaces:

```cmd
ipconfig /all
```

2. List hosts that were contacted recently:

```cmd
arp -a
```

3. List the routes:

```cmd
route print
```

4. Write down each network, the gateway, the DNS servers and the domain name.
5. Check with the client that a newly found network is in the scope. To use it, see [Pivoting](../7.%20Network%20Pentesting/22-pivoting.md).

</details>

<details>
<summary><b>Test 2: Check Microsoft Defender</b></summary>

**Goal:** Learn whether real-time protection is active.

**Method:** Read the status. A normal user can do this.

**Steps**

1. Run:

```powershell
Get-MpComputerStatus | Select AntivirusEnabled,RealTimeProtectionEnabled,BehaviorMonitorEnabled,IoavProtectionEnabled,AntivirusSignatureLastUpdated
```

2. Compare the values with the table under **Reading the results**.

</details>

<details>
<summary><b>Test 3: List and test AppLocker rules</b></summary>

**Goal:** Learn which programs the user may run.

**Method:** Read the active rules, then test single programs against them.

**Steps**

1. List the rules that apply to this host:

```powershell
Get-AppLockerPolicy -Effective | Select -ExpandProperty RuleCollections
```

2. Test one program for the group Everyone:

```powershell
Get-AppLockerPolicy -Effective | Test-AppLockerPolicy -Path C:\Windows\System32\cmd.exe -User Everyone
```

3. Repeat step 2 for `powershell.exe` and `powershell_ise.exe`.
4. If a rule allows a whole folder, check whether users can write to a subfolder:

```cmd
accesschk.exe /accepteula -uwds Users C:\Windows
```

</details>

## Reading the results

**`ipconfig /all`**

| Line | Meaning |
|---|---|
| Two adapters with different IPv4 networks | The host is dual-homed |
| `Media disconnected` | The adapter is not in use |
| `Primary Dns Suffix` is empty | The host is probably not in a domain |
| `DHCP Enabled: No` | The address was set by hand, which is common for servers |

**`arp -a`**

| Type | Meaning |
|---|---|
| `dynamic` | A real neighbor that was contacted recently |
| `static` with `224.` or `255.` | Multicast or broadcast. Ignore it |

**`route print`**

| Entry | Meaning |
|---|---|
| `0.0.0.0` | Default route. Two of them mean two gateways |
| `On-link` | The network is directly connected |
| Persistent route | Added by an administrator, so it points to a network that matters |

**Defender**

| Value | Meaning |
|---|---|
| `AntivirusEnabled: True`, `RealTimeProtectionEnabled: False` | The service runs, but files are not checked when they are opened. Report it |
| `BehaviorMonitorEnabled: False` | Suspicious behavior is not watched |
| Old signature date | New threats are not known |

**AppLocker**

| Field | Meaning |
|---|---|
| `PathConditions` | Folder or file that the rule covers |
| `PublisherConditions` | Signature that the rule covers |
| `UserOrGroupSid` | `S-1-1-0` is Everyone, `S-1-5-32-544` is Administrators |
| `Action` | `Allow` or `Deny`. A deny rule always wins |

The test answers `Allowed`, `Denied` or `DeniedByDefault`. The last one means that no rule allows the program. The default rules allow everything in `Program Files` and `Windows`, so a writable folder inside them weakens the policy.

## Next step

Continue with [Initial enumeration](04-initial-enumeration.md) for the system, users and services.

---

Previous: [Useful tools](02-useful-tools.md) | Next: [Initial enumeration](04-initial-enumeration.md)
