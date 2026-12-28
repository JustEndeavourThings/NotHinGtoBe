[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Insecure design

| At a glance | |
|---|---|
| **What it means** | The weakness is in the plan itself, not in a coding mistake. |
| **What can go wrong** | Whole features can be abused, even though the code has no bugs. |
| **Best fix** | Do threat modeling before you build. |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [Examples](#examples) · [Common causes](#common-causes) · [Mitigation](#mitigation)

## What it is

Insecure design means a flaw in the architecture, design or logic of a system. Perfect code cannot fix a missing security control.

## Impact

- Whole features can be abused, even though the code has no bugs.
- Fraud, free goods and account takeover.
- Repairs are expensive, because the design has to change.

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
