[Home](../README.md) / [All topics](README.md) / HTTP and caching

# Web cache poisoning

> **In plain words:** A harmful page is saved and then served to everyone.

**On this page:** [What it is](#what-it-is) · [How caches work](#how-caches-work) · [Example](#example) · [Impact depends on](#impact-depends-on) · [Method](#method) · [Lab techniques](#lab-techniques) · [Why it happens](#why-it-happens)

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

## Lab techniques

### 1. Unkeyed header

1. The page builds a script address from `X-Forwarded-Host`.
2. On the exploit server, create `/resources/js/tracking.js` with `alert(document.cookie)`.
3. Send the request with your server in `X-Forwarded-Host`, using `/?cb=123` first.
4. Remove `cb` and repeat until the reply shows `X-Cache: hit`.

### 2. Unkeyed cookie

The `fehost` cookie appears inside a script on the page but is not part of the key:

```text
fehost=someString"-alert(1)-"someString
```

### 3. Several headers

1. `X-Forwarded-Scheme` with any value except `https` causes a redirect.
2. `X-Forwarded-Host` sets where it goes.
3. Use both on the script file, so it loads from your exploit server.

## Why it happens

- General weaknesses in the design of the cache
- Unexpected behaviour in how one site uses it

---

Previous: [HTTP request smuggling](36-request-smuggling.md) | Next: [Web cache deception](38-web-cache-deception.md)
