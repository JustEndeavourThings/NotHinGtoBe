[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Security logging and monitoring failures

> **In plain words:** An attack happens and nobody notices.

A burglar visits your house every night for six months, and you never notice, because nobody looked at the camera. Let's look at the camera.

**On this page:** [So, what is it?](#so-what-is-it) · [Why logging matters](#why-logging-matters) · [Common causes](#common-causes) · [What to record](#what-to-record) · [Impact: why should you care?](#impact-why-should-you-care) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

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

## Impact: why should you care?

If nobody is watching:

- **Regulatory:** if personal data is taken and there is no record, users are harmed and the owner may be fined.
- **Further attacks:** an attacker who stays hidden can steal credentials and attack more systems.

## Mitigation: how do we fix it?

Turn the cameras on, and give someone the job of looking:

- Log all important security events.
- Collect logs in one central place.
- Monitor in real time and send alerts.
- Protect logs from tampering.
- Review and test logging regularly.

---

### Before you go

An alarm that nobody hears is only decoration. Now, let's see what websites say when they think nobody listens.

Previous: [Software and data integrity failures](44-integrity-failures.md) | Next: [Information disclosure](46-information-disclosure.md)
