[Home](../README.md) / [API security](README.md) / API tools: find and send

# Kiterunner

| Reference | Details |
|---|---|
| **Purpose** | Finds hidden API endpoints with paths, methods and values taken from real APIs. |
| **When to use** | You want endpoints that are not documented |
| **Requirements** | The `kr` program |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful options](#useful-options) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

Download a ready-made copy from the [releases page](https://github.com/assetnote/kiterunner/releases).

## Procedure

1. **See the available wordlists:**

```bash
kr wordlist list
```

2. **Start small.** This uses the first 20,000 routes:

```bash
kr scan https://api.example.com -A=apiroutes-210228:20000 -x 5
```

3. **Hide "not found" replies.** If most replies have the same length, such as 34, ignore it:

```bash
kr scan https://api.example.com -A=apiroutes-210228:20000 -x 5 --ignore-length=34
```

4. **Add your login:**

```bash
kr scan https://api.example.com -A=apiroutes-210228:20000 -x 5 -H "Authorization: Bearer <TOKEN>"
```

5. Send each interesting result to [Burp Suite](04-burp-suite.md) and check it by hand.

## Useful options

| Option | Meaning |
|---|---|
| `-A` | Use an Assetnote wordlist. `:20000` limits its length |
| `-w` | Use your own wordlist |
| `-x` | Connections to each host. Keep it low |
| `-j` | Number of hosts to test at the same time |
| `--ignore-length` | Hide replies with this length |
| `--fail-status-codes` | Status codes that count as "not found" |

## Interpreting the results

- Admin, debug and internal paths.
- Endpoints that reply `401` or `403`. They exist, so test their permissions.
- Old versions.

## Tips

- Kiterunner also sends `POST`, `PUT` and `DELETE` requests. Do not run it on a live system without clear permission.

---

Previous: [mitmproxy2swagger](06-mitmproxy2swagger.md) | Next: [ffuf](08-ffuf.md)
