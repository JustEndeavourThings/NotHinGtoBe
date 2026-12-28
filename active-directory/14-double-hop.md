[Home](../README.md) / [Active Directory](README.md) / Active Directory: Lateral movement

# Kerberos double hop

> Why a WinRM session cannot reach a second host, and safe ways to work with it.

## What it is

With WinRM and Kerberos, the first host receives only a service ticket, not the password or TGT. It cannot log in to a second host for you, so commands against the domain fail with an access error.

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

Previous: [Privileged access (RDP, WinRM, SQL)](13-privileged-access.md) | Next: [noPac, PrintNightmare and PetitPotam](15-recent-vulnerabilities.md)
