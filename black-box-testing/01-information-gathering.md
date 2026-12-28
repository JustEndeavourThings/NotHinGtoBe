[Home](../README.md) / [Black box testing](README.md)

# 1. Information gathering

> **In plain words:** Learn what the site is built with before testing it.

**On this page:** [Web server](#web-server) · [Database](#database) · [robots.txt](#robotstxt) · [XML files](#xml-files) · [Network scan](#network-scan) · [Useful references](#useful-references)

**Black box testing** means testing from the outside, without source code or inside knowledge, as a real attacker would.

## Web server

- **What it is:** the software that delivers web pages, such as Apache, Nginx, IIS or Tomcat.
- **Why it matters:** if you know the type and version, you can look up known flaws in CVE Details or the NIST NVD.
- **How to check:** use [W3Techs](https://w3techs.com) or Wappalyzer for the type, and `curl` for the version:

```bash
curl -I http://altoro.testfire.net/
```

- **Mitigation:** keep the server, frameworks and plugins updated.

## Database

*Not written yet in my notes.*

## robots.txt

- **What it is:** a file that tells search engines which paths to skip. It may reveal private paths.
- **Why it matters:** a listed admin address gives an attacker a place to start.
- **How to check:** open `http://<domain>/robots.txt`.
- **Mitigation:**
  1. Do not list sensitive paths.
  2. Protect every listed page and API with authentication and authorization.
  3. Limit request rates to slow down brute force.
  4. Review the file regularly.

## XML files

- **What they are:** files that store settings, exchange data between systems, or list a site's pages.
- **Why they matter:**
  1. A badly configured XML parser may read local files or run code.
  2. They may contain passwords or API keys.
  3. Very large or recursive XML can cause a denial of service.
- **How to check:** open `http://<domain>/<file>` and try `sitemap.xml`, `feed.xml`, `config.xml`, `web.config` and `data.xml`.
- **Mitigation:**
  1. Never expose files such as `web.config` or `app.config`.
  2. Validate incoming XML.
  3. Do not store secrets in plain text.

## Network scan

Find web servers on your own lab network and identify their versions:

```bash
nmap -sV 192.168.1.0/24 -p 80
```

## Useful references

- Cyber Secured India
- [OWASP](https://owasp.org)

---

Previous: [Tools and reminders](../nothing-much/24-tools-and-reminders.md) | Next: [2. Finding hidden content](02-finding-hidden-content.md)
