[Home](../README.md) / [All topics](README.md) / HTTP and caching

# Web cache poisoning

| At a glance | |
|---|---|
| **What it means** | A harmful page is saved and then served to everyone. |
| **What can go wrong** | One harmful response reaches everyone who opens the page. |
| **Best fix** | Cache only files that never change, and be strict about what counts as one. |
| **Practice** | 3 labs, step by step |

**Go to:** [What it is](#what-it-is) · [How caches work](#how-caches-work) · [Example](#example) · [Impact depends on](#impact-depends-on) · [Method](#method) · [Labs](#labs) · [Why it happens](#why-it-happens) · [Mitigation](#mitigation)

## What it is

A cache stores copies of responses to reduce the load on the server. In cache poisoning, an attacker gets a harmful response stored, and other users receive it.

## How caches work

- The **cache key** is the part of a request that the cache compares, usually the path, query and `Host`.
- If two requests have the same key, the second user gets the stored copy.
- **Unkeyed** inputs are ignored by the cache, but the server may still use them.
- The `Vary` header adds more headers to the key.

## Example

```http
GET /en?region=uk HTTP/1.1
Host: innocent-website.com
X-Forwarded-Host: attacker.com
```

```http
HTTP/1.1 200 OK
Cache-Control: public

<meta property="og:image" content="https://attacker.com/cms/social.png" />
```

The cache ignores `X-Forwarded-Host`, but the page uses it. Everyone who opens `/en?region=uk` now gets the attacker's version.

## Impact depends on

1. What the attacker manages to store
2. How many people visit the page

## Method

1. Find unkeyed inputs. The **Param Miner** extension helps.
2. Get a harmful response from the server.
3. Get that response cached.

> While testing, add a unique parameter such as `?cb=123`. It keeps your tests away from real users.

## Labs

Select a lab to open its steps.

In each lab, the goal is to show an alert to everyone who opens the home page.

<details>
<summary><b>Lab 1: Unkeyed header</b></summary>

**Goal:** Show an alert to everyone who opens the home page.

**Method:** The page builds a script address from `X-Forwarded-Host`, and the cache ignores that header.

**Steps**

1. Send the home page request to Repeater with `/?cb=123`.
2. Add `X-Forwarded-Host: example.com`. The name appears in the address of `/resources/js/tracking.js`.
3. On the exploit server, create `/resources/js/tracking.js` with `alert(document.cookie)`.
4. Put your exploit server in the header.
5. Remove `cb` and send it until the reply shows your address and `X-Cache: hit`.
6. Repeat now and then, because the cache expires.

</details>

<details>
<summary><b>Lab 2: Unkeyed cookie</b></summary>

**Goal:** Show an alert to everyone who opens the home page.

**Method:** The `fehost` cookie is written inside a script on the page, but it isn't part of the key.

**Steps**

1. Find the `fehost` value in the page source.
2. Change the cookie to break out of the string:

```text
fehost=someString"-alert(1)-"someString
```

3. Send it until the reply shows `X-Cache: hit`.

</details>

<details>
<summary><b>Lab 3: Several headers</b></summary>

**Goal:** Show an alert to everyone who opens the home page.

**Method:** One header causes a redirect and another says where it goes. Neither is enough alone.

**Steps**

1. Send `GET /resources/js/tracking.js` to Repeater with a cache buster.
2. Add `X-Forwarded-Scheme: http`. The reply is a redirect to HTTPS.
3. Add `X-Forwarded-Host` with your exploit server. The redirect now goes there.
4. On the exploit server, create `/resources/js/tracking.js` with `alert(document.cookie)`.
5. Remove the cache buster and send it until it is cached.

</details>

## Why it happens

- General weaknesses in the design of the cache
- Unexpected behaviour in how one site uses it

## Mitigation

- Cache only files that never change, and be strict about what counts as one.
- Don't use headers such as `X-Forwarded-Host` in pages. Turn them off if you don't need them.
- If an input changes the page, add it to the cache key.
- Fix "harmless" flaws such as XSS in headers. A cache can make them serious.

---

Previous: [HTTP request smuggling](36-request-smuggling.md) | Next: [Web cache deception](38-web-cache-deception.md)
