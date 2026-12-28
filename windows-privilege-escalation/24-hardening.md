[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Defense

# Windows hardening

> Baseline controls against local privilege escalation.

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

Previous: [Other techniques](23-misc-techniques.md) | Next: [Active Directory basics](../active-directory/01-ad-basics.md)
