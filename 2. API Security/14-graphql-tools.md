[Home](../README.md) / [API security](README.md) / API tools: test

# GraphQL tools

| Reference | Details |
|---|---|
| **Purpose** | Three tools for reading a GraphQL schema and finding common problems. |
| **When to use** | The API has a `/graphql` endpoint |
| **Requirements** | Burp Suite and Python 3 |

**On this page:** [Choosing a method](#choosing-a-method) · [Procedure](#procedure) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips) · [Mitigation](#mitigation)

## Choosing a method

| Tool | Use it to |
|---|---|
| **InQL** | Read the schema and create queries inside Burp |
| **GraphQL Cop** | Run a quick list of common checks |
| **Clairvoyance** | Rebuild the schema when introspection is off |

**Introspection** is a GraphQL feature that describes the whole API. It is useful for developers, and for attackers too.

## Procedure

### 1. Is introspection on?

Send this query. If you get a list of types, it is on:

```bash
curl -s https://api.example.com/graphql -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { types { name } } }"}'
```

### 2. Read the schema with InQL

1. In Burp, open **Extensions > BApp Store** and install **InQL**.
2. In the InQL **Scanner**, enter the GraphQL address and start the analysis.
3. Read the queries and mutations it creates. Look for users, roles and payments.
4. Send the interesting ones to Repeater.

### 3. Run the common checks with GraphQL Cop

```bash
git clone https://github.com/dolevf/graphql-cop
cd graphql-cop
python3 -m pip install -r requirements.txt
python3 graphql-cop.py -t https://api.example.com/graphql
```

To add your login:

```bash
python3 graphql-cop.py -t https://api.example.com/graphql -H '{"Authorization": "Bearer <TOKEN>"}'
```

### 4. Rebuild a hidden schema with Clairvoyance

```bash
pip install clairvoyance
clairvoyance https://api.example.com/graphql -o schema.json
```

Then load `schema.json` into InQL.

## Interpreting the results

- Introspection is on in production.
- Another user's data appears when you change an ID.
- Mutations such as `deleteUser` work for normal users.
- Many operations can be sent in one request, which avoids rate limits.

## Tips

- GraphQL Cop includes checks for overload (DoS). List them with `-l` and leave some out with `-e`.

## Mitigation

- Turn off introspection in production, but do not rely on that alone.
- Check permissions for every field and object.
- Limit the depth, cost and number of operations in each request.

---

Previous: [Nuclei](13-nuclei.md) | Next: [OWASP Mobile Top 10](../3.%20Android%20Pentesting/01-owasp-mobile-top-10.md)
