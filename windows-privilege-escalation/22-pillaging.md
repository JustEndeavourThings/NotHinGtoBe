[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Credentials

# Pillaging

| Reference | Details |
|---|---|
| **Summary** | Collection of useful information from a host after access. |
| **Impact** | Disclosure of data and sessions that lead to other systems. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-522](https://cwe.mitre.org/data/definitions/522.html), [CWE-200](https://cwe.mitre.org/data/definitions/200.html) |
| **Tools** | mRemoteNG, SharpChromium, Restic |
| **Remediation** | Separate administration hosts from daily work and shorten session lifetimes. |
| **Practice** | 5 step-by-step tests |

**On this page:** [What to review](#what-to-review) · [What it means](#what-it-means) · [Questions for each host](#questions-for-each-host) · [Why cookies are valuable](#why-cookies-are-valuable) · [Tests](#tests) · [Backup systems](#backup-systems) · [Mitigation](#mitigation)

## What to review

| Source | Why |
|---|---|
| Installed applications | Remote access tools store logins |
| Browser and chat cookies | May open a web session without a password |
| Clipboard | Password managers copy passwords there |
| Server roles | Database, web, print and backup roles hold data |
| Backup systems | Contain copies of other hosts |

## What it means

Pillaging is the careful review of a host after access. The aim is to find information that helps to reach the agreed goal: credentials, network details, documents and connections to other systems. It is different from a search for passwords only, because the **role** of the host decides what is valuable.

Collect only what the scope allows. Personal data should be described in the report, not copied.

## Questions for each host

1. What is this host used for, and by whom?
2. Which programs connect to other systems?
3. Which services does it offer to others?
4. Which secrets are needed for that, and where are they stored?
5. Is there a copy of the data in a backup?

## Why cookies are valuable

A session cookie proves that the user has already logged in, including the second factor. Whoever holds the cookie can continue the session until it ends.

| Browser | File | Protection |
|---|---|---|
| Firefox | `%APPDATA%\Mozilla\Firefox\Profiles\...\cookies.sqlite` | None |
| Chrome and Edge | `...\User Data\Default\Network\Cookies` | DPAPI and further protection in new versions |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Review remote access tools</b></summary>

**Goal:** Find saved connections.

**Method:** List the programs and read their configuration files.

**Steps**

1. Look for tools such as mRemoteNG, WinSCP and FileZilla.
2. Check for the mRemoteNG file:

```powershell
Get-ChildItem C:\Users\*\AppData\Roaming\mRemoteNG\confCons.xml -ErrorAction Ignore
```

3. Its passwords are encrypted. Without a custom master password, the tool uses a well-known default key, so treat them as disclosed.

</details>

<details>
<summary><b>Test 2: Review session cookies</b></summary>

**Goal:** Show that a cookie gives access without a password or second factor.

**Method:** Use a test account only.

**Steps**

1. Log in to an agreed web application with the test account.
2. Read its cookie from the profile. Firefox stores it in `cookies.sqlite`, without encryption:

```sql
SELECT host,name FROM moz_cookies WHERE host LIKE '%example.com';
```

3. Use the cookie in a second browser and check whether the session opens.
4. Log out to end the session.

</details>

<details>
<summary><b>Test 3: Review backup access</b></summary>

**Goal:** Find out whether a user can restore protected files.

**Method:** Check the backup software, its repository and its password.

**Steps**

1. Look for backup programs and their scheduled tasks.
2. With Restic, list the copies of an approved repository:

```cmd
restic.exe -r E:\backup snapshots
```

3. Restore one agreed test file to an empty folder.

</details>

<details>
<summary><b>Test 4: List installed programs</b></summary>

**Goal:** Understand the role of the host.

**Method:** Read the uninstall keys for 64-bit and 32-bit programs.

**Steps**

1. Run:

```powershell
$paths = 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*','HKLM:\Software\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*'
Get-ItemProperty $paths | Where-Object DisplayName | Select DisplayName,DisplayVersion,InstallLocation | Sort DisplayName -Unique
```

2. Mark remote access, VPN, chat, backup and password programs.

</details>

<details>
<summary><b>Test 5: Check an mRemoteNG master password</b></summary>

**Goal:** Show whether saved connections are protected.

**Method:** Try the default key, then the master password if you know it.

**Steps**

1. Open `confCons.xml`. `Username`, `Domain` and `Hostname` are in clear text and `Password` is encrypted.
2. Try the default key on your own machine:

```bash
python3 mremoteng_decrypt.py -s "ENCRYPTED_VALUE"
```

3. The error `MAC check failed` means that a custom master password is set. Test a known one:

```bash
python3 mremoteng_decrypt.py -s "ENCRYPTED_VALUE" -p MASTER_PASSWORD
```

4. Check the `confCons.xml.*.backup` files too. They may contain connections that were deleted later.

</details>

## Backup systems

A backup system holds copies of many hosts, and its service account can usually read all of them. Restic is a simple example:

| Command | Meaning |
|---|---|
| `restic -r REPO snapshots` | List the saved copies with ID, date, host and path |
| `restic -r REPO restore ID --target FOLDER` | Restore one copy to a folder |
| `restic -r REPO backup PATH --use-fs-snapshot` | Back up with a shadow copy, so locked files are included. It needs administrator rights |
| `RESTIC_PASSWORD` | Environment variable with the repository password |

| Windows backup | Linux backup |
|---|---|
| `SAM` and `SYSTEM` hives | `/etc/shadow` |
| `web.config` | Web server configuration |
| Program folders | `.ssh` folders |

## Mitigation

- Use separate administration hosts.
- Set short session lifetimes and link sessions to the device.
- Protect backups with their own accounts and encryption.

---

Previous: [Saved credentials](21-saved-credentials.md) | Next: [Restricted desktop breakout](23-restricted-desktop.md)
