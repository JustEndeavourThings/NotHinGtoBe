[Home](../README.md) / [All topics](README.md) / Injection

# DDL hijacking

> **In plain words:** Changing the database's structure instead of reading its data.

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

---

Previous: [CRLF injection](17-crlf-injection.md) | Next: [Cross-site scripting (XSS)](19-cross-site-scripting.md)
