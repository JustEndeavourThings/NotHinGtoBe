[Home](../README.md) / [Black box testing](README.md)

# 3. Basic checks

> **In plain words:** Plain-text traffic, error messages, SQL injection and XSS.

**On this page:** [HTTP or HTTPS](#http-or-https) · [Error messages](#error-messages) · [SQL injection](#sql-injection) · [Cross-site scripting with Dalfox](#cross-site-scripting-with-dalfox)

## HTTP or HTTPS

If the login page uses HTTP, passwords travel as plain text. Anyone on the network path can read them with a tool such as Wireshark.

## Error messages

- **What to look for:** detailed errors, such as a 500 error page.
- **Why it matters:** they may reveal framework versions or other internal details.
- **How to check:** in Burp, change a value such as `product=2` to `product=abc` and read the reply.
- **Mitigation:**
  - Show users only short, general messages.
  - Turn off debug mode in production.
  - Replace default error pages.
  - Validate input.

## SQL injection

*This row is empty in my checklist.* See [SQL injection](../owasp/03b-sql-injection.md) and [SQLMap commands](../nothing-much/17-sqlmap-and-sqli.md).

## Cross-site scripting with Dalfox

- **What it does:** Dalfox is a fast scanner written in Go. It analyses parameters and finds reflected, stored and blind XSS. It can also check for SQL injection, template injection and open redirects.
- **Impact of XSS:** stolen data, impersonation, account takeover, browser control and malware.
- **How to run it:** `-b` sets your own address for blind XSS callbacks.

```bash
dalfox url "http://testphp.vulnweb.com/listproducts.php?cat=123&artist=123&asdf=ff" -b https://YOUR-CALLBACK-ADDRESS
```

- **Mitigation:** filter and validate input, encode output, protect cookies and use a WAF.

---

Previous: [2. Finding hidden content](02-finding-hidden-content.md) | Next: [4. Login and logic checklist](04-login-and-logic-checklist.md)
