[Home](../README.md)

# All topics

Choose a topic from the tables below. Each page explains the weakness, its impact and its fix.

### Start here

The basics and the ten main risks.

| Topic | What it means | Labs |
|---|---|---|
| [OWASP Top 10 at a glance](./01-owasp-top-10.md) | The ten most important web risks in one table. | – |
| [Basics and key terms](./02-basics.md) | The short words and ideas used across these notes. | – |

### Access and login

Who you are and what you may do.

| Topic | What it means | Labs |
|---|---|---|
| [Broken access control](./03-broken-access-control.md) | A user can see or do something that should be off limits to them. | 13 |
| [Authentication vulnerabilities](./04-authentication.md) | Weak spots in passwords, two-factor codes, password resets and social login. | 19 |
| [JWT attacks](./05-jwt.md) | Forged digital passes that a careless server accepts. | 8 |
| [Business logic vulnerabilities](./06-business-logic.md) | Every step works as built, but the rules can be abused. | 12 |
| [Race conditions](./07-race-conditions.md) | Two requests arrive together and the system loses count. | 1 |

### Injection

Input that is treated as a command or as code.

| Topic | What it means | Labs |
|---|---|---|
| [SQL injection](./08-sql-injection.md) | Text typed into a page changes the question the site asks its database. | 13 |
| [SQLMap and SQL injection commands](./09-sqlmap-and-sqli.md) | A command and payload reference for SQL injection. | – |
| [NoSQL injection](./10-nosql-injection.md) | SQL injection's cousin for databases such as MongoDB. | 3 |
| [OS command injection](./11-os-command-injection.md) | Input from a web page is run as a command on the server. | 5 |
| [XML injection and XXE](./12-xml-injection-xxe.md) | A crafted XML message makes the server read files or contact other systems. | 9 |
| [XPath injection](./13-xpath-injection.md) | Like SQL injection, but against data stored in XML. | – |
| [LDAP injection](./14-ldap-injection.md) | Input changes a search in the company's user directory. | – |
| [HTML injection](./15-html-injection.md) | An attacker adds their own content to someone else's web page. | – |
| [Server-side template injection (SSTI)](./16-ssti.md) | Input becomes part of the page's blueprint and runs on the server. | 7 |
| [CRLF injection](./17-crlf-injection.md) | Hidden line breaks add extra lines to a server's reply. | – |
| [DDL hijacking](./18-ddl-hijacking.md) | Changing the database's structure instead of reading its data. | – |

### Browser attacks

Attacks that run in or through the victim's browser.

| Topic | What it means | Labs |
|---|---|---|
| [Cross-site scripting (XSS)](./19-cross-site-scripting.md) | An attacker's script runs inside a website that the victim trusts. | 19 |
| [DOM-based XSS](./20-dom-based-xss.md) | The page's own JavaScript handles input unsafely. | 11 |
| [Content Security Policy (CSP)](./21-content-security-policy.md) | A browser rule list that limits what a page may load. | 1 |
| [Dangling markup injection](./22-dangling-markup.md) | An unfinished HTML tag swallows part of the page and sends it away. | 1 |
| [Cross-site request forgery (CSRF)](./23-csrf.md) | Another website makes your browser do something on a site where you are logged in. | 12 |
| [Clickjacking](./24-clickjacking.md) | You think you are clicking one thing, but you are clicking something hidden. | 5 |
| [Cross-origin resource sharing (CORS)](./25-cors.md) | Rules that decide which other websites may read a site's data. | 3 |
| [Prototype pollution](./26-prototype-pollution.md) | One changed template affects every object in a JavaScript program. | 9 |
| [WebSocket vulnerabilities](./27-websockets.md) | Problems in live, two-way connections such as chat. | 3 |

### Files and server

Attacks on files, memory and internal systems.

| Topic | What it means | Labs |
|---|---|---|
| [Directory traversal](./28-directory-traversal.md) | A changed file path makes the server hand over files it should keep private. | 6 |
| [File inclusion (LFI and RFI)](./29-file-inclusion.md) | The site loads a file chosen by the attacker. | – |
| [File upload vulnerabilities](./30-file-upload.md) | A harmful file is accepted as if it were a normal one. | 7 |
| [Directory listing](./31-directory-listing.md) | The server shows a list of all files in a folder. | – |
| [Server-side request forgery (SSRF)](./32-ssrf.md) | An attacker makes the server visit addresses on their behalf. | 7 |
| [Insecure deserialization](./33-insecure-deserialization.md) | Rebuilding an object from untrusted data can run hidden code. | 6 |
| [Buffer overflow](./34-buffer-overflow.md) | A program receives more data than it has room for. | – |

### HTTP and caching

Tricks with requests, headers and stored copies.

| Topic | What it means | Labs |
|---|---|---|
| [Host header injection](./35-host-header.md) | The site believes a false name for itself. | 7 |
| [HTTP request smuggling](./36-request-smuggling.md) | Two servers disagree about where one request ends and the next begins. | 12 |
| [Web cache poisoning](./37-web-cache-poisoning.md) | A harmful page is saved and then served to everyone. | 3 |
| [Web cache deception](./38-web-cache-deception.md) | Your private page is stored where others can read it. | 4 |

### Design, setup and data protection

Weaknesses in planning, settings and operations.

| Topic | What it means | Labs |
|---|---|---|
| [Cryptographic failures](./39-cryptographic-failures.md) | Sensitive data is not protected properly, so someone else can read or change it. | – |
| [How cryptography achieves security](./40-how-cryptography-works.md) | A beginner's guide to keys, hashes and digital signatures. | – |
| [Insecure design](./41-insecure-design.md) | The weakness is in the plan itself, not in a coding mistake. | – |
| [Security misconfiguration](./42-security-misconfiguration.md) | The software is fine, but it was set up in an unsafe way. | – |
| [Vulnerable and outdated components](./43-outdated-components.md) | An old library or plugin with a known hole puts the whole site at risk. | – |
| [Software and data integrity failures](./44-integrity-failures.md) | The system trusts code or data without checking that nobody changed it. | – |
| [Security logging and monitoring failures](./45-logging-and-monitoring.md) | An attack happens and nobody notices. | – |
| [Information disclosure](./46-information-disclosure.md) | The site gives away details it should keep private. | 5 |

### APIs and tools

Testing APIs, and small commands to remember.

| Topic | What it means | Labs |
|---|---|---|
| [APIs: basics and testing](./47-apis.md) | How applications talk to each other, and how to check those doors are locked. | 3 |
| [Tools and reminders](./48-tools-and-reminders.md) | Small commands and things to look up later. | – |
