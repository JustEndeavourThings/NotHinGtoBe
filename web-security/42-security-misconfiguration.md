[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Security misconfiguration

> **In plain words:** The software is fine, but it was set up in an unsafe way.

## What it is

An application, server or cloud service is configured insecurely, through default settings, unfinished setup or human error.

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
