[Home](../README.md) / [All topics](README.md) / Injection

# LDAP injection

> **In plain words:** Input changes a search in the company's user directory.

Big companies keep a giant address book of people, printers and permissions. LDAP is how you search it. A star in the wrong place can turn "find Alice" into "find everybody".

**On this page:** [So, what is it?](#so-what-is-it) · [How it works](#how-it-works) · [Impact: why should you care?](#impact-why-should-you-care) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

LDAP directories store users, roles, printers and servers. Many websites use them for login. LDAP injection happens when user input is placed in an LDAP search without cleaning.

## How it works

1. The app builds a search filter from user input. Filters are written in prefix notation, for example `(&(user=NAME)(password=PASS))`.
2. The attacker adds special characters such as `*`, `(` or `)`.
3. The filter changes meaning, which can bypass the login or return extra records.

## Impact: why should you care?

One star too many, and this can happen:

- Access to other users' accounts
- Exposed usernames and passwords
- Privilege escalation from user to admin
- Stolen or changed data
- Session hijacking
- Malware placed in systems
- Damage to reputation and financial loss

## Mitigation: how do we fix it?

Let's give that address book a careful librarian:

- **Escape user input,** especially special and control characters.
- **Use an allowlist** of accepted characters.
- **Limit directory permissions** to reduce the damage.
- **Write tests** that check LDAP queries for injection.

---

### Before you go

Now you know why a login form should worry about brackets. Next, a fake login box.

Previous: [XPath injection](13-xpath-injection.md) | Next: [HTML injection](15-html-injection.md)
