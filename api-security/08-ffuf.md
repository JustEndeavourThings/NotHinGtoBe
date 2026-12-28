[Home](../README.md) / [API security](README.md) / API tools: find and send

# ffuf

| Reference | Details |
|---|---|
| **Purpose** | Tries a long list of words in any part of a request, very quickly. |
| **When to use** | Finding hidden paths, versions, parameters or IDs |
| **Requirements** | ffuf and a wordlist, such as SecLists |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful options](#useful-options) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

```bash
go install github.com/ffuf/ffuf/v2@latest
```

Ready-made copies are on the [releases page](https://github.com/ffuf/ffuf/releases). Wordlists are in [SecLists](https://github.com/danielmiessler/SecLists).

## Procedure

`FUZZ` marks the place where each word goes.

1. **Find paths:**

```bash
ffuf -w api-words.txt -u https://api.example.com/v1/FUZZ -rate 20
```

2. **Find old versions.** Put `v1`, `v2`, `v3`, `beta` and `internal` in a file:

```bash
ffuf -w versions.txt -u https://api.example.com/FUZZ/users -mc all -fc 404
```

3. **Find parameters.** `4242` is the length of the normal reply:

```bash
ffuf -w params.txt -u "https://api.example.com/v1/users?FUZZ=1" -fs 4242
```

4. **Test IDs.** Use your own test accounts:

```bash
seq 1 100 > ids.txt
ffuf -w ids.txt -u https://api.example.com/v1/orders/FUZZ -H "Authorization: Bearer <TOKEN>" -mc 200 -rate 5
```

5. **Use a request saved from Burp.** Put `FUZZ` in the file first:

```bash
ffuf -request request.txt -request-proto https -w words.txt
```

## Useful options

| Option | Meaning |
|---|---|
| `-rate` | Requests per second |
| `-mc` | Show only these status codes. `all` shows everything |
| `-fc` | Hide these status codes |
| `-fs` | Hide replies with this size |
| `-H` | Add a header |
| `-x` | Send through a proxy, such as Burp |

## Interpreting the results

- A reply with a different size or status from the others.
- `200` for an ID that belongs to another user.

## Tips

- By default ffuf has no speed limit. Always set `-rate` on a live system.

---

Previous: [Kiterunner](07-kiterunner.md) | Next: [Arjun](09-arjun.md)
