[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Software and data integrity failures

| Reference | Details |
|---|---|
| **Summary** | Code, updates or data are trusted without verifying their integrity. |
| **Impact** | Execution of malicious code within trusted software. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-345](https://cwe.mitre.org/data/definitions/345.html), [CWE-494](https://cwe.mitre.org/data/definitions/494.html), [CWE-829](https://cwe.mitre.org/data/definitions/829.html) |
| **OWASP Top 10 (2025)** | A08 Software or Data Integrity Failures |
| **Where to test** | Update mechanisms, CI/CD pipelines, external scripts, serialized data |
| **Tools** | Manual review |
| **Remediation** | Verify digital signatures on software, updates and dependencies. |

**On this page:** [Description](#description) · [Impact](#impact) · [Key categories](#key-categories) · [Real-world examples](#real-world-examples) · [Mitigation](#mitigation)

## Description

Software or infrastructure assumes that updates, code or data are genuine without verifying them. This is A08 in the OWASP Top 10 (2021).

## Impact

- Execution of malicious code within trusted software.
- Compromise of many organizations through a single tampered update.
- Undetected modification of data.

## Key categories

1. **Insecure deserialization:** untrusted data is turned back into objects, which may execute malicious code.
2. **Compromised updates:** updates are installed without checking a signature.
3. **CI/CD pipeline tampering:** attackers change the build process and add code.
4. **Malicious or vulnerable dependencies:** third-party packages are used without checks.
5. **Data integrity failures:** critical data is modified without detection.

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
