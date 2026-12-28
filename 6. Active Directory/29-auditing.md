[Home](../README.md) / [Active Directory](README.md) / Active Directory: Defense

# Active Directory auditing

> Tools and events for a regular security review.

**On this page:** [Which tool answers which question](#which-tool-answers-which-question) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Useful events](#useful-events)

## Which tool answers which question

| Tool | Question |
|---|---|
| PingCastle | How good is the domain overall, and what is most urgent? |
| Group3r | Which policy settings are dangerous? |
| ADRecon | What exists in the domain? |
| AD Explorer | What changed between two dates? |
| BloodHound | Which paths lead to administrators? |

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

<details>
<summary><b>Test 2: Compare two snapshots</b></summary>

**Goal:** Show changes in the directory.

**Method:** Save two snapshots with AD Explorer and compare them.

**Steps**

1. Connect to the domain controller and choose **File > Create Snapshot**.
2. After some weeks, create a second one.
3. Open the first snapshot and choose **Compare > Compare Snapshot**.
4. Review new administrators, changed rights and new computers.

</details>

## Reading the results

- **PingCastle** gives a score from 0 to 100 for each area. A **lower** score is better. It also gives a maturity level from 1 (weak) to 5.
- **ADRecon** creates a folder with CSV files. With Excel installed, it also creates one workbook. Otherwise, copy the folder to another computer and run `.\ADRecon.ps1 -GenExcel FOLDER`.
- **Group3r** needs a domain account and `-f` for a file or `-s` for the screen.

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

Previous: [Active Directory hardening](28-hardening.md) | Next: [Methodology and checklist](../7.%20Network%20Pentesting/01-methodology.md)
