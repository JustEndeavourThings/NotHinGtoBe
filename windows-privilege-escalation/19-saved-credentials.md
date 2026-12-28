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
| **Practice** | 3 step-by-step tests |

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

## Mitigation

- Turn off password saving in browsers with Group Policy.
- Use a password manager with a strong master password and a second factor.
- Remove automatic logon.

---

Previous: [Credential hunting](18-credential-hunting.md) | Next: [Pillaging](20-pillaging.md)
