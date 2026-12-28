[Home](../README.md) / [Web security](README.md) / Injection

# DDL hijacking

| Reference | Details |
|---|---|
| **Summary** | Misuse of Data Definition Language statements changes the structure or logic of a database. |
| **Impact** | Loss of data and service interruption. |
| **Typical severity** | High |
| **CWE** | [CWE-89](https://cwe.mitre.org/data/definitions/89.html), [CWE-250](https://cwe.mitre.org/data/definitions/250.html) |
| **OWASP Top 10 (2025)** | A05 Injection |
| **Where to test** | Database accounts with `CREATE`, `ALTER` or `DROP` rights |
| **Tools** | Database client |
| **Remediation** | Remove `CREATE`, `ALTER` and `DROP` rights from the application's database account. |

## Description

An attacker misuses Data Definition Language (DDL) statements to change the structure or logic of a database.

DDL defines the structure of a database:

| Statement | What it does |
|---|---|
| `CREATE` | Adds a table or other object |
| `ALTER` | Changes one |
| `DROP` | Deletes one |
| `TRUNCATE` | Empties a table |
| `RENAME` | Changes a name |

## Impact

- Loss of data and service interruption.
- Persistence through hidden changes, such as a new trigger.
- Modification of database permissions or rules.

## Mitigation

- Don't give the application's database account the right to use `CREATE`, `ALTER` or `DROP`.
- Use a separate account for planned changes to the structure.
- Stop [SQL injection](08-sql-injection.md) with prepared statements.
- Record structure changes and send an alert for unexpected ones.
- Keep tested backups.

---

Previous: [CRLF injection](17-crlf-injection.md) | Next: [Cross-site scripting (XSS)](19-cross-site-scripting.md)
