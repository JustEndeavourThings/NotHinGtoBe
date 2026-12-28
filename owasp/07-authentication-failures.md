[Home](../README.md) / [OWASP](README.md)

# 7. Identification and authentication failures

> **In plain words:** The site cannot reliably tell who is really logging in.

**On this page:** [What it is](#what-it-is) · [Common causes](#common-causes) · [Example: registering a name that looks the same](#example-registering-a-name-that-looks-the-same) · [Mitigation](#mitigation)

## What it is

Weak login and session handling lets attackers steal passwords, keys or session tokens and act as other users. It was previously called "Broken Authentication".

## Common causes

- Weak password rules
- Insecure password storage
- Poor session management
- No multi-factor authentication
- Credentials placed in URLs
- Weak password recovery

## Example: registering a name that looks the same

1. A user called `darren` already exists, and the site refuses a second `darren`.
2. The attacker registers `   darren`, with three spaces in front, and chooses a password.
3. The site accepts it as a new user.
4. When the attacker logs in with that name, the site removes the spaces and opens the real `darren` account.

**Fix:** clean up the name in the same way at registration and at login, before checking whether it exists.

## Mitigation

- **Use MFA.** Prefer an authenticator app over SMS.
- **Limit login attempts,** for example a short lockout after 5 failures.
- **Use long passwords.** Allow at least 12 characters and spaces, without forced symbol rules.
- **Protect sessions** with short lifetimes and secure cookie flags.
- **Watch for stolen passwords** by checking services such as Have I Been Pwned.
- **Hash and salt passwords** with bcrypt or Argon2.
- **Disable old login methods,** such as HTTP Basic and FTP logins.
- **Validate and normalize input.**

For lab steps, see [Authentication vulnerabilities](../nothing-much/04-authentication.md).

---

Previous: [6. Vulnerable and outdated components](06-outdated-components.md) | Next: [8. Software and data integrity failures](08-integrity-failures.md)
