[Home](../README.md) / [All topics](README.md) / Files and server

# File inclusion (LFI and RFI)

> **In plain words:** The site loads a file chosen by the attacker.

**On this page:** [What it is](#what-it-is) · [What to try](#what-to-try) · [How the PHP wrapper works](#how-the-php-wrapper-works) · [LFI or path traversal?](#lfi-or-path-traversal) · [Remote file inclusion](#remote-file-inclusion)

## What it is

- **Local file inclusion (LFI):** the app includes a file that is already on the server.
- **Remote file inclusion (RFI):** the app includes a file from another server.

It can expose private data or run code.

## What to try

1. **System files:** `/etc/passwd`
2. **Application files:**

```text
../../../../var/www/html/config.php
../../../../var/www/app/config/database.php
```

3. **Apache logs:** put code in the `User-Agent` header, then include the log file.
4. **PHP wrappers:** read source code as Base64:

```text
?file=php://filter/convert.base64-encode/resource=index.php
```

5. **Session files:** `/var/lib/php/sessions/sess_<id>`
6. **Environment variables:** `/proc/self/environ`
7. **Application logs:** `/var/log/apache2/error.log` or `/var/log/nginx/error.log`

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

---

Previous: [Directory traversal](28-directory-traversal.md) | Next: [File upload vulnerabilities](30-file-upload.md)
