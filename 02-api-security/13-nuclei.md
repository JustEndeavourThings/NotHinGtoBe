[Home](../README.md) / [API security](README.md) / API tools: test

# Nuclei

| Reference | Details |
|---|---|
| **Purpose** | Checks a target against thousands of ready-made tests, called templates. |
| **When to use** | A quick check for known problems |
| **Requirements** | Go, or a ready-made copy |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful options](#useful-options) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

```bash
go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest
```

## Procedure

1. **Look for exposed documentation and GraphQL:**

```bash
nuclei -u https://api.example.com -tags swagger,graphql -rl 10
```

2. **Look for wrong settings and exposed files:**

```bash
nuclei -u https://api.example.com -tags misconfig,exposure -rl 10
```

3. **Test every endpoint in an OpenAPI file:**

```bash
nuclei -l openapi.yaml -im openapi -rl 10
```

4. **Add your login and save the result:**

```bash
nuclei -u https://api.example.com -H "Authorization: Bearer <TOKEN>" -rl 10 -o results.txt
```

5. Repeat each result by hand to confirm it.

## Useful options

| Option | Meaning |
|---|---|
| `-u` | One target |
| `-l` | A file with targets |
| `-im` | Type of input file, such as `openapi`, `swagger` or `burp` |
| `-tags` | Run only these kinds of tests |
| `-rl` | Requests per second. The default is 150 |

## Interpreting the results

- Public documentation, debug pages and default passwords.
- Known weaknesses (CVEs) in the server software.

## Tips

- Templates from unknown sources can be malicious. Use the official ones, or read a template before you run it.

---

Previous: [OWASP ZAP](12-zap.md) | Next: [GraphQL tools](14-graphql-tools.md)
