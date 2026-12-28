[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Defense

# Windows hardening

> Baseline controls against local privilege escalation.

**On this page:** [Checklist](#checklist) · [Why each area matters](#why-each-area-matters) · [Further measures](#further-measures) · [Useful events](#useful-events)

## Checklist

| Area | Control |
|---|---|
| Installation | Use a clean, standard image without vendor software |
| Updates | Install Windows and third-party updates monthly |
| Accounts | Use few administrators, with separate accounts for daily work |
| Local passwords | Set a unique password on each host with Windows LAPS |
| Services | Use managed service accounts and correct file permissions |
| Groups | Keep the built-in operator groups empty |
| Applications | Allow only approved programs |
| Credentials | Turn on LSA protection and Credential Guard |
| Logging | Record process creation, PowerShell and service changes |
| Review | Compare settings with CIS or Microsoft baselines |

## Why each area matters

**Clean installation.** Computers from a vendor contain extra software with its own services. A company image contains only tested programs, settings and updates. Tools such as Windows Deployment Services or Configuration Manager install it on many hosts.

**Updates.** With WSUS, one internal server downloads the updates and gives them to all hosts. The process has five stages:

1. Check for new updates.
2. Download them in the background.
3. Give them to the installation agent.
4. Install them.
5. Restart to finish. An update that waits for a restart does not protect the host yet.

Test updates on a few hosts first, then install them everywhere.

**Accounts.** Limit the number of administrators, use a second factor and review groups. The password policy is in Group Policy under **Computer Configuration > Windows Settings > Security Settings > Account Policies**.

**Audit.** Compare hosts with a baseline, such as DISA STIG or the Microsoft Security Compliance Toolkit. Standards such as ISO 27001 and PCI DSS are a starting point, not a complete program. An audit does not replace a penetration test.

**Logging.** Sysmon records processes, network connections and file changes in **Applications and Services Logs > Microsoft > Windows > Sysmon > Operational**. Send the events to a central system.

## Further measures

- Turn on Secure Boot and BitLocker.
- Use full paths in scheduled tasks and scripts that run with high rights.
- Search for folders and programs that normal users can change.
- Delete passwords from scripts, home folders and PowerShell history.
- Remove programs and services that nobody uses.

## Useful events

| Event | Meaning |
|---|---|
| 4672 | Special privileges assigned to a logon |
| 4688 | New process |
| 4697, 7045 | New service |
| 4698 | New scheduled task |
| 4732 | Member added to a local group |
| 1102 | Security log cleared |

---

Previous: [Windows desktop versions](31-windows-desktop.md) | Next: [Active Directory basics](../6.%20Active%20Directory/01-ad-basics.md)
