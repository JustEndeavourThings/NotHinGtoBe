[Home](../README.md)

# Web security

Vulnerabilities by category. Each page covers the impact, test procedure and remediation. To search by severity, CWE or OWASP category, see the [vulnerability index](../vulnerability-index.md).

### Start here

The OWASP Top 10 and core security concepts.

| Topic | Summary |
|---|---|
| [OWASP Top 10 at a glance](./01-owasp-top-10.md) | The ten most critical web application security risks, with their meaning. |
| [Basics and key terms](./02-basics.md) | Core security terms and concepts used throughout these notes. |

### Access and login

Authentication, authorization and workflow weaknesses.

| Topic | Summary | Typical severity | Labs |
|---|---|---|---|
| [Broken access control](./03-broken-access-control.md) | Missing or incorrect authorization checks allow users to reach data or functions beyond their permissions. | Medium to Critical | 13 |
| [Authentication vulnerabilities](./04-authentication.md) | Weaknesses in login, multi-factor authentication, password reset or OAuth allow account compromise. | Medium to Critical | 19 |
| [JWT attacks](./05-jwt.md) | Incorrect validation of JSON Web Tokens allows an attacker to forge identities or roles. | High to Critical | 8 |
| [Business logic vulnerabilities](./06-business-logic.md) | Legitimate functions can be used in an unintended order or with unintended values. | Medium to High | 12 |
| [Race conditions](./07-race-conditions.md) | Parallel requests act on the same data before a check or update is complete. | Medium to High | 1 |

### Injection

Untrusted input interpreted as commands, queries or code.

| Topic | Summary | Typical severity | Labs |
|---|---|---|---|
| [SQL injection](./08-sql-injection.md) | User input alters the SQL queries that an application sends to its database. | High to Critical | 13 |
| [SQLMap and SQL injection commands](./09-sqlmap-and-sqli.md) | Command and payload reference for detecting and exploiting SQL injection. | High to Critical | – |
| [NoSQL injection](./10-nosql-injection.md) | User input alters the syntax or operators of a NoSQL database query. | High to Critical | 3 |
| [OS command injection](./11-os-command-injection.md) | User input is passed to an operating system command and executed on the server. | Critical | 5 |
| [XML injection and XXE](./12-xml-injection-xxe.md) | An XML parser processes external entities supplied by the attacker. | High to Critical | 9 |
| [XPath injection](./13-xpath-injection.md) | User input alters an XPath query that searches XML data. | High | – |
| [LDAP injection](./14-ldap-injection.md) | User input alters an LDAP search filter. | High | – |
| [HTML injection](./15-html-injection.md) | User input is rendered as HTML, which allows content to be added to the page. | Low to Medium | – |
| [Server-side template injection (SSTI)](./16-ssti.md) | User input is embedded in a server-side template and evaluated by the template engine. | High to Critical | 7 |
| [CRLF injection](./17-crlf-injection.md) | Line break characters in user input add headers or content to an HTTP response. | Medium | – |
| [DDL hijacking](./18-ddl-hijacking.md) | Misuse of Data Definition Language statements changes the structure or logic of a database. | High | – |

### Browser attacks

Client-side attacks against application users.

| Topic | Summary | Typical severity | Labs |
|---|---|---|---|
| [Cross-site scripting (XSS)](./19-cross-site-scripting.md) | Attacker-controlled JavaScript runs in a victim's browser within the application's origin. | Medium to High | 19 |
| [DOM-based XSS](./20-dom-based-xss.md) | Client-side JavaScript passes untrusted input to an unsafe function. | Medium to High | 11 |
| [Content Security Policy (CSP)](./21-content-security-policy.md) | A response header that restricts the resources a page can load and execute. | Low to Medium | 1 |
| [Dangling markup injection](./22-dangling-markup.md) | An unclosed HTML element captures page content and sends it to an external server. | Medium | 1 |
| [Cross-site request forgery (CSRF)](./23-csrf.md) | A malicious site causes an authenticated user's browser to submit an unwanted request. | Medium to High | 12 |
| [Clickjacking](./24-clickjacking.md) | A transparent frame causes a user to select a control on another site without realizing it. | Low to Medium | 5 |
| [Cross-origin resource sharing (CORS)](./25-cors.md) | A permissive cross-origin policy allows other sites to read authenticated responses. | Medium to High | 3 |
| [Prototype pollution](./26-prototype-pollution.md) | Attacker-controlled properties added to a JavaScript prototype affect other objects. | Medium to Critical | 9 |
| [WebSocket vulnerabilities](./27-websockets.md) | Input validation or handshake weaknesses in WebSocket communication. | Medium to High | 3 |

### Files and server

Attacks on files, memory, objects and internal systems.

| Topic | Summary | Typical severity | Labs |
|---|---|---|---|
| [Directory traversal](./28-directory-traversal.md) | Manipulated file paths give access to files outside the intended folder. | High | 6 |
| [File inclusion (LFI and RFI)](./29-file-inclusion.md) | The application includes a local or remote file chosen by the attacker. | High to Critical | – |
| [File upload vulnerabilities](./30-file-upload.md) | Insufficient validation allows dangerous files to be uploaded. | High to Critical | 7 |
| [Directory listing](./31-directory-listing.md) | The web server displays the contents of folders without an index file. | Low to Medium | – |
| [Server-side request forgery (SSRF)](./32-ssrf.md) | The server is made to send requests to destinations chosen by the attacker. | High to Critical | 7 |
| [Insecure deserialization](./33-insecure-deserialization.md) | Untrusted data is converted into objects, which can change application logic or execute code. | High to Critical | 6 |
| [Buffer overflow](./34-buffer-overflow.md) | A program writes more data to a buffer than it can hold and overwrites adjacent memory. | High to Critical | – |

### HTTP and caching

Weaknesses in request handling, headers and caches.

| Topic | Summary | Typical severity | Labs |
|---|---|---|---|
| [Host header injection](./35-host-header.md) | The application trusts the `Host` header supplied by the client. | Medium to High | 7 |
| [HTTP request smuggling](./36-request-smuggling.md) | Front-end and back-end servers disagree on the boundaries of HTTP requests. | High to Critical | 12 |
| [Web cache poisoning](./37-web-cache-poisoning.md) | A harmful response is stored in a cache and served to other users. | Medium to High | 3 |
| [Web cache deception](./38-web-cache-deception.md) | A cache stores a private response at a URL that the attacker can read. | Medium to High | 4 |

### Design, setup and data protection

Weaknesses in architecture, configuration and operations.

| Topic | Summary | Typical severity | Labs |
|---|---|---|---|
| [Cryptographic failures](./39-cryptographic-failures.md) | Sensitive data is exposed because encryption is missing, weak or used incorrectly. | Medium to High | – |
| [How cryptography achieves security](./40-how-cryptography-works.md) | Background on encryption, hashing and digital signatures. | – | – |
| [Insecure design](./41-insecure-design.md) | Missing or ineffective security controls in the design of a system. | Medium to High | – |
| [Security misconfiguration](./42-security-misconfiguration.md) | Insecure settings in applications, servers, frameworks or cloud services. | Low to High | – |
| [Vulnerable and outdated components](./43-outdated-components.md) | Third-party components with known vulnerabilities or without vendor support. | Low to Critical | – |
| [Software and data integrity failures](./44-integrity-failures.md) | Code, updates or data are trusted without verifying their integrity. | High to Critical | – |
| [Security logging and monitoring failures](./45-logging-and-monitoring.md) | Insufficient logging, monitoring or alerting delays the detection of attacks. | Low to Medium | – |
| [Information disclosure](./46-information-disclosure.md) | The application reveals technical or sensitive information unintentionally. | Low to High | 5 |

### Reminders

Short command references.

| Topic | Summary |
|---|---|
| [Tools and reminders](./47-tools-and-reminders.md) | Short commands and reading references. |

Testing an API? See the [API security folder](../2.%20API%20Security/README.md).
