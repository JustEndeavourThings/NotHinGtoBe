[Home](../README.md) / [All topics](README.md) / Browser attacks

# Content Security Policy (CSP)

> **In plain words:** A browser rule list that limits what a page may load.

CSP is the bouncer at the door of your web page: "You're not on the list, you're not loading." It's a good bouncer. But what if a guest can write their own name on the list?

**On this page:** [What it is](#what-it-is) · [Impact](#impact) · [Limiting scripts](#limiting-scripts) · [Labs](#labs) · [Stopping clickjacking](#stopping-clickjacking) · [Mitigation](#mitigation)

<details>
<summary><b>Jump to a lab (1)</b></summary>

1. [Reflected XSS with CSP bypass](#lab-reflected-xss-with-csp-bypass)

</details>

## What it is

CSP is a response header that tells the browser which scripts, images and other resources a page may load, and who may put the page in a frame. It reduces the damage from XSS and other attacks.

```http
Content-Security-Policy: script-src 'self'; frame-ancestors 'none'
```

A policy has one or more directives, separated by semicolons.

## Impact

A missing or weak policy is not usually an attack by itself, but it removes a safety net:

- XSS can run without any obstacle.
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

### Lab: Reflected XSS with CSP bypass

**Goal:** Show an alert although CSP blocks scripts.

**Method:** The site copies a `token` value into its own policy. A semicolon lets you add a rule. `script-src-elem` takes priority over `script-src` for script tags.

**Steps**

1. Search for `<img src=1 onerror=alert(1)>`. CSP blocks it.
2. In the response, find `report-uri` in the policy. It contains `token`.
3. Open this address in Chrome:

```text
https://YOUR-LAB-ID.web-security-academy.net/?search=<script>alert(1)</script>&token=;script-src-elem 'unsafe-inline'
```

For a policy too strict for this trick, see [Dangling markup](22-dangling-markup.md).

## Stopping clickjacking

| Goal | Directive |
|---|---|
| Same site may frame the page | `frame-ancestors 'self'` |
| Nobody may frame the page | `frame-ancestors 'none'` |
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
