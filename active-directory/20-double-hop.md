[Home](../README.md) / [Active Directory](README.md) / Active Directory: Lateral movement

# Kerberos double hop problem

> Why a WinRM session cannot reach a second host, and safe ways to work with it.

**On this page:** [What it is](#what-it-is) · [Why it happens](#why-it-happens) · [Tests](#tests) · [Notes for defenders](#notes-for-defenders)

## What it is

With WinRM and Kerberos, the first host receives only a service ticket, not the password or TGT. It cannot log in to a second host for you, so commands against the domain fail with an access error.

## Why it happens

| Login type | What reaches the first host | Second host |
|---|---|---|
| RDP | Password or TGT | Works |
| PsExec with a password | Password | Works |
| WinRM with Kerberos | Only a ticket for this host | Fails |

1. You log in to host A with WinRM.
2. Host A receives a service ticket that is valid only for host A.
3. You ask host A to read something on the domain controller.
4. Host A has no TGT for you and cannot request a new ticket.
5. The request fails.

If host A has unconstrained delegation, your TGT is sent to it and the problem does not appear.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Confirm the problem</b></summary>

**Goal:** Check whether the session holds a TGT.

**Method:** List the tickets.

**Steps**

1. In the session, run:

```cmd
klist
```

2. If there is no ticket for `krbtgt`, the session cannot reach other hosts.

</details>

<details>
<summary><b>Test 2: Send a credential with each command</b></summary>

**Goal:** Query the domain from the session.

**Method:** Create a credential object and pass it to the command.

**Steps**

1. Create the object:

```powershell
$p = Read-Host -AsSecureString
$cred = New-Object System.Management.Automation.PSCredential('EXAMPLE\USER',$p)
```

2. Use it:

```powershell
Get-DomainUser -SPN -Credential $cred | Select samaccountname
```

</details>

<details>
<summary><b>Test 3: Use a session configuration</b></summary>

**Goal:** Run all commands in the session with one credential.

**Method:** Register a configuration on the host. This needs administrator rights and a full PowerShell session, not evil-winrm.

**Steps**

1. Register it. This restarts WinRM and closes the session:

```powershell
Register-PSSessionConfiguration -Name TestSession -RunAsCredential EXAMPLE\USER
Restart-Service WinRM
```

2. Connect with it and check `klist`:

```powershell
Enter-PSSession -ComputerName HOST01 -Credential EXAMPLE\USER -ConfigurationName TestSession
```

3. Remove it after the test:

```powershell
Unregister-PSSessionConfiguration -Name TestSession
```

</details>

## Notes for defenders

- Do not solve this with CredSSP or unconstrained delegation. Both expose credentials on the first host.
- Use resource-based constrained delegation if a service really needs a second hop.

---

Previous: [Privileged access: RDP, WinRM and SQL Server](19-privileged-access.md) | Next: [Example attack path](21-attack-path.md)
