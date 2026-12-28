[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Vulnerable and outdated components

| Reference | Details |
|---|---|
| **Summary** | Third-party components with known vulnerabilities or without vendor support. |
| **Impact** | Exploitation through publicly available exploits. |
| **Typical severity** | Low to Critical |
| **CWE** | [CWE-1395](https://cwe.mitre.org/data/definitions/1395.html), [CWE-1104](https://cwe.mitre.org/data/definitions/1104.html) |
| **OWASP Top 10 (2025)** | A03 Software Supply Chain Failures |
| **Where to test** | JavaScript libraries, server banners, plugins, dependency files |
| **Tools** | Retire.js, OWASP Dependency-Check, Nuclei |
| **Remediation** | Maintain a component inventory and install security updates promptly. |

**On this page:** [Description](#description) · [Impact](#impact) · [How to check](#how-to-check) · [Mitigation](#mitigation)

## Description

Applications rely on libraries, frameworks and plugins. Some are outdated, unsupported or have publicly known flaws, and attackers search for them.

## Impact

- Exploitation with publicly available exploits, which requires little skill.
- Exposure of the complete application through a single vulnerable library.
- Impact ranges from minor disclosure to full server compromise. Log4Shell is a well-known example.

## How to check

1. List the libraries and versions that the site uses.
2. Look them up in a vulnerability database, such as the [NVD](https://nvd.nist.gov).
3. Check whether the weak feature is really used.
4. Tools that help: OWASP Dependency-Check, `npm audit` and Retire.js.

## Mitigation

The steps are similar to those for [security misconfiguration](42-security-misconfiguration.md):

- Keep software and libraries updated.
- Remove components you do not use.
- Scan regularly for known vulnerabilities.

---

Previous: [Security misconfiguration](42-security-misconfiguration.md) | Next: [Software and data integrity failures](44-integrity-failures.md)
