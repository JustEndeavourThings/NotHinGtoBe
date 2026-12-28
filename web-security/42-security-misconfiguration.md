[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Security misconfiguration

> **In plain words:** The software is fine, but it was set up in an unsafe way.

The alarm system is excellent. The code is still 0000. Most break-ins on this page need no skill at all, only someone who reads the manual.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Examples](#examples) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

An application, server or cloud service is configured insecurely, through default settings, unfinished setup or human error.

## Impact: why should you care?

It takes a minute to forget, and then:

- Admin access through default passwords.
- Private data exposed, for example in open cloud storage.
- Detailed errors that help an attacker plan.
- Full control of the server in serious cases.

## Examples

- Permissions that are too open
- Unprotected admin accounts
- Insecure protocols
- Default passwords, common on smart (IoT) devices
- Open ports and unused services

Attackers know the default usernames and passwords of common products and try them first.

## Mitigation: how do we fix it?

Here's your checklist. Which of these have you done?

- **Change default credentials.**
- **Remove what you do not use:** services, features and ports.
- **Automate hardening** with tools such as Ansible, Chef or Docker Bench.
- **Update and patch** regularly.
- **Use HTTPS and security headers,** including CSP and HSTS.
- **Separate environments** for development, staging and production.
- **Scan regularly** with tools such as Nessus, OpenVAS or OWASP ZAP.

---

### Before you go

Be honest: is there a default password somewhere near you right now? Go and change it. I'll wait.

Previous: [Insecure design](41-insecure-design.md) | Next: [Vulnerable and outdated components](43-outdated-components.md)
