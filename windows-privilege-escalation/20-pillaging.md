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
| **Practice** | 3 step-by-step tests |

## What to review

| Source | Why |
|---|---|
| Installed applications | Remote access tools store logins |
| Browser and chat cookies | May open a web session without a password |
| Clipboard | Password managers copy passwords there |
| Server roles | Database, web, print and backup roles hold data |
| Backup systems | Contain copies of other hosts |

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

## Mitigation

- Use separate administration hosts.
- Set short session lifetimes and link sessions to the device.
- Protect backups with their own accounts and encryption.

---

Previous: [Saved credentials](19-saved-credentials.md) | Next: [Restricted desktop breakout](21-restricted-desktop.md)
