[Home](../README.md) / [Web security](README.md) / Files and server

# Directory listing

| Reference | Details |
|---|---|
| **Summary** | The web server displays the contents of folders without an index file. |
| **Impact** | Disclosure of backups, configuration files, keys and documents. |
| **Typical severity** | Low to Medium |
| **CWE** | [CWE-548](https://cwe.mitre.org/data/definitions/548.html) |
| **OWASP Top 10 (2025)** | A01 Broken Access Control |
| **Where to test** | `/backup/`, `/uploads/`, `/assets/`, `/logs/` and other static folders |
| **Tools** | Gobuster, ffuf |
| **Remediation** | Disable directory listing on the web server. |

**On this page:** [Description](#description) · [Impact](#impact) · [Identification](#identification) · [Mitigation](#mitigation)

## Description

If a folder has no index file, such as `index.html`, a badly configured server displays its contents instead of refusing with `403 Forbidden`. Visitors may find backups, settings or other private files.

## Impact

- Disclosure of backups, settings, keys and private documents.
- Disclosure of the application's structure through file names.
- Severity depends on the content of the folder and is often low without sensitive files.

## Identification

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
