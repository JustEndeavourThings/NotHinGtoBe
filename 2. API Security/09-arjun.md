[Home](../README.md) / [API security](README.md) / API tools: find and send

# Arjun

| Reference | Details |
|---|---|
| **Purpose** | Finds hidden parameters that an endpoint accepts. |
| **When to use** | You know the endpoint and want to know what else it accepts |
| **Requirements** | Python 3 |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful options](#useful-options) · [Interpreting the results](#interpreting-the-results)

## Install

```bash
pipx install arjun
```

## Procedure

1. **Test a `GET` endpoint:**

```bash
arjun -u https://api.example.com/v1/users
```

2. **Test an endpoint that takes JSON:**

```bash
arjun -u https://api.example.com/v1/users -m JSON
```

3. **Add your login:**

```bash
arjun -u https://api.example.com/v1/users --headers "Authorization: Bearer <TOKEN>"
```

4. **Save the result:**

```bash
arjun -u https://api.example.com/v1/users -oJ result.json
```

5. Try each parameter it finds by hand, for example `admin=true` or `debug=1`.

## Useful options

| Option | Meaning |
|---|---|
| `-m` | Method: `GET`, `POST`, `JSON` or `XML` |
| `-i` | Read targets from a file |
| `--include` | Data to send with every request |
| `--ratelimit` | Requests per second |
| `--stable` | One request at a time, with pauses |

## Interpreting the results

- Names such as `admin`, `role`, `debug`, `user_id` and `price`.
- A parameter that changes the reply. It may lead to **mass assignment**.

---

Previous: [ffuf](08-ffuf.md) | Next: [sj (Swagger Jacker)](10-sj.md)
