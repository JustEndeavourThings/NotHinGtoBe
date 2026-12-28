[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Information disclosure

> **In plain words:** The site gives away details it should keep private.

## What it is

A website unintentionally reveals sensitive information.

## Causes

- Internal content left in public pages
- Insecure settings
- Flawed design

## Lab techniques

### 1. Error messages

Change `productId=1` to text such as `productId=abcd`. The error shows a software version.

### 2. Debug page

1. Use Burp's **Discover content** on the target.
2. Open the page found under `/cgi-bin`.
3. Read the secret key on it.

### 3. Backup files

Use **Discover content** or `robots.txt` to find backup copies of source code.

### 4. A hidden header

1. Send a `TRACE` request to `/admin`. The reply shows a header named `X-Custom-IP-Authorization`.
2. In Burp's **Match and replace**, add this header to every request:

```http
X-Custom-IP-Authorization: 127.0.0.1
```

3. Open the admin panel.

### 5. Version control history

1. Check whether `/.git` is accessible and download it:

```bash
wget -r https://YOUR-LAB-ID.web-security-academy.net/.git/
```

2. In the downloaded folder, view the history:

```bash
git log -p
```

3. An old change contains the admin password.

---

Previous: [Security logging and monitoring failures](45-logging-and-monitoring.md) | Next: [APIs: basics and testing](47-apis.md)
