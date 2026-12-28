[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Vulnerable and outdated components

> **In plain words:** An old library or plugin with a known hole puts the whole site at risk.

Your house is new, but the lock was recalled three years ago, and the instructions for opening it are on the internet. Check your locks.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [How to check](#how-to-check) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

Applications rely on libraries, frameworks and plugins. Some are outdated, unsupported or have publicly known flaws, and attackers search for them.

## Impact: why should you care?

The instructions are already online, so:

- Attackers can use ready-made exploits, so little skill is needed.
- One weak library can expose the whole application and its data.
- Results range from small leaks to full control of the server. Log4Shell is a famous example.

## How to check

1. List the libraries and versions that the site uses.
2. Look them up in a vulnerability database, such as the [NVD](https://nvd.nist.gov).
3. Check whether the weak feature is really used.
4. Tools that help: OWASP Dependency-Check, `npm audit` and Retire.js.

## Mitigation: how do we fix it?

It's a bit like brushing your teeth. Dull, but do it:

The steps are similar to those for [security misconfiguration](42-security-misconfiguration.md):

- Keep software and libraries updated.
- Remove components you do not use.
- Scan regularly for known vulnerabilities.

---

### Before you go

Now you know why people nag you about updates. Next, a parcel with cut tape.

Previous: [Security misconfiguration](42-security-misconfiguration.md) | Next: [Software and data integrity failures](44-integrity-failures.md)
