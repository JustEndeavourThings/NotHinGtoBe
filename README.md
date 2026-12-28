# NotHinGtoBe

My web application and API security notes, organized so that both beginners and testers can use them. Every page starts with a one-line explanation in plain words.

> For learning and authorized testing only. Test systems you own or have written permission to test.

## Where to start

| If you are | Start here |
|---|---|
| New to security | [OWASP Top 10 at a glance](nothing-much/01-owasp-top-10.md), then [Basics and key terms](owasp/00-basics.md) |
| Learning a vulnerability | [OWASP](owasp/README.md) |
| Testing a website | [Black box testing](black-box-testing/README.md) |
| Looking for a payload | [SQLMap and SQL injection](nothing-much/17-sqlmap-and-sqli.md) or [Payloads and test cases](black-box-testing/06-payloads-and-test-cases.md) |

## Web page version

The same notes are in one searchable page, `index.html`. On GitHub it opens as code, so download the repository (**Code > Download ZIP**), unzip it and open `index.html` in your browser. It works offline.

## Folders

```text
NotHinGtoBe/
├── index.html           the web page
├── owasp/               main web risks
├── nothing-much/        deeper topics, labs and commands
└── black-box-testing/   checklist for testing from outside
```

## All topics

### OWASP

The main web security risks: what each one is, how it is tested and how to fix it.

| Topic | In plain words |
|---|---|
| [Basics and key terms](owasp/00-basics.md) | The short words and ideas used across these notes. |
| [1. Broken access control](owasp/01-broken-access-control.md) | A user can see or do something that should be off limits to them. |
| [2. Cryptographic failures](owasp/02-cryptographic-failures.md) | Sensitive data is not protected properly, so someone else can read or change it. |
| [How cryptography achieves security](owasp/02a-how-cryptography-works.md) | A beginner's guide to keys, hashes and digital signatures. |
| [3a. Directory traversal](owasp/03a-directory-traversal.md) | A changed file path makes the server hand over files it should keep private. |
| [3b. SQL injection](owasp/03b-sql-injection.md) | Text typed into a page changes the question the site asks its database. |
| [3c. HTML injection](owasp/03c-html-injection.md) | An attacker adds their own content to someone else's web page. |
| [3d. OS command injection](owasp/03d-os-command-injection.md) | Input from a web page is run as a command on the server. |
| [3e. XML injection and XXE](owasp/03e-xml-injection-xxe.md) | A crafted XML message makes the server read files or contact other systems. |
| [3f. XPath injection](owasp/03f-xpath-injection.md) | Like SQL injection, but against data stored in XML. |
| [3g. LDAP injection](owasp/03g-ldap-injection.md) | Input changes a search in the company's user directory. |
| [4. Insecure design](owasp/04-insecure-design.md) | The weakness is in the plan itself, not in a coding mistake. |
| [5. Security misconfiguration](owasp/05-security-misconfiguration.md) | The software is fine, but it was set up in an unsafe way. |
| [6. Vulnerable and outdated components](owasp/06-outdated-components.md) | An old library or plugin with a known hole puts the whole site at risk. |
| [7. Identification and authentication failures](owasp/07-authentication-failures.md) | The site cannot reliably tell who is really logging in. |
| [8. Software and data integrity failures](owasp/08-integrity-failures.md) | The system trusts code or data without checking that nobody changed it. |
| [9. Security logging and monitoring failures](owasp/09-logging-and-monitoring.md) | An attack happens and nobody notices. |
| [10. Server-side request forgery (SSRF)](owasp/10-ssrf.md) | An attacker makes the server visit addresses on their behalf. |
| [11. Cross-site scripting (XSS)](owasp/11-cross-site-scripting.md) | An attacker's script runs inside a website that the victim trusts. |
| [12. DOM-based XSS](owasp/12-dom-based-xss.md) | The page's own JavaScript handles input unsafely. |
| [Content Security Policy (CSP)](owasp/12a-content-security-policy.md) | A browser rule list that limits what a page may load. |
| [Dangling markup injection](owasp/12b-dangling-markup.md) | An unfinished HTML tag swallows part of the page and sends it away. |
| [13. Cross-site request forgery (CSRF)](owasp/13-csrf.md) | Another website makes your browser do something on a site where you are logged in. |
| [14. Buffer overflow](owasp/14-buffer-overflow.md) | A program receives more data than it has room for. |
| [15. Clickjacking](owasp/15-clickjacking.md) | You think you are clicking one thing, but you are clicking something hidden. |
| [16. Cross-origin resource sharing (CORS)](owasp/16-cors.md) | Rules that decide which other websites may read a site's data. |
| [API basics](owasp/17-api-basics.md) | How applications talk to each other. |

### Nothing Much

Deeper topics, lab notes, and command and payload references.

| Topic | In plain words |
|---|---|
| [OWASP Top 10 at a glance](nothing-much/01-owasp-top-10.md) | The ten most important web risks in one table. |
| [File upload vulnerabilities](nothing-much/02-file-upload.md) | A harmful file is accepted as if it were a normal one. |
| [SSRF labs](nothing-much/03-ssrf.md) | Making a server send requests for you. |
| [Authentication vulnerabilities](nothing-much/04-authentication.md) | Weak spots in passwords, two-factor codes, password resets and social login. |
| [Business logic vulnerabilities](nothing-much/05-business-logic.md) | Every step works as built, but the rules can be abused. |
| [Prototype pollution](nothing-much/06-prototype-pollution.md) | One changed template affects every object in a JavaScript program. |
| [Information disclosure](nothing-much/07-information-disclosure.md) | The site gives away details it should keep private. |
| [Race conditions](nothing-much/08-race-conditions.md) | Two requests arrive together and the system loses count. |
| [Host header injection](nothing-much/09-host-header.md) | The site believes a false name for itself. |
| [HTTP request smuggling](nothing-much/10-request-smuggling.md) | Two servers disagree about where one request ends and the next begins. |
| [WebSocket vulnerabilities](nothing-much/11-websockets.md) | Problems in live, two-way connections such as chat. |
| [Server-side template injection (SSTI)](nothing-much/12-ssti.md) | Input becomes part of the page's blueprint and runs on the server. |
| [JWT attacks](nothing-much/13-jwt.md) | Forged digital passes that a careless server accepts. |
| [Insecure deserialization](nothing-much/14-insecure-deserialization.md) | Rebuilding an object from untrusted data can run hidden code. |
| [Web cache poisoning](nothing-much/15-web-cache-poisoning.md) | A harmful page is saved and then served to everyone. |
| [Web cache deception](nothing-much/16-web-cache-deception.md) | Your private page is stored where others can read it. |
| [SQLMap and SQL injection commands](nothing-much/17-sqlmap-and-sqli.md) | A command and payload reference for SQL injection. |
| [NoSQL injection](nothing-much/18-nosql-injection.md) | SQL injection's cousin for databases such as MongoDB. |
| [CRLF injection](nothing-much/19-crlf-injection.md) | Hidden line breaks add extra lines to a server's reply. |
| [Directory listing](nothing-much/20-directory-listing.md) | The server shows a list of all files in a folder. |
| [File inclusion (LFI and RFI)](nothing-much/21-file-inclusion.md) | The site loads a file chosen by the attacker. |
| [DDL hijacking](nothing-much/22-ddl-hijacking.md) | Changing the database's structure instead of reading its data. |
| [API testing](nothing-much/23-api-testing.md) | How to check the doors that apps use to talk to each other. |
| [Tools and reminders](nothing-much/24-tools-and-reminders.md) | Small commands and things to look up later. |

### Black box testing

A practical checklist for testing a website from the outside.

| Topic | In plain words |
|---|---|
| [1. Information gathering](black-box-testing/01-information-gathering.md) | Learn what the site is built with before testing it. |
| [2. Finding hidden content](black-box-testing/02-finding-hidden-content.md) | Look for pages and files that are not linked anywhere. |
| [3. Basic checks](black-box-testing/03-basic-checks.md) | Plain-text traffic, error messages, SQL injection and XSS. |
| [4. Login and logic checklist](black-box-testing/04-login-and-logic-checklist.md) | Checks to do on every login and every important action. |
| [5. Common findings and severity](black-box-testing/05-common-findings.md) | What each finding means, how serious it is and how to fix it. |
| [6. Payloads and test cases](black-box-testing/06-payloads-and-test-cases.md) | Ready-to-use tests for uploads, XXE, CSRF and SSRF. |
| [7. Practice: Google Gruyere](black-box-testing/07-google-gruyere.md) | Exercises on Google's deliberately vulnerable website. |

## Sources

These are personal study notes. Many labs come from the [PortSwigger Web Security Academy](https://portswigger.net/web-security), and other material from [OWASP](https://owasp.org), [TryHackMe](https://tryhackme.com) and [Google Gruyere](https://google-gruyere.appspot.com/). Visit them for the original lessons and labs.

Text in *italics* marks topics that are not finished yet.
