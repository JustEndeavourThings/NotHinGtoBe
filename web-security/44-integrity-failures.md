[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Software and data integrity failures

> **In plain words:** The system trusts code or data without checking that nobody changed it.

A parcel arrives with the tape already cut. Do you eat the chocolates inside? Software does it every day when it installs updates without checking the seal.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Key categories](#key-categories) · [Real-world examples](#real-world-examples) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

Software or infrastructure assumes that updates, code or data are genuine without verifying them. This is A08 in the OWASP Top 10 (2021).

## Impact: why should you care?

One bad parcel can travel far:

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

## Mitigation: how do we fix it?

Check the seal, every time:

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

### Before you go

Think about it the next time something says "update now". Last thing for the defenders: the cameras.

Previous: [Vulnerable and outdated components](43-outdated-components.md) | Next: [Security logging and monitoring failures](45-logging-and-monitoring.md)
