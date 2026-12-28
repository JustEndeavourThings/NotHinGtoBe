[Home](../README.md) / [Active Directory](README.md) / Active Directory: Kerberos

# How Kerberos works

> The login process, tickets and keys that the attacks build on.

**On this page:** [The idea](#the-idea) · [The process](#the-process) · [Where the attacks fit](#where-the-attacks-fit) · [Practical notes](#practical-notes)

## The idea

With Kerberos, a password is never sent over the network. The user proves it once and then receives **tickets**. A ticket is a sealed message: only the holder of the right key can open it.

| Part | Meaning |
|---|---|
| KDC | Key Distribution Center, a role of every domain controller |
| TGT | Ticket Granting Ticket. It proves that the user has logged in |
| TGS ticket | Service ticket for one service |
| `krbtgt` | Account whose key protects all TGTs |
| SPN | Name of a service, such as `MSSQLSvc/HOST01:1433` |
| PAC | Part of a ticket with the user's SID and groups |

## The process

| Step | Message | What happens |
|---|---|---|
| 1 | AS-REQ | The client encrypts the time with the key of the user's password and sends it |
| 2 | AS-REP | The KDC checks it and returns a TGT, protected with the `krbtgt` key |
| 3 | TGS-REQ | The client shows the TGT and names an SPN |
| 4 | TGS-REP | The KDC returns a service ticket, protected with the key of the service account |
| 5 | AP-REQ | The client gives the ticket to the service, which opens it and reads the groups |

In step 4, the KDC does **not** check whether the user may use the service. The service decides this later.

## Where the attacks fit

| Weak point | Attack |
|---|---|
| Step 1 is not required for an account | [AS-REP roasting](14-as-rep-roasting.md) |
| Step 4 returns data protected with a weak password | [Kerberoasting](13-kerberoasting.md) |
| Somebody has the `krbtgt` key | Golden ticket, see [Ticket and hash attacks](15-ticket-attacks.md) |
| Somebody has the key of a service | Silver ticket, see [Ticket and hash attacks](15-ticket-attacks.md) |
| A ticket is copied from memory | Pass-the-ticket |
| A service may act for users | [Kerberos delegation](16-kerberos-delegation.md) |

## Practical notes

- Kerberos needs correct time. A difference of more than five minutes gives the error `KRB_AP_ERR_SKEW`. Synchronize your clock with the domain controller.
- Kerberos needs names. If you use an IP address, Windows normally uses NTLM instead.
- `klist` shows the tickets of the session and `klist purge` deletes them.

---

Previous: [Living off the land: built-in tools and LDAP filters](11-built-in-tools.md) | Next: [Kerberoasting](13-kerberoasting.md)
