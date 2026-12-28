[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Vulnerable and outdated components

| At a glance | |
|---|---|
| **What it means** | An old library or plugin with a known hole puts the whole site at risk. |
| **What can go wrong** | Attackers can use ready-made exploits, so little skill is needed. |
| **Best fix** | Keep software and libraries updated. |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [How to check](#how-to-check) · [Mitigation](#mitigation)

## What it is

Applications rely on libraries, frameworks and plugins. Some are outdated, unsupported or have publicly known flaws, and attackers search for them.

## Impact

- Attackers can use ready-made exploits, so little skill is needed.
- One weak library can expose the whole application and its data.
- Results range from small leaks to full control of the server. Log4Shell is a famous example.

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
