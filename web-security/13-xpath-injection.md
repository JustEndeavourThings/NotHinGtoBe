[Home](../README.md) / [All topics](README.md) / Injection

# XPath injection

> **In plain words:** Like SQL injection, but against data stored in XML.

If you enjoyed SQL injection, meet its quieter cousin. Same trick, different filing cabinet. This one keeps its records in XML.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Example](#example) · [Common test payloads](#common-test-payloads) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

XPath is a language for finding items in an XML document. Think of it as SQL for XML trees. If user input goes into an XPath query without checks, an attacker can change the query.

## Impact: why should you care?

No users, no permissions, no locked drawers:

- Login without a valid password.
- The whole XML document read, piece by piece.
- XPath has no user permissions, so nothing inside the document is off limits.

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

## Mitigation: how do we fix it?

You already know most of this from SQL injection:

- Use parameterized XPath queries if your library supports them.
- Otherwise, allow only expected characters, such as letters and digits, and reject quotes.
- Never store plain-text passwords in XML files.
- Show users general error messages.

---

### Before you go

Short and sweet. Next, let's open the company's address book.

Previous: [XML injection and XXE](12-xml-injection-xxe.md) | Next: [LDAP injection](14-ldap-injection.md)
