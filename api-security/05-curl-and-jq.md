[Home](../README.md) / [API security](README.md) / API tools: find and send

# curl and jq

| Reference | Details |
|---|---|
| **Purpose** | curl sends requests from the terminal. jq reads the JSON that comes back. |
| **When to use** | Quick checks, scripts and proof for a report |
| **Requirements** | A terminal |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful jq commands](#useful-jq-commands) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

- **curl** is already on Windows 10 and 11, macOS and most Linux systems.
- **jq** is available from [jqlang.org](https://jqlang.org/download/).

The examples are for Bash. In Windows PowerShell, type `curl.exe` instead of `curl`.

## Procedure

1. **Read something:**

```bash
curl -s https://api.example.com/v1/users/me -H "Authorization: Bearer <TOKEN>" | jq
```

2. **See the status and headers:**

```bash
curl -i https://api.example.com/v1/users/me -H "Authorization: Bearer <TOKEN>"
```

3. **Send JSON:**

```bash
curl -s -X POST https://api.example.com/v1/orders \
  -H "Authorization: Bearer <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1, "quantity": 1}'
```

4. **Ask which methods are allowed:**

```bash
curl -i -X OPTIONS https://api.example.com/v1/orders/1
```

5. **Compare the status with and without a login:**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://api.example.com/v1/orders/1
```

## Useful jq commands

| Goal | Command |
|---|---|
| Show it neatly | `jq .` |
| One field | `jq '.email'` |
| One field from a list | `jq '.items[].id'` |
| Only some items | `jq '.items[] \| select(.role == "admin")'` |
| All field names | `jq 'keys'` |

## Interpreting the results

- `200` where you expect `401` or `403`.
- Hidden fields such as `isAdmin`, `role` or `password_hash`.

## Tips

- Add `-x http://127.0.0.1:8080 -k` to send the request through Burp in a lab. `-k` skips the certificate check.

---

Previous: [Burp Suite for APIs](04-burp-suite.md) | Next: [mitmproxy2swagger](06-mitmproxy2swagger.md)
