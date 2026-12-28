[Home](../README.md) / [All topics](README.md) / Browser attacks

# Content Security Policy (CSP)

> **In plain words:** A browser rule list that limits what a page may load.

**On this page:** [What it is](#what-it-is) · [Limiting scripts](#limiting-scripts) · [Bypassing CSP by policy injection](#bypassing-csp-by-policy-injection) · [Stopping clickjacking](#stopping-clickjacking)

## What it is

CSP is a response header that tells the browser which scripts, images and other resources a page may load, and who may put the page in a frame. It reduces the damage from XSS and other attacks.

```http
Content-Security-Policy: script-src 'self'; frame-ancestors 'none'
```

A policy has one or more directives, separated by semicolons.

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

## Bypassing CSP by policy injection

Some sites place user input in the policy itself, often in `report-uri`. A semicolon then lets an attacker add a directive.

**Lab: reflected XSS protected by CSP**

1. Search for `<img src=1 onerror=alert(1)>`. CSP blocks it.
2. In the response, the `report-uri` directive contains a `token` parameter that you control.
3. Add a directive through that parameter:

```text
https://YOUR-LAB-ID.web-security-academy.net/?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

`script-src-elem` applies only to script elements and takes priority over `script-src` for them.

## Stopping clickjacking

| Goal | Directive |
|---|---|
| Same site may frame the page | `frame-ancestors 'self'` |
| Nobody may frame the page | `frame-ancestors 'none'` |
| Named sites may frame it | `frame-ancestors 'self' https://normal-website.com https://*.robust-website.com` |

- It is more flexible than `X-Frame-Options`, because it accepts several domains and wildcards.
- It checks every parent frame.
- Use both headers if you need to support old browsers.

---

Previous: [DOM-based XSS](20-dom-based-xss.md) | Next: [Dangling markup injection](22-dangling-markup.md)
