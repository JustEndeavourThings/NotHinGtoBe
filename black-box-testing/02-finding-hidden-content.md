[Home](../README.md) / [Black box testing](README.md)

# 2. Finding hidden content

> **In plain words:** Look for pages and files that are not linked anywhere.

## Folder search with dirb

- **What it does:** tries many common names to find hidden pages.
- **What you may find:** admin panels, backups, configuration files and default installations.
- **How to run it:**

```bash
dirb http://<domain>
```

## Directory traversal

- **What it is:** changing a file path to reach files outside the web folder.
- **What it exposes:** application code, back-end passwords and system files.
- **How to check:** in Burp, find a request that loads an image by name and replace the name with a path such as `../../../etc/passwd`.
- **Mitigation:** validate input, avoid user input in file paths, restrict file permissions and add a WAF.

More: [Directory traversal](../owasp/03a-directory-traversal.md).

## Admin panel search

- **What it is:** looking for the login page used by administrators.
- **Why it matters:** the admin area controls the whole application.
- **How to check:** use a tool such as OKadminFinder, a Python script that searches for admin pages. Similar tools are on GitHub.

---

Previous: [1. Information gathering](01-information-gathering.md) | Next: [3. Basic checks](03-basic-checks.md)
