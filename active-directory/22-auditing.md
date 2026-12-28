[Home](../README.md) / [Active Directory](README.md) / Active Directory: Defense

# Active Directory auditing

> Tools and events for a regular security review.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Run a health check</b></summary>

**Goal:** Give the client an overview with priorities.

**Method:** Use audit tools with a normal account.

**Steps**

1. Run PingCastle and read the score and the main risks:

```cmd
PingCastle.exe --healthcheck --server example.local
```

2. Check policies with Group3r:

```cmd
Group3r.exe -f group3r.log
```

3. Create a full report with ADRecon:

```powershell
.\ADRecon.ps1
```

4. Save a snapshot with AD Explorer (**File > Create Snapshot**), so changes can be compared later.
5. Confirm the main results by hand. These reports contain sensitive data, so store them encrypted.

PingCastle needs a license for commercial use in some cases. Check its terms first.

</details>

## Useful events

| Event | Meaning |
|---|---|
| 4624, 4625 | Successful and failed logon |
| 4662 | Operation on a directory object, such as replication |
| 4720, 4728, 4732, 4756 | New user and new group members |
| 4768, 4769, 4771 | Kerberos ticket requests and failures |
| 4776 | NTLM login check |
| 5136 | Directory object changed |

---

Previous: [Active Directory hardening](21-hardening.md) | Next: [AWS access and credentials](../cloud-security/01-aws-access.md)
