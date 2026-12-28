[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Insecure design

> **In plain words:** The weakness is in the plan itself, not in a coding mistake.

**On this page:** [What it is](#what-it-is) · [Examples](#examples) · [Common causes](#common-causes) · [Mitigation](#mitigation)

## What it is

Insecure design means a flaw in the architecture, design or logic of a system. Perfect code cannot fix a missing security control.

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
