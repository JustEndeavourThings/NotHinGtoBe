[Home](../README.md) / [Web security](README.md) / Injection

# XPath injection

| Reference | Details |
|---|---|
| **Summary** | User input alters an XPath query that searches XML data. |
| **Impact** | Authentication bypass and disclosure of XML data. |
| **Typical severity** | High |
| **CWE** | [CWE-643](https://cwe.mitre.org/data/definitions/643.html) |
| **OWASP Top 10 (2025)** | A05 Injection |
| **Where to test** | Login and search functions backed by XML |
| **Tools** | Burp Suite |
| **Remediation** | Use parameterized XPath queries and validate input. |

**On this page:** [Description](#description) · [Impact](#impact) · [Example](#example) · [Common test payloads](#common-test-payloads) · [Mitigation](#mitigation)

## Description

XPath is a language for finding items in an XML document. It is comparable to SQL for relational databases. If user input goes into an XPath query without checks, an attacker can change the query.

## Impact

- Authentication without a valid password.
- Gradual extraction of the complete XML document.
- Access to the entire document, because XPath has no access control.

## Example

The user list:

```xml
<users>
  <user><username>jeremy</username><password>cheesecake</password></user>
  <user><username>jessamy</username><password>tiramisu</password></user>
</users>
```

The login query:

```text
/users/user[username/text()='<USERNAME>' and password/text()='<PASSWORD>']
```

### Attack steps

1. A normal login checks both values:

```text
/users/user[username/text()='jeremy' and password/text()='cheesecake']
```

2. The attacker enters `jeremy' or '1'='1` as the username and leaves the password empty:

```text
/users/user[username/text()='jeremy' or '1'='1' and password/text()='']
```

3. `and` is evaluated before `or`, so the query matches `jeremy` without the password.

## Common test payloads

```text
' or '1'='1
' or ''='
'] | //user/*
'] | //user/*[contains(text(),'admin')]
```

## Mitigation

- Use parameterized XPath queries if your library supports them.
- Otherwise, allow only expected characters, such as letters and digits, and reject quotes.
- Never store plain-text passwords in XML files.
- Show users general error messages.

---

Previous: [XML injection and XXE](12-xml-injection-xxe.md) | Next: [LDAP injection](14-ldap-injection.md)
