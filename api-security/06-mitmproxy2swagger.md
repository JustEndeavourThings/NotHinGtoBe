[Home](../README.md) / [API security](README.md) / API tools: find and send

# mitmproxy2swagger

| Reference | Details |
|---|---|
| **Purpose** | Turns recorded traffic into API documentation (OpenAPI). |
| **When to use** | There is no documentation |
| **Requirements** | Python 3 and mitmproxy |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Useful options](#useful-options) · [Tips](#tips)

## Install

```bash
pip install mitmproxy mitmproxy2swagger
```

## Procedure

1. **Start the recorder:**

```bash
mitmweb
```

2. Set your browser or phone to use the proxy address it shows. Install its certificate from `mitm.it` on a test device only.
3. **Use the app.** Click every feature.
4. In mitmweb, choose **File > Save** and save it as `flows`.
5. **First pass.** It lists the paths it found:

```bash
mitmproxy2swagger -i flows -o api.yaml -p https://api.example.com/v1
```

6. Open `api.yaml` in a text editor. Remove `ignore:` from each path you want to keep.
7. **Second pass.** Run the same command again. It adds the details.
8. Import `api.yaml` into [Postman](03-postman.md) or scan it with [ZAP](12-zap.md).

## Useful options

| Option | Meaning |
|---|---|
| `-i` | Input: a mitmproxy file, or a HAR file saved from the browser |
| `-o` | Output file |
| `-p` | The start of the API address |
| `--examples` | Add real examples from the traffic |
| `--headers` | Add headers from the traffic |

## Tips

- `--examples` and `--headers` can write tokens and personal data into the file. Remove them before you share it.
- Remove the mitmproxy certificate from the device after testing.

---

Previous: [curl and jq](05-curl-and-jq.md) | Next: [Kiterunner](07-kiterunner.md)
