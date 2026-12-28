# NotHinGtoBe

Hi, and welcome! These are my notes on how websites and APIs get broken into, and how to stop it.

You don't need to be a hacker to read them. Every page starts with a simple story and a one-line explanation. If you are here for the practical part, there are **214 labs**, each one explained step by step.

> For learning and authorized testing only. Test systems you own or have written permission to test.

## Where should you start?

| If you are thinking... | Go here |
|---|---|
| "I'm completely new to this." | [OWASP Top 10 at a glance](web-security/01-owasp-top-10.md), then [Basics and key terms](web-security/02-basics.md) |
| "I want to do my first lab." | [Broken access control](web-security/03-broken-access-control.md). It's friendly, and you'll be an admin in minutes |
| "I want to understand one weakness." | Pick it from [All topics](#all-topics) below |
| "I just need a command." | [SQLMap and SQL injection commands](web-security/09-sqlmap-and-sqli.md) |

## How each page works

1. **In plain words:** the idea in one sentence.
2. **What it is:** a proper explanation, with examples.
3. **Impact:** what could go wrong, and why anyone should care.
4. **Labs:** each with a **Goal** (what you want), a **Method** (why it works) and **Steps** (what to do).
5. **Mitigation:** how to fix it.

In the labs, replace words in capitals with your own values:

| You see | Use |
|---|---|
| `YOUR-LAB-ID` | The address of your own lab |
| `YOUR-EXPLOIT-SERVER` | Your lab's exploit server |
| `YOUR-COLLABORATOR` | Your Burp Collaborator address (Burp Professional) |

Labs that were not in my original notes are marked in *italics*. Their steps have not been run again, so check them as you go.

## Prefer a web page?

Everything is also in one searchable page, `index.html`. GitHub shows it as code, so download the repository (**Code > Download ZIP**), unzip it and open `index.html` in your browser. It works offline.

## All topics

### Start here

The basics and the ten main risks.

| Topic | In plain words | Labs |
|---|---|---|
| [OWASP Top 10 at a glance](web-security/01-owasp-top-10.md) | The ten most important web risks in one table. | – |
| [Basics and key terms](web-security/02-basics.md) | The short words and ideas used across these notes. | – |

### Access and login

Who you are and what you may do.

| Topic | In plain words | Labs |
|---|---|---|
| [Broken access control](web-security/03-broken-access-control.md) | A user can see or do something that should be off limits to them. | 13 |
| [Authentication vulnerabilities](web-security/04-authentication.md) | Weak spots in passwords, two-factor codes, password resets and social login. | 19 |
| [JWT attacks](web-security/05-jwt.md) | Forged digital passes that a careless server accepts. | 8 |
| [Business logic vulnerabilities](web-security/06-business-logic.md) | Every step works as built, but the rules can be abused. | 12 |
| [Race conditions](web-security/07-race-conditions.md) | Two requests arrive together and the system loses count. | 1 |

### Injection

Input that is treated as a command or as code.

| Topic | In plain words | Labs |
|---|---|---|
| [SQL injection](web-security/08-sql-injection.md) | Text typed into a page changes the question the site asks its database. | 13 |
| [SQLMap and SQL injection commands](web-security/09-sqlmap-and-sqli.md) | A command and payload reference for SQL injection. | – |
| [NoSQL injection](web-security/10-nosql-injection.md) | SQL injection's cousin for databases such as MongoDB. | 3 |
| [OS command injection](web-security/11-os-command-injection.md) | Input from a web page is run as a command on the server. | 5 |
| [XML injection and XXE](web-security/12-xml-injection-xxe.md) | A crafted XML message makes the server read files or contact other systems. | 9 |
| [XPath injection](web-security/13-xpath-injection.md) | Like SQL injection, but against data stored in XML. | – |
| [LDAP injection](web-security/14-ldap-injection.md) | Input changes a search in the company's user directory. | – |
| [HTML injection](web-security/15-html-injection.md) | An attacker adds their own content to someone else's web page. | – |
| [Server-side template injection (SSTI)](web-security/16-ssti.md) | Input becomes part of the page's blueprint and runs on the server. | 7 |
| [CRLF injection](web-security/17-crlf-injection.md) | Hidden line breaks add extra lines to a server's reply. | – |
| [DDL hijacking](web-security/18-ddl-hijacking.md) | Changing the database's structure instead of reading its data. | – |

### Browser attacks

Attacks that run in or through the victim's browser.

| Topic | In plain words | Labs |
|---|---|---|
| [Cross-site scripting (XSS)](web-security/19-cross-site-scripting.md) | An attacker's script runs inside a website that the victim trusts. | 19 |
| [DOM-based XSS](web-security/20-dom-based-xss.md) | The page's own JavaScript handles input unsafely. | 11 |
| [Content Security Policy (CSP)](web-security/21-content-security-policy.md) | A browser rule list that limits what a page may load. | 1 |
| [Dangling markup injection](web-security/22-dangling-markup.md) | An unfinished HTML tag swallows part of the page and sends it away. | 1 |
| [Cross-site request forgery (CSRF)](web-security/23-csrf.md) | Another website makes your browser do something on a site where you are logged in. | 12 |
| [Clickjacking](web-security/24-clickjacking.md) | You think you are clicking one thing, but you are clicking something hidden. | 5 |
| [Cross-origin resource sharing (CORS)](web-security/25-cors.md) | Rules that decide which other websites may read a site's data. | 3 |
| [Prototype pollution](web-security/26-prototype-pollution.md) | One changed template affects every object in a JavaScript program. | 9 |
| [WebSocket vulnerabilities](web-security/27-websockets.md) | Problems in live, two-way connections such as chat. | 3 |

### Files and server

Attacks on files, memory and internal systems.

| Topic | In plain words | Labs |
|---|---|---|
| [Directory traversal](web-security/28-directory-traversal.md) | A changed file path makes the server hand over files it should keep private. | 6 |
| [File inclusion (LFI and RFI)](web-security/29-file-inclusion.md) | The site loads a file chosen by the attacker. | – |
| [File upload vulnerabilities](web-security/30-file-upload.md) | A harmful file is accepted as if it were a normal one. | 7 |
| [Directory listing](web-security/31-directory-listing.md) | The server shows a list of all files in a folder. | – |
| [Server-side request forgery (SSRF)](web-security/32-ssrf.md) | An attacker makes the server visit addresses on their behalf. | 7 |
| [Insecure deserialization](web-security/33-insecure-deserialization.md) | Rebuilding an object from untrusted data can run hidden code. | 6 |
| [Buffer overflow](web-security/34-buffer-overflow.md) | A program receives more data than it has room for. | – |

### HTTP and caching

Tricks with requests, headers and stored copies.

| Topic | In plain words | Labs |
|---|---|---|
| [Host header injection](web-security/35-host-header.md) | The site believes a false name for itself. | 7 |
| [HTTP request smuggling](web-security/36-request-smuggling.md) | Two servers disagree about where one request ends and the next begins. | 12 |
| [Web cache poisoning](web-security/37-web-cache-poisoning.md) | A harmful page is saved and then served to everyone. | 3 |
| [Web cache deception](web-security/38-web-cache-deception.md) | Your private page is stored where others can read it. | 4 |

### Design, setup and data protection

Weaknesses in planning, settings and operations.

| Topic | In plain words | Labs |
|---|---|---|
| [Cryptographic failures](web-security/39-cryptographic-failures.md) | Sensitive data is not protected properly, so someone else can read or change it. | – |
| [How cryptography achieves security](web-security/40-how-cryptography-works.md) | A beginner's guide to keys, hashes and digital signatures. | – |
| [Insecure design](web-security/41-insecure-design.md) | The weakness is in the plan itself, not in a coding mistake. | – |
| [Security misconfiguration](web-security/42-security-misconfiguration.md) | The software is fine, but it was set up in an unsafe way. | – |
| [Vulnerable and outdated components](web-security/43-outdated-components.md) | An old library or plugin with a known hole puts the whole site at risk. | – |
| [Software and data integrity failures](web-security/44-integrity-failures.md) | The system trusts code or data without checking that nobody changed it. | – |
| [Security logging and monitoring failures](web-security/45-logging-and-monitoring.md) | An attack happens and nobody notices. | – |
| [Information disclosure](web-security/46-information-disclosure.md) | The site gives away details it should keep private. | 5 |

### APIs and tools

Testing APIs, and small commands to remember.

| Topic | In plain words | Labs |
|---|---|---|
| [APIs: basics and testing](web-security/47-apis.md) | How applications talk to each other, and how to check those doors are locked. | 3 |
| [Tools and reminders](web-security/48-tools-and-reminders.md) | Small commands and things to look up later. | – |

## Thank you to

Most labs come from the [PortSwigger Web Security Academy](https://portswigger.net/web-security), which is free and excellent. Other material comes from [OWASP](https://owasp.org) and [TryHackMe](https://tryhackme.com). Visit them for the original lessons.

Happy (legal) hacking!
