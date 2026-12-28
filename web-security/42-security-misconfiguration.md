[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Security misconfiguration

| At a glance | |
|---|---|
| **What it means** | The software is fine, but it was set up in an unsafe way. |
| **What can go wrong** | Admin access through default passwords. |
| **Best fix** | Change default passwords and turn off what you do not use. |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [Examples](#examples) · [Mitigation](#mitigation)

## What it is

An application, server or cloud service is configured insecurely, through default settings, unfinished setup or human error.

## Impact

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

## Mitigation

- **Change default credentials.**
- **Remove what you do not use:** services, features and ports.
- **Automate hardening** with tools such as Ansible, Chef or Docker Bench.
- **Update and patch** regularly.
- **Use HTTPS and security headers,** including CSP and HSTS.
- **Separate environments** for development, staging and production.
- **Scan regularly** with tools such as Nessus, OpenVAS or OWASP ZAP.

---

Previous: [Insecure design](41-insecure-design.md) | Next: [Vulnerable and outdated components](43-outdated-components.md)
