[Home](../README.md) / [API security](README.md) / API tools: test

# OWASP ZAP

| Reference | Details |
|---|---|
| **Purpose** | A free scanner that reads the API's documentation and tests every endpoint. |
| **When to use** | You have an OpenAPI, SOAP or GraphQL definition |
| **Requirements** | Docker, or the ZAP app |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful options](#useful-options) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

Install [Docker](https://www.docker.com), then download ZAP:

```bash
docker pull ghcr.io/zaproxy/zaproxy:stable
```

## Procedure

1. **Start with a safe scan.** `-S` turns off the active attacks:

```bash
docker run -v "$(pwd)":/zap/wrk/:rw -t ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py \
  -t https://api.example.com/openapi.json -f openapi -S -r safe-report.html
```

2. **Run the full scan,** on a test system:

```bash
docker run -v "$(pwd)":/zap/wrk/:rw -t ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py \
  -t https://api.example.com/openapi.json -f openapi -r report.html
```

3. **Add your login.** ZAP adds this header to every request:

```bash
docker run -v "$(pwd)":/zap/wrk/:rw -e ZAP_AUTH_HEADER_VALUE="Bearer <TOKEN>" \
  -t ghcr.io/zaproxy/zaproxy:stable zap-api-scan.py \
  -t https://api.example.com/openapi.json -f openapi -r report.html
```

4. Open `report.html` in your browser and start with the high-risk results.
5. Repeat each result by hand to confirm it.

## Useful options

| Option | Meaning |
|---|---|
| `-t` | The definition file or its URL |
| `-f` | `openapi`, `soap` or `graphql` |
| `-S` | Safe mode, without active attacks |
| `-O` | Use a different host from the one in the definition |
| `-r` | HTML report |
| `-J` | JSON report |

## Interpreting the results

- SQL injection and other input problems.
- Missing security headers and detailed errors.

## Tips

- The full scan sends attacks and can change data. Do not run it on a live system without clear permission.
- Scanners rarely find permission problems. Test those by hand.

---

Previous: [jwt_tool](11-jwt-tool.md) | Next: [Nuclei](13-nuclei.md)
