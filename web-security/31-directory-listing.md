[Home](../README.md) / [All topics](README.md) / Files and server

# Directory listing

> **In plain words:** The server shows a list of all files in a folder.

Someone left the filing cabinet open with a neat label on every drawer. No hacking needed. You just read the labels.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Find it](#find-it) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

If a folder has no index file, such as `index.html`, a badly configured server displays its contents instead of refusing with `403 Forbidden`. Visitors may find backups, settings or other private files.

## Impact: why should you care?

Maybe it's nothing. Maybe it's last night's backup:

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

## Mitigation: how do we fix it?

One setting closes the cabinet:

- **Apache:** use `Options -Indexes`.
- **Nginx:** use `autoindex off;`, which is the default.
- **IIS:** turn off **Directory Browsing**.
- Keep backups and settings outside the web folder.

---

### Before you go

Easy to find and easy to fix. I wish they were all like this! Now, let's talk to the waiter.

Previous: [File upload vulnerabilities](30-file-upload.md) | Next: [Server-side request forgery (SSRF)](32-ssrf.md)
