[Home](../README.md) / [OWASP](README.md)

# 10. Server-side request forgery (SSRF)

> **In plain words:** An attacker makes the server visit addresses on their behalf.

## What it is

The attacker controls an address that the server connects to. The server may then reach internal systems that are not open to the internet, or send sensitive data to an outside system.

## Example: an SMS feature

1. The browser sends `GET /sms?server=srv3.sms.thm&msg=hello`.
2. The web server builds a new address from that input: `https://srv3.sms.thm/api/send?msg=hello`.
3. The web server calls the SMS provider and adds its secret `X-API-Key`.

If an attacker changes `server` to their own address, the web server sends them the secret key.

## Mitigation

1. Validate the input and allow only known destinations.
2. Block unnecessary outgoing connections with a firewall.
3. Monitor for unusual requests.
4. Test regularly.

For lab steps, see [SSRF labs](../nothing-much/03-ssrf.md).

---

Previous: [9. Security logging and monitoring failures](09-logging-and-monitoring.md) | Next: [11. Cross-site scripting (XSS)](11-cross-site-scripting.md)
