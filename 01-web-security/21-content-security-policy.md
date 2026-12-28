[Home](../README.md) / [Web security](README.md) / Browser attacks

# Content Security Policy (CSP)

| Reference | Details |
|---|---|
| **Summary** | A response header that restricts the resources a page can load and execute. |
| **Impact** | A missing or weak policy removes an important layer of protection against XSS. |
| **Typical severity** | Low to Medium |
| **CWE** | [CWE-693](https://cwe.mitre.org/data/definitions/693.html), [CWE-1021](https://cwe.mitre.org/data/definitions/1021.html) |
| **OWASP Top 10 (2025)** | A06 Insecure Design |
| **Where to test** | `Content-Security-Policy` header, `unsafe-inline`, wildcards, input reflected in the policy |
| **Tools** | CSP Evaluator, Burp Suite |
| **Remediation** | Apply a strict policy with a new nonce for each response. |
| **Practice** | 1 step-by-step lab |

**On this page:** [Description](#description) · [Impact](#impact) · [Limiting scripts](#limiting-scripts) · [Labs](#labs) · [Clickjacking protection](#clickjacking-protection) · [Mitigation](#mitigation)

## Description

CSP is a response header that tells the browser which scripts, images and other resources a page may load, and who may put the page in a frame. It reduces the damage from XSS and other attacks.

```http
Content-Security-Policy: script-src 'self'; frame-ancestors 'none'
```

A policy has one or more directives, separated by semicolons.

## Impact

A missing or weak policy is not usually exploitable on its own, but it removes a layer of protection:

- XSS payloads execute without restriction.
- Stolen data can be sent to any address.
- The page can be framed for [clickjacking](24-clickjacking.md).

## Limiting scripts

| Goal | Directive |
|---|---|
| Scripts from the same site only | `script-src 'self'` |
| Scripts from one other domain | `script-src https://scripts.normal-website.com` |
| Scripts with the right one-time value | `script-src 'nonce-RANDOM'` |
| Scripts with a known fingerprint | `script-src 'sha256-HASH'` |

- **Outside domains:** if an attacker can place content there, the rule does not help.
- **Nonces:** create a new, unguessable value for every page load.
- **Hashes:** update the hash whenever the script changes.

Many policies still allow images, so an `img` tag may be able to send data out. Chrome blocks some of these requests.

## Labs

Select a lab to open its steps.

<details>
<summary><b>Lab 1: Reflected XSS with CSP bypass</b></summary>

**Goal:** Show an alert although CSP blocks scripts.

**Method:** The `token` parameter is reflected in the policy, so a semicolon adds a directive. `script-src-elem` takes priority over `script-src` for script elements.

**Steps**

1. Search for `<img src=1 onerror=alert(1)>`. CSP blocks it.
2. In the response, find `report-uri` in the policy. It contains `token`.
3. Open this address in Chrome:

```text
https://YOUR-LAB-ID.web-security-academy.net/?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

For a policy that blocks this technique, see [Dangling markup](22-dangling-markup.md).

</details>

## Clickjacking protection

| Goal | Directive |
|---|---|
| Same site may frame the page | `frame-ancestors 'self'` |
| No site may frame the page | `frame-ancestors 'none'` |
| Named sites may frame it | `frame-ancestors 'self' https://normal-website.com https://*.robust-website.com` |

- It is more flexible than `X-Frame-Options`, because it accepts several domains and wildcards.
- It checks every parent frame.
- Use both headers if you need to support old browsers.

## Mitigation

- Start with a strict policy, using a new nonce for every page load.
- Avoid `'unsafe-inline'`, `'unsafe-eval'` and wide wildcards.
- Never place user input in the policy.
- Set `object-src 'none'`, `base-uri 'none'` and `frame-ancestors`.
- Use `Content-Security-Policy-Report-Only` to test before you enforce it.
- Treat CSP as a second layer. Still fix the XSS itself.

---

Previous: [DOM-based XSS](20-dom-based-xss.md) | Next: [Dangling markup injection](22-dangling-markup.md)
