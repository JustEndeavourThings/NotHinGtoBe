[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Security logging and monitoring failures

| Reference | Details |
|---|---|
| **Summary** | Insufficient logging, monitoring or alerting delays the detection of attacks. |
| **Impact** | Attacks remain undetected and continue for longer. |
| **Typical severity** | Low to Medium |
| **CWE** | [CWE-778](https://cwe.mitre.org/data/definitions/778.html), [CWE-223](https://cwe.mitre.org/data/definitions/223.html), [CWE-532](https://cwe.mitre.org/data/definitions/532.html) |
| **OWASP Top 10 (2025)** | A09 Security Logging and Alerting Failures |
| **Where to test** | Failed logins, access denials, administrative actions, sensitive data in logs |
| **Tools** | Review with the client |
| **Remediation** | Record security events centrally and alert on suspicious activity. |

**On this page:** [Description](#description) · [Why logging matters](#why-logging-matters) · [Common causes](#common-causes) · [What to record](#what-to-record) · [Impact](#impact) · [Mitigation](#mitigation)

## Description

Weak logging, monitoring or response lets attackers work unseen. Many breaches are found months later.

## Why logging matters

Logs let you trace what an attacker did and judge the risk and impact. Without them:

- Attackers can hide their tracks.
- Security teams miss intrusions.
- Compliance problems, such as with GDPR or HIPAA, go unnoticed.

## Common causes

1. Logs are not watched in real time.
2. Logs can be changed or deleted.
3. Sensitive data is written to the logs.

## What to record

- HTTP status codes
- Time stamps
- Usernames
- API endpoints or page locations
- IP addresses

## Impact

- **Regulatory:** if personal data is taken and there is no record, users are harmed and the owner may be fined.
- **Further attacks:** an attacker who stays hidden can steal credentials and attack more systems.

## Mitigation

- Log all important security events.
- Collect logs in one central place.
- Monitor in real time and send alerts.
- Protect logs from tampering.
- Review and test logging regularly.

---

Previous: [Software and data integrity failures](44-integrity-failures.md) | Next: [Information disclosure](46-information-disclosure.md)
