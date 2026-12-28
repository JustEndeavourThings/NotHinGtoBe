[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Security misconfiguration

| Reference | Details |
|---|---|
| **Summary** | Insecure settings in applications, servers, frameworks or cloud services. |
| **Impact** | Unauthorized access through default accounts and exposed services. |
| **Typical severity** | Low to High |
| **CWE** | [CWE-1188](https://cwe.mitre.org/data/definitions/1188.html), [CWE-489](https://cwe.mitre.org/data/definitions/489.html) |
| **OWASP Top 10 (2025)** | A02 Security Misconfiguration |
| **Where to test** | Default accounts, error pages, headers, open ports, cloud storage |
| **Tools** | Nmap, Nikto, Nuclei |
| **Remediation** | Change default credentials, disable unused features and apply a hardening standard. |

**On this page:** [Description](#description) · [Impact](#impact) · [Examples](#examples) · [Mitigation](#mitigation)

## Description

An application, server or cloud service is configured insecurely, through default settings, unfinished setup or human error.

## Impact

- Administrative access through default passwords.
- Private data exposed, for example in open cloud storage.
- Detailed error messages that support further attacks.
- Server compromise in severe cases.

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
