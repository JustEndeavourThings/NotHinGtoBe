[Home](../README.md) / [All topics](README.md) / HTTP and caching

# Web cache deception

| At a glance | |
|---|---|
| **What it means** | Your private page is stored where others can read it. |
| **What can go wrong** | Private pages, such as profiles and account details, are read. |
| **Best fix** | Send `Cache-Control: no-store, private` with every personal page. |
| **Practice** | 4 labs, step by step |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [How it works](#how-it-works) · [Cache rules](#cache-rules) · [Example](#example) · [Labs](#labs) · [Mitigation](#mitigation)

## What it is

The cache and the server read a URL differently. The attacker tricks the cache into storing a private page as if it were a public file.

| | Cache poisoning | Cache deception |
|---|---|---|
| Goal | Give harmful content to others | Read someone's private content |
| Method | Store a bad response | Store the victim's own response |

## Impact

- Private pages, such as profiles and account details, are read.
- API keys and CSRF tokens leak, which can lead to account takeover.
- The victim only needs to open one link.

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

## Labs

Select a lab to open its steps.

The goal in each lab is to get the API key that belongs to `carlos`. The method is always the same: find an address that the server treats as `/my-account` and the cache treats as a static file.

> Use a new name, such as `wcd2`, for each attempt. Otherwise you may see your own stored page.

<details>
<summary><b>Lab 1: Path mapping</b></summary>

**Goal:** Get the API key that belongs to `carlos`.

**Method:** The server ignores anything extra after `/my-account`, but the cache sees `.js`.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. In Repeater, open `/my-account/abc`. You still get your account page.
2. Open `/my-account/abc.js` twice. The second reply shows `X-Cache: hit`.
3. Deliver this from the exploit server:

```html
<script>document.location="https://YOUR-LAB-ID.web-security-academy.net/my-account/wcd.js"</script>
```

4. Open the same address yourself and copy the API key.

</details>

<details>
<summary><b>Lab 2: Path delimiters</b></summary>

**Goal:** Get the API key that belongs to `carlos`.

**Method:** The server stops reading at `;`, but the cache reads on to `.js`.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Use Intruder to test special characters in `/my-account§§abc`. Turn off payload encoding. `;` and `?` return your page.
2. Open `/my-account;abc.js` twice. The second reply comes from the cache.
3. Deliver:

```html
<script>document.location="https://YOUR-LAB-ID.web-security-academy.net/my-account;wcd.js"</script>
```

4. Open the same address and copy the API key.

</details>

<details>
<summary><b>Lab 3: Origin server normalization</b></summary>

**Goal:** Get the API key that belongs to `carlos`.

**Method:** Everything under `/resources` is cached. The server resolves `..%2f`, but the cache doesn't.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Open `/aaa/..%2fmy-account`. You get your page, so the server resolves the path.
2. Deliver:

```html
<script>document.location="https://YOUR-LAB-ID.web-security-academy.net/resources/..%2fmy-account?wcd"</script>
```

3. Open the same address and copy the API key.

</details>

<details>
<summary><b>Lab 4: Cache server normalization</b></summary>

**Goal:** Get the API key that belongs to `carlos`.

**Method:** The other way round. The server stops at an encoded `#`, while the cache resolves the path to `/resources`.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Test encoded characters after `/my-account`. `%23` still returns your page.
2. Deliver:

```html
<script>document.location="https://YOUR-LAB-ID.web-security-academy.net/my-account%23%2f%2e%2e%2fresources?wcd"</script>
```

3. Open the same address and copy the API key.

</details>

## Mitigation

- Send `Cache-Control: no-store, private` with every personal page.
- Don't let cache rules override that header.
- Make the cache check that the content type matches the file ending.
- Return 404 for unknown extra path parts.
- Make sure that the cache and the server read addresses in the same way.

---

Previous: [Web cache poisoning](37-web-cache-poisoning.md) | Next: [Cryptographic failures](39-cryptographic-failures.md)
