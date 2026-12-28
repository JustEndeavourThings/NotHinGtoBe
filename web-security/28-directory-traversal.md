[Home](../README.md) / [All topics](README.md) / Files and server

# Directory traversal

> **In plain words:** A changed file path makes the server hand over files it should keep private.

**On this page:** [What it is](#what-it-is) · [How it works](#how-it-works) · [Types](#types) · [Getting past common filters](#getting-past-common-filters) · [Mitigation](#mitigation)

## What it is

Directory traversal, also called path traversal, uses sequences such as `../` to leave the intended folder. It can expose:

- Application code and data
- Passwords for back-end systems
- Sensitive operating system files

## How it works

1. A page loads an image by name: `/loadImage?filename=218.png`
2. The server reads `/var/www/images/218.png`.
3. The attacker asks for `/loadImage?filename=../../../etc/passwd`.
4. The server reads `/var/www/images/../../../etc/passwd`, which is `/etc/passwd`.

On Windows, both `../` and `..\` work:

```text
https://insecure-website.com/loadImage?filename=..\..\..\windows\win.ini
```

## Types

| Type | Example request | Unsafe code |
|---|---|---|
| Relative path | `GET /download?file=../../../../etc/passwd` | `readfile("uploads/" . $_GET['file']);` |
| Absolute path | `GET /view?file=/etc/passwd` | `readfile($_GET['file']);` |
| Full control of the file name | `POST /export` with `filename=../../config.php` | `new File(request.getParameter("filename"));` |

## Getting past common filters

| Filter | Bypass |
|---|---|
| Blocks `../` but accepts full paths | `/etc/passwd` |
| Removes `../` once | `....//....//....//etc/passwd` |
| Blocks plain `../` | URL-encode it: `%2e%2e%2f`, or twice: `%252e%252e%252f` |
| Requires a starting folder | `/var/www/images/../../../etc/passwd` |
| Requires a file ending | `../../../etc/passwd%00.png` |

`%00` is a null byte. In older software it ends the text early, so `.png` is ignored.

## Mitigation

- Do not build file paths from user input.
- If you must, compare the input with a list of allowed names and check that the final path stays in the intended folder.
- Restrict file permissions.
- Add a web application firewall (WAF) as an extra layer.

---

Previous: [WebSocket vulnerabilities](27-websockets.md) | Next: [File inclusion (LFI and RFI)](29-file-inclusion.md)
