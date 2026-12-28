[Home](../README.md) / [Active Directory](README.md) / Active Directory: Vulnerabilities and misconfigurations

# Miscellaneous misconfigurations

| Reference | Details |
|---|---|
| **Summary** | Exchange rights, passwords in the directory, SYSVOL scripts and DNS records. |
| **Impact** | Disclosure of passwords and paths to higher rights. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-522](https://cwe.mitre.org/data/definitions/522.html), [CWE-260](https://cwe.mitre.org/data/definitions/260.html), [CWE-732](https://cwe.mitre.org/data/definitions/732.html) |
| **Tools** | PowerView, NetExec, gpp-decrypt, adidnsdump |
| **Remediation** | Remove stored passwords and review old permissions. |
| **Practice** | 6 step-by-step tests |

**On this page:** [Why these findings are common](#why-these-findings-are-common) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## Why these findings are common

A domain often exists for many years. Administrators change, programs are replaced and old settings stay. Each point below was useful for someone once. Together they give an attacker several easy starting points.

| Finding | Why it exists |
|---|---|
| Password in a description | Quick note for colleagues |
| `PASSWD_NOTREQD` | Set by an old installation program |
| Password in SYSVOL | Older Group Policy could set local passwords |
| Exchange groups with high rights | Default of older versions |
| Printer with a directory login | Needed to search email addresses |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Find passwords in description fields</b></summary>

**Goal:** Find passwords written in account descriptions.

**Method:** Read the field for all users.

**Steps**

1. Run the query:

```powershell
Get-DomainUser * | Where-Object { $_.description } | Select samaccountname,description
```

</details>

<details>
<summary><b>Test 2: Find accounts that need no password</b></summary>

**Goal:** Find accounts with the `PASSWD_NOTREQD` flag.

**Method:** Filter by account settings. The flag does not prove that the password is empty.

**Steps**

1. Run the query:

```powershell
Get-DomainUser -UACFilter PASSWD_NOTREQD | Select samaccountname,useraccountcontrol
```

</details>

<details>
<summary><b>Test 3: Find passwords in SYSVOL</b></summary>

**Goal:** Find passwords in scripts and old Group Policy files.

**Method:** Read the share, which every domain user can open. Microsoft published the key for `cpassword` values, so they can be decrypted.

**Steps**

1. Search the scripts:

```powershell
Get-ChildItem \\DC01\SYSVOL\example.local\scripts -Recurse | Select-String -Pattern "password|pwd"
```

2. Search the policies:

```bash
nxc smb DC_IP -u USER -p 'PASSWORD' -M gpp_password
nxc smb DC_IP -u USER -p 'PASSWORD' -M gpp_autologin
```

3. Decrypt a value by hand:

```bash
gpp-decrypt CPASSWORD_VALUE
```

4. The update MS14-025 did not delete old files, so report files that still exist.

</details>

<details>
<summary><b>Test 4: Read DNS records from the directory</b></summary>

**Goal:** Find hosts with useful names.

**Method:** Read the DNS zone with a normal account.

**Steps**

1. Export the records. `-r` resolves unknown ones:

```bash
adidnsdump -u 'example\USER' ldap://DC_IP -r
```

2. Read `records.csv`.

</details>

<details>
<summary><b>Test 5: Check Exchange groups and the printer bug</b></summary>

**Goal:** Find old rights and services that allow relay attacks.

**Method:** Read group members and the spooler state.

**Steps**

1. Review the members of **Exchange Windows Permissions** and **Organization Management**. Older Exchange setups gave the first group `WriteDacl` on the domain.
2. Check the spooler on domain controllers:

```powershell
Get-Service Spooler -ComputerName DC01
```

3. A running spooler lets a domain user make the DC connect to another host.

</details>

<details>
<summary><b>Test 6: Check LDAP settings in devices</b></summary>

**Goal:** Find out whether a printer or application exposes its directory login.

**Method:** Change the server address in the device settings to your test machine, with approval.

**Steps**

1. Open the administration page of the device and note the LDAP settings.
2. Start a listener on port 389:

```bash
sudo nc -lvnp 389
```

3. Set the server to your address and use **Test connection**.
4. Restore the setting. If a password arrived in clear text, report it and recommend LDAPS.

</details>

## Reading the results

- **`cpassword`:** the value is encrypted, but the key is public. Treat it as clear text.
- **`Registry.xml`** in SYSVOL can hold an automatic logon password. This is a different setting that is still in use.
- **adidnsdump:** a record marked `?` is hidden. The option `-r` tries to resolve it.
- Test each password that you find on one host only, and check whether the account is still active.

## Mitigation

- Delete old Group Policy files and passwords in scripts and descriptions.
- Clear the `PASSWD_NOTREQD` flag.
- Apply current Exchange updates, which reduce its rights.
- Turn off the Print Spooler on domain controllers.

---

Previous: [Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam](22-recent-vulnerabilities.md) | Next: [Group Policy abuse](24-gpo-abuse.md)
