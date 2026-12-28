[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Insecure design

| Reference | Details |
|---|---|
| **Summary** | Missing or ineffective security controls in the design of a system. |
| **Impact** | Abuse of complete features, even where the code is correct. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-657](https://cwe.mitre.org/data/definitions/657.html), [CWE-799](https://cwe.mitre.org/data/definitions/799.html) |
| **OWASP Top 10 (2025)** | A06 Insecure Design |
| **Where to test** | Recovery flows, missing limits, trust boundaries, high-value workflows |
| **Tools** | Threat modeling, manual review |
| **Remediation** | Perform threat modeling and define security requirements before development. |

**On this page:** [Description](#description) · [Impact](#impact) · [Examples](#examples) · [Common causes](#common-causes) · [Mitigation](#mitigation)

## Description

Insecure design means a flaw in the architecture, design or logic of a system. Correct code cannot compensate for a missing security control.

## Impact

- Abuse of complete features, even where the code is correct.
- Fraud, financial loss and account takeover.
- High remediation cost, because the design has to change.

## Examples

- **Weak account recovery:** a password reset that asks only for an email address.
- **API abuse:** changing request parameters to get unlimited free trials.
- **Broken access control:** a design that never enforces roles.

## Common causes

- No threat modeling
- Weak security controls
- Business logic flaws
- Insecure default settings

## Mitigation

- **Threat modeling:** look for possible attacks early, for example with STRIDE or OWASP Threat Dragon.
- **Secure design patterns,** such as zero trust.
- **Security requirements:** agree on them before coding starts.
- **Design and code reviews:** find logic flaws early.
- **Abuse case testing:** think through how an attacker would misuse each feature.

---

Previous: [How cryptography achieves security](40-how-cryptography-works.md) | Next: [Security misconfiguration](42-security-misconfiguration.md)
