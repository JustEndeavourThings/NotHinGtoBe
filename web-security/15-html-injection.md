[Home](../README.md) / [All topics](README.md) / Injection

# HTML injection

| At a glance | |
|---|---|
| **What it means** | An attacker adds their own content to someone else's web page. |
| **What can go wrong** | Visitors see fake content, such as a login form that steals passwords. |
| **Best fix** | Encode output before displaying it. |

## What it is

The app displays user input as HTML without cleaning it, so an attacker can add or change page elements.

- **Stored:** the content is saved and shown to later visitors.
- **Reflected:** the content comes back only in the response to a crafted link.

## Impact

- Changed or defaced pages
- False information shown to users
- Phishing through fake forms or links
- Hidden buttons or fake alerts
- Loss of trust in the brand
- A first step towards XSS, if scripts can run later

## Mitigation

- Encode output before displaying it.
- Validate input against allowed values.
- Do not place raw input into HTML, and avoid `innerHTML`.
- Use templates that escape automatically.
- Sanitize HTML if users really need to submit it.
- Add a Content Security Policy (CSP).
- Test regularly.

---

Previous: [LDAP injection](14-ldap-injection.md) | Next: [Server-side template injection (SSTI)](16-ssti.md)
