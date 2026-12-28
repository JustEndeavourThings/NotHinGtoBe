[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Insecure design

> **In plain words:** The weakness is in the plan itself, not in a coding mistake.

You can build a bank vault perfectly and still forget to plan a door lock. No amount of good building fixes a bad plan. So this page is about thinking first.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Examples](#examples) · [Common causes](#common-causes) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

Insecure design means a flaw in the architecture, design or logic of a system. Perfect code cannot fix a missing security control.

## Impact: why should you care?

Good code can't rescue a bad idea:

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

## Mitigation: how do we fix it?

The cheapest moment to fix it is before anyone builds it:

- **Threat modeling:** look for possible attacks early, for example with STRIDE or OWASP Threat Dragon.
- **Secure design patterns,** such as zero trust.
- **Security requirements:** agree on them before coding starts.
- **Design and code reviews:** find logic flaws early.
- **Abuse case testing:** think through how an attacker would misuse each feature.

---

### Before you go

Next time you're in a planning meeting, ask "how would someone cheat here?" It's a wonderful question.

Previous: [How cryptography achieves security](40-how-cryptography-works.md) | Next: [Security misconfiguration](42-security-misconfiguration.md)
