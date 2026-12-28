[Home](../README.md) / [All topics](README.md) / Files and server

# Directory listing

| At a glance | |
|---|---|
| **What it means** | The server shows a list of all files in a folder. |
| **What can go wrong** | Backups, settings, keys and private documents may be downloaded. |
| **Best fix** | Turn off directory listing on the web server. |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [Find it](#find-it) · [Mitigation](#mitigation)

## What it is

If a folder has no index file, such as `index.html`, a badly configured server displays its contents instead of refusing with `403 Forbidden`. Visitors may find backups, settings or other private files.

## Impact

- Backups, settings, keys and private documents may be downloaded.
- The file names show an attacker how the site is built.
- On its own it is often a small finding. What is in the folder decides how serious it is.

## Find it

Search with a Google dork:

```text
intitle:"index of" site:domain.com
```

**Check by hand**

1. Look at the page source and note folders such as `/images/` or `/uploads/`.
2. Open each folder without a file name.
3. "Index of /" means that listing is on.
4. Look for backups, settings and old files, and report what you find.

## Mitigation

- **Apache:** use `Options -Indexes`.
- **Nginx:** use `autoindex off;`, which is the default.
- **IIS:** turn off **Directory Browsing**.
- Keep backups and settings outside the web folder.

---

Previous: [File upload vulnerabilities](30-file-upload.md) | Next: [Server-side request forgery (SSRF)](32-ssrf.md)
