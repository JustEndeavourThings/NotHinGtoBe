[Home](../README.md) / [All topics](README.md) / Start here

# Basics and key terms

> **In plain words:** The short words and ideas used across these notes.

Every subject has its own secret language. Let's crack this one together before we go any further. Five minutes here will save you an hour later.

## Key terms

| Term | Meaning |
|---|---|
| OWASP | Open Worldwide Application Security Project, a community that publishes free security guidance |
| ASVS | Application Security Verification Standard, a checklist of security requirements |
| CVE | Common Vulnerabilities and Exposures, a public list of known flaws |
| SameSite | A cookie setting that tells the browser whether to send the cookie when a request comes from another site |
| Session fixation | The app keeps the same session ID after login, so an attacker who set that ID earlier can use the logged-in session |

## Three ideas behind every login

1. **Authentication** confirms who the user is.
2. **Session management** links each later request to that same user.
3. **Access control** decides whether that user may do what they are asking to do.

## Before you test

- Test only systems you own or have written permission to test.
- Most steps in these notes come from practice labs. The lab users are usually `wiener` (you), `carlos` (the victim) and `administrator`.
- Replace `YOUR-LAB-ID`, `YOUR-EXPLOIT-SERVER` and `YOUR-COLLABORATOR` with your own lab values.

---

### Before you go

See? Not so scary. Now you speak enough of the language to open your first door.

Previous: [OWASP Top 10 at a glance](01-owasp-top-10.md) | Next: [Broken access control](03-broken-access-control.md)
