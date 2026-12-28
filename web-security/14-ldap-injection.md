[Home](../README.md) / [All topics](README.md) / Injection

# LDAP injection

| At a glance | |
|---|---|
| **What it means** | Input changes a search in the company's user directory. |
| **What can go wrong** | Someone opens other users' accounts and reads directory data. |
| **Best fix** | Escape special characters in user input. |

**Go to:** [What it is](#what-it-is) · [How it works](#how-it-works) · [Impact](#impact) · [Mitigation](#mitigation)

## What it is

LDAP directories store users, roles, printers and servers. Many websites use them for login. LDAP injection happens when user input is placed in an LDAP search without cleaning.

## How it works

1. The app builds a search filter from user input. Filters are written in prefix notation, for example `(&(user=NAME)(password=PASS))`.
2. The attacker adds special characters such as `*`, `(` or `)`.
3. The filter changes meaning, which can bypass the login or return extra records.

## Impact

- Access to other users' accounts
- Exposed usernames and passwords
- Privilege escalation from user to admin
- Stolen or changed data
- Session hijacking
- Malware placed in systems
- Damage to reputation and financial loss

## Mitigation

- **Escape user input,** especially special and control characters.
- **Use an allowlist** of accepted characters.
- **Limit directory permissions** to reduce the damage.
- **Write tests** that check LDAP queries for injection.

---

Previous: [XPath injection](13-xpath-injection.md) | Next: [HTML injection](15-html-injection.md)
