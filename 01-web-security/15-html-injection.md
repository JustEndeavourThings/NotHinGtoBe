[Home](../README.md) / [Web security](README.md) / Injection

# HTML injection

| Reference | Details |
|---|---|
| **Summary** | User input is rendered as HTML, which allows content to be added to the page. |
| **Impact** | Content spoofing and credential theft through injected forms. |
| **Typical severity** | Low to Medium |
| **CWE** | [CWE-80](https://cwe.mitre.org/data/definitions/80.html), [CWE-116](https://cwe.mitre.org/data/definitions/116.html) |
| **OWASP Top 10 (2025)** | A05 Injection |
| **Where to test** | Comments, profile fields, search results, error messages, emails |
| **Tools** | Burp Suite, browser developer tools |
| **Remediation** | Encode output for the context in which it is displayed. |

## Description

The app displays user input as HTML without cleaning it, so an attacker can add or change page elements.

- **Stored:** the content is saved and shown to later visitors.
- **Reflected:** the content comes back only in the response to a crafted link.

## Impact

- Changed or defaced pages
- False information shown to users
- Phishing through fake forms or links
- Hidden buttons or fake alerts
- Reputational damage
- Escalation to XSS if scripts can be executed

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
