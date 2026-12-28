[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Credentials

# Saved credentials

| Reference | Details |
|---|---|
| **Summary** | Passwords stored by Windows, browsers and administration tools. |
| **Impact** | Access to websites, servers and network devices of the user. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-522](https://cwe.mitre.org/data/definitions/522.html), [CWE-256](https://cwe.mitre.org/data/definitions/256.html) |
| **Tools** | cmdkey, SharpChrome, LaZagne, SessionGopher |
| **Remediation** | Block password saving in browsers and tools, and use a central password manager. |
| **Practice** | 5 step-by-step tests |

**On this page:** [Why it works](#why-it-works) · [What each source contains](#what-each-source-contains) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## Why it works

Windows and many programs offer to remember a password. They must be able to use it later without asking, so it has to be stored in a form that can be reversed. Windows usually protects it with **DPAPI**, whose key belongs to the user. Any program that runs as this user can ask Windows to decrypt it.

## What each source contains

| Source | Content | Protection |
|---|---|---|
| `cmdkey` | Logins for Remote Desktop and network shares | Credential Manager |
| Winlogon key | Automatic logon in `DefaultUserName` and `DefaultPassword` | None, clear text |
| PuTTY sessions | Proxy login in `ProxyUsername` and `ProxyPassword` | None, clear text |
| Wi-Fi profiles | Key of the network | Readable with `key=clear` as administrator |
| Browser | Website logins | DPAPI, and extra protection in new versions |
| KeePass `.kdbx` | All logins of a person or team | Master password |

Sysinternals **Autologon** stores the password as an LSA secret instead of clear text. An administrator can still read it.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Check Windows saved credentials</b></summary>

**Goal:** Find logins that Windows stores.

**Method:** List them and use one for a harmless command.

**Steps**

1. List them:

```cmd
cmdkey /list
```

2. If an entry fits the host, test it:

```cmd
runas /savecred /user:DOMAIN\USER "cmd /c whoami > C:\Test\proof.txt"
```

</details>

<details>
<summary><b>Test 2: Check automatic logon, PuTTY and Wi-Fi</b></summary>

**Goal:** Find passwords in the registry and network profiles.

**Method:** Read the known places.

**Steps**

1. Read the automatic logon values:

```cmd
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon"
```

2. Read PuTTY sessions, which can store a proxy password:

```cmd
reg query HKCU\SOFTWARE\SimonTatham\PuTTY\Sessions
```

3. Read a Wi-Fi profile:

```cmd
netsh wlan show profile
netsh wlan show profile NAME key=clear
```

</details>

<details>
<summary><b>Test 3: Check browsers and password databases</b></summary>

**Goal:** Show which passwords the user's session can reach.

**Method:** Use a tool for each program, with approval from the client.

**Steps**

1. Agree on the test user. Browser data is personal.
2. Read Chrome logins. Recent versions protect them better, so this can fail:

```cmd
SharpChrome.exe logins /unprotect
```

3. For a KeePass file, test the master password offline:

```bash
keepass2john database.kdbx > keepass.hash
hashcat -m 13400 keepass.hash wordlist.txt
```

For Hashcat, remove the file name and colon at the start of the line.

4. Check many programs at once:

```cmd
lazagne.exe all
```

</details>

<details>
<summary><b>Test 4: Search remote access tools with SessionGopher</b></summary>

**Goal:** Find saved sessions of administration tools.

**Method:** Read the registry of all users that are available.

**Steps**

1. Load the script and run it on the present host:

```powershell
Import-Module .\SessionGopher.ps1
Invoke-SessionGopher -Target HOST01
```

2. Review entries for PuTTY, WinSCP, FileZilla and Remote Desktop.
3. As an administrator, the script reads the settings of other users too, through `HKEY_USERS`.

</details>

<details>
<summary><b>Test 5: Search a mailbox</b></summary>

**Goal:** Find passwords that were sent by email.

**Method:** Search one agreed mailbox with MailSniper.

**Steps**

1. Get approval from the client and, where required, the mailbox owner. Email is personal data.
2. Search for agreed words:

```powershell
Import-Module .\MailSniper.ps1
Invoke-SelfSearch -Mailbox USER@example.local -Terms "*password*","*credentials*"
```

3. Record only the subject and date of a match.

</details>

## Reading the results

- In `cmdkey /list`, `TERMSRV/HOST` is a saved Remote Desktop login for that host.
- `runas /savecred` works without a password prompt only if that login is stored.
- In the Winlogon key, `AutoAdminLogon` set to `1` means that automatic logon is active.
- KeePass uses many calculation rounds. Offline testing is slow, so begin with a short wordlist.

Defenders can watch for event 4688 (new process), 16385 (DPAPI use) and 4663 (access to the browser files).

## Mitigation

- Turn off password saving in browsers with Group Policy.
- Use a password manager with a strong master password and a second factor.
- Remove automatic logon.

---

Previous: [Credential hunting](20-credential-hunting.md) | Next: [Pillaging](22-pillaging.md)
