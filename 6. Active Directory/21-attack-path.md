[Home](../README.md) / [Active Directory](README.md) / Active Directory: Lateral movement

# Example attack path

> How single weaknesses combine into control of a forest.

**On this page:** [Purpose](#purpose) · [The path](#the-path) · [Step by step](#step-by-step) · [How to present it](#how-to-present-it)

## Purpose

A report is easier to understand when it shows a path and not only a list. This example uses general names and links each step to its page.

## The path

| Step | Action | Weakness | Control that stops it |
|---|---|---|---|
| 1 | Command execution on a public web server | Unpatched web application | Updates, input checks |
| 2 | Review of the Linux host | Password in browser data or shell history | Password manager |
| 3 | Connection into the internal network | Web server can reach internal hosts | Network separation |
| 4 | Login to a workstation | Same password used internally | Unique passwords, MFA |
| 5 | Credentials from process memory | A service administrator was logged in | Tiers, Credential Guard |
| 6 | Login to the child domain controller | Service account with too many rights | Least privilege |
| 7 | `krbtgt` key of the child domain | Domain Admin rights | Monitoring of replication |
| 8 | Access to the parent domain | Trust inside the forest | Separate forest |

## Step by step

1. **Web server.** Find a weakness in the application and confirm it with `id`.
2. **Local review.** Check history files, browser data, `sudo -l` and scheduled jobs. See [Linux host review](../7.%20Network%20Pentesting/23-linux-host-review.md).
3. **Pivot.** Send traffic through the host, for example with `ssh -D`. See [Pivoting and port forwarding](../7.%20Network%20Pentesting/22-pivoting.md).
4. **Check credentials.** Test one login on agreed hosts:

```bash
proxychains -q nxc smb HOST_IP -u USER -p 'PASSWORD'
```

5. **Workstation.** With administrator rights, review saved credentials. See [Windows privilege escalation](../5.%20Windows%20Privilege%20Escalation/README.md).
6. **Domain controller.** Use the hash or password that you found. See [Ticket and hash attacks](15-ticket-attacks.md).
7. **Child domain.** Read one key with [DCSync](18-dcsync.md).
8. **Parent domain.** Prove access as described in [Child to parent domain](26-child-to-parent.md).

## How to present it

- Draw one box for each host and one arrow for each login.
- Name the weakness for every arrow.
- Mark the arrow that is easiest to remove. This is usually the best first recommendation.
- List which steps the defenders detected.

---

Previous: [Kerberos double hop problem](20-double-hop.md) | Next: [Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam](22-recent-vulnerabilities.md)
