[Home](../README.md) / [All topics](README.md) / Injection

# DDL hijacking

> **In plain words:** Changing the database's structure instead of reading its data.

Most attackers want to read the book. This one rewrites the table of contents. Short page, big consequences.

## What it is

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

- Tables are deleted or emptied, and the service stops.
- Hidden changes, such as a new trigger, keep working after the attack.
- Permissions or rules in the database are changed.

## Mitigation

- Don't give the application's database account the right to use `CREATE`, `ALTER` or `DROP`.
- Use a separate account for planned changes to the structure.
- Stop [SQL injection](08-sql-injection.md) with prepared statements.
- Record structure changes and send an alert for unexpected ones.
- Keep tested backups.

---

Previous: [CRLF injection](17-crlf-injection.md) | Next: [Cross-site scripting (XSS)](19-cross-site-scripting.md)
