[Home](../README.md) / [All topics](README.md) / Files and server

# File inclusion (LFI and RFI)

> **In plain words:** The site loads a file chosen by the attacker.

Some sites build a page from smaller files and let the URL choose which one. That's a bit like letting a stranger pick what goes into your sandwich.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Practice: step by step](#practice-step-by-step) · [How the PHP wrapper works](#how-the-php-wrapper-works) · [LFI or path traversal?](#lfi-or-path-traversal) · [Remote file inclusion](#remote-file-inclusion) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

- **Local file inclusion (LFI):** the app includes a file that is already on the server.
- **Remote file inclusion (RFI):** the app includes a file from another server.

It can expose private data or run code.

## Impact: why should you care?

Reading is bad. Running is worse:

- Source code, settings and passwords are read.
- With LFI, code can run if the attacker can place it in a file, such as a log.
- With RFI, the attacker's own code runs on the server.

## Practice: step by step

**Your goal:** Find out how far a `page=` or `file=` parameter can take you.

**The method:** Start with a file that is safe to read, then try more useful ones.

**Let's do it, step by step**

1. **System file:** try `/etc/passwd`, then `../../../../etc/passwd`.
2. **Application files:**

```text
../../../../var/www/html/config.php
../../../../var/www/app/config/database.php
```

3. **Source code:** use a PHP wrapper and decode the Base64 result:

```text
?file=php://filter/convert.base64-encode/resource=index.php
```

4. **Session files:** `/var/lib/php/sessions/sess_<id>`
5. **Environment variables:** `/proc/self/environ`
6. **Logs:** `/var/log/apache2/error.log` or `/var/log/nginx/error.log`
7. **Log poisoning, only in a lab:** put PHP code in the `User-Agent` header, then include the access log. If the code runs, you have proved the highest impact.

## How the PHP wrapper works

```php
include("php://filter/convert.base64-encode/resource=index.php");
```

1. PHP opens `index.php`.
2. It applies the Base64 filter.
3. It outputs the encoded text.
4. It does **not** run the code in `index.php`, so you can read it.

## LFI or path traversal?

LFI uses `include()`, which can run code. Path traversal uses functions such as `readfile()`, which only read. One does not turn into the other.

| URL | LFI? | Path traversal? |
|---|---|---|
| `/index.php?page=../../../../etc/passwd` | Yes, if the input reaches `include()` | Yes, if it reaches `readfile()` |
| `/index.php../../../../etc/passwd` | Normally no | Possible |
| `/images/../../../../etc/passwd` | No | Yes |
| Path handled by a route | Possible | Depends on the back end |

**Tip:** if an uploaded PHP file is shown as text, test parameters such as `?file=` and `?download=` with a PHP wrapper. If the wrapper works, the file may be loaded by `include()`. Some reading functions also accept wrappers, so confirm that code really runs.

## Remote file inclusion

RFI through `http://` needs both PHP settings:

```ini
allow_url_fopen = On
allow_url_include = On
```

Without `allow_url_include`, it is not possible.

## Mitigation: how do we fix it?

Don't let strangers choose the ingredients:

- Don't pass file names from users to `include()`. Use a fixed list, such as `home` for `home.php`.
- Keep `allow_url_include` off, and `allow_url_fopen` too if you don't need it.
- Limit PHP to its own folders with `open_basedir`.
- Give the web server account the least access it needs.
- Store logs and uploads where they can't be included.

---

### Before you go

You now know the difference between reading a file and running it. Let's bring our own file next time.

Previous: [Directory traversal](28-directory-traversal.md) | Next: [File upload vulnerabilities](30-file-upload.md)
