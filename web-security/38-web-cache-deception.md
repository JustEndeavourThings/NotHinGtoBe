[Home](../README.md) / [All topics](README.md) / HTTP and caching

# Web cache deception

> **In plain words:** Your private page is stored where others can read it.

**On this page:** [What it is](#what-it-is) · [How it works](#how-it-works) · [Cache rules](#cache-rules) · [Example](#example)

## What it is

The cache and the server read a URL differently. The attacker tricks the cache into storing a private page as if it were a public file.

| | Cache poisoning | Cache deception |
|---|---|---|
| Goal | Give harmful content to others | Read someone's private content |
| Method | Store a bad response | Store the victim's own response |

## How it works

1. The victim opens a special link while logged in.
2. The server returns their private page.
3. The cache thinks it is a static file and stores it.
4. The attacker opens the same link and reads it.

## Cache rules

Caches normally store static files and not personal pages:

| Rule | Example |
|---|---|
| File ending | `.js`, `.css` |
| Folder | `/static`, `/assets` |
| File name | `robots.txt`, `favicon.ico` |

## Example

```text
http://example.com/user/123/profile/wcd.css
```

- **The server** ignores `wcd.css` and returns the profile of user 123.
- **The cache** sees a `.css` file and stores it.

---

Previous: [Web cache poisoning](37-web-cache-poisoning.md) | Next: [Cryptographic failures](39-cryptographic-failures.md)
