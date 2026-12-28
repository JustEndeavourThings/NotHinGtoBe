[Home](../README.md) / [Active Directory](README.md) / Active Directory: Enumeration

# Enumeration with an account

> Collection of users, groups, shares, sessions and attack paths.

**On this page:** [What to collect](#what-to-collect) · [Commands explained](#commands-explained) · [Tests](#tests) · [Reading BloodHound](#reading-bloodhound)

## What to collect

| Information | Why |
|---|---|
| Users with description and last logon | Find old accounts and notes |
| Groups, including nested ones | Membership in a group inside another group is easy to miss |
| Computers and versions | Find old systems |
| Shares and files | Find passwords and scripts |
| Sessions | Find where administrators are logged in |
| Rights and trusts | Find paths to other accounts and domains |

## Commands explained

| Command | Meaning |
|---|---|
| `nxc smb HOST --shares` | Shares with your rights: `READ` or `WRITE` |
| `nxc smb HOST --rid-brute` | Find accounts by counting the last part of the SID |
| `nxc smb HOST -M spider_plus --share NAME` | List all files of a share in a JSON file |
| `smbmap -r SHARE --dir-only` | Show only folders |
| `rpcclient -c "queryuser 0x1f4"` | Read the user with RID 500. `0x1f4` is 500 in hexadecimal |
| `Snaffler -s -d DOMAIN -o FILE -v data` | Print results, set domain, save, show only results |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Enumerate from Linux</b></summary>

**Goal:** Learn the structure of the domain with a normal account.

**Method:** Query SMB and LDAP, then collect BloodHound data.

**Steps**

1. List users, groups, sessions and shares:

```bash
nxc smb DC_IP -u USER -p 'PASSWORD' --users
nxc smb DC_IP -u USER -p 'PASSWORD' --groups
nxc smb HOST_IP -u USER -p 'PASSWORD' --loggedon-users
nxc smb HOST_IP -u USER -p 'PASSWORD' --shares
```

2. List files on a share:

```bash
smbmap -u USER -p 'PASSWORD' -d example.local -H HOST_IP -r SHARE
```

3. List members of privileged groups, including nested ones:

```bash
python3 windapsearch.py --dc-ip DC_IP -u USER@example.local -p 'PASSWORD' --da
python3 windapsearch.py --dc-ip DC_IP -u USER@example.local -p 'PASSWORD' -PU
```

4. Collect BloodHound data:

```bash
bloodhound-python -u USER -p 'PASSWORD' -ns DC_IP -d example.local -c all --zip
```

</details>

<details>
<summary><b>Test 2: Enumerate from Windows</b></summary>

**Goal:** Collect the same information from a domain host.

**Method:** Use the Microsoft module, PowerView and SharpHound.

**Steps**

1. Use the Active Directory module:

```powershell
Import-Module ActiveDirectory
Get-ADDomain
Get-ADUser -Filter {ServicePrincipalName -ne "$null"} -Properties ServicePrincipalName
Get-ADTrust -Filter *
Get-ADGroupMember -Identity "Backup Operators"
```

2. Use PowerView:

```powershell
Import-Module .\PowerView.ps1
Get-DomainGroupMember -Identity "Domain Admins" -Recurse
Test-AdminAccess -ComputerName HOST01
```

3. Collect BloodHound data:

```cmd
SharpHound.exe -c All --zipfilename EXAMPLE
```

4. Search shares for credentials:

```cmd
Snaffler.exe -s -d example.local -o snaffler.log -v data
```

</details>

<details>
<summary><b>Test 3: Find attack paths in BloodHound</b></summary>

**Goal:** Find short paths to privileged groups.

**Method:** Import the data and start with the built-in queries.

**Steps**

1. Import the ZIP file.
2. Mark the accounts you control as **Owned**.
3. Run the queries for paths to Domain Admins, Kerberoastable users and hosts where Domain Users have administrator rights.
4. Check unsupported operating systems, and confirm that they still exist.
5. Confirm each path by hand. The data can be out of date.

</details>

<details>
<summary><b>Test 4: Enumerate with built-in tools only</b></summary>

**Goal:** Continue when no tools may be copied.

**Method:** Use commands that are part of Windows.

**Steps**

1. Check the host and the firewall:

```cmd
systeminfo
netsh advfirewall show allprofiles
qwinsta
```

2. Query the domain:

```cmd
net group /domain
net group "Domain Admins" /domain
net user USER /domain
```

3. Query LDAP with `dsquery`, if it is installed:

```cmd
dsquery user
dsquery * -filter "(userAccountControl:1.2.840.113556.1.4.803:=8192)" -attr sAMAccountName
```

The value `8192` finds domain controllers. The value `32` finds accounts with `PASSWD_NOTREQD`.

</details>

<details>
<summary><b>Test 5: Open a remote command with an administrator account</b></summary>

**Goal:** Confirm that an account has administrator rights on a host.

**Method:** Choose the Impacket tool that fits, and run one harmless command.

**Steps**

1. With a new service that runs as `SYSTEM`:

```bash
psexec.py example.local/USER@HOST_IP
```

2. With WMI, which runs as the user and creates no service:

```bash
wmiexec.py example.local/USER@HOST_IP
```

3. Run `whoami` and `hostname`, then type `exit`, so that psexec removes its service and file.

</details>

## Reading BloodHound

| Query | What it shows |
|---|---|
| Shortest paths to Domain Admins | The most direct ways to full control |
| Kerberoastable users | Accounts with an SPN |
| Computers with unsupported systems | Old hosts. Check that they still exist |
| Computers where Domain Users are local administrators | Every user controls the host |

An arrow means "has this right over". Click the edge to read an explanation and the way to prove it.

Snaffler uses colors for importance: black and red are the most important, then yellow and green.

---

Previous: [Security controls](08-security-controls.md) | Next: [PowerView reference](10-powerview-reference.md)
