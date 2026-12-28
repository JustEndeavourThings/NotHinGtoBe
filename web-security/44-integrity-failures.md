[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Software and data integrity failures

| At a glance | |
|---|---|
| **What it means** | The system trusts code or data without checking that nobody changed it. |
| **What can go wrong** | Harmful code runs inside trusted software. |
| **Best fix** | Verify digital signatures on software, updates and dependencies. |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [Key categories](#key-categories) · [Real-world examples](#real-world-examples) · [Mitigation](#mitigation)

## What it is

Software or infrastructure assumes that updates, code or data are genuine without verifying them. This is A08 in the OWASP Top 10 (2021).

## Impact

- Harmful code runs inside trusted software.
- One tampered update can reach thousands of organizations.
- Data is changed without anyone noticing.

## Key categories

1. **Insecure deserialization:** untrusted data is turned back into objects, which may run harmful code.
2. **Compromised updates:** updates are installed without checking a signature.
3. **CI/CD pipeline tampering:** attackers change the build process and add code.
4. **Malicious or vulnerable dependencies:** third-party packages are used without checks.
5. **Data integrity failures:** important data is changed and nobody notices.

## Real-world examples

| Incident | Type | Impact |
|---|---|---|
| SolarWinds (2020) | Tampered software update | About 18,000 organizations received it |
| Log4Shell (2021) | Vulnerable dependency | Millions of systems exposed |
| event-stream (npm, 2018) | Malicious package | Cryptocurrency wallets targeted |
| NotPetya (2017) | Hijacked software update | About $10 billion in damage |

## Mitigation

- Verify digital signatures on software, updates and dependencies.
- Use trusted sources and review packages before using them.
- Check hashes of critical data and settings.
- Protect the CI/CD pipeline with roles and audit logs.
- Require code review before changes reach production.
- Scan dependencies with software composition analysis (SCA) tools.
- Give build and deployment systems the least privilege.
- Deliver updates over HTTPS with digital signatures, such as Ed25519.
- Prefer simple formats such as JSON over binary serialization.
- Use a WAF as extra protection while the system runs.

---

Previous: [Vulnerable and outdated components](43-outdated-components.md) | Next: [Security logging and monitoring failures](45-logging-and-monitoring.md)
