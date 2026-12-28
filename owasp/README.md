[Home](../README.md)

# OWASP

The main web security risks: what each one is, how it is tested and how to fix it.

| Topic | In plain words |
|---|---|
| [Basics and key terms](./00-basics.md) | The short words and ideas used across these notes. |
| [1. Broken access control](./01-broken-access-control.md) | A user can see or do something that should be off limits to them. |
| [2. Cryptographic failures](./02-cryptographic-failures.md) | Sensitive data is not protected properly, so someone else can read or change it. |
| [How cryptography achieves security](./02a-how-cryptography-works.md) | A beginner's guide to keys, hashes and digital signatures. |
| [3a. Directory traversal](./03a-directory-traversal.md) | A changed file path makes the server hand over files it should keep private. |
| [3b. SQL injection](./03b-sql-injection.md) | Text typed into a page changes the question the site asks its database. |
| [3c. HTML injection](./03c-html-injection.md) | An attacker adds their own content to someone else's web page. |
| [3d. OS command injection](./03d-os-command-injection.md) | Input from a web page is run as a command on the server. |
| [3e. XML injection and XXE](./03e-xml-injection-xxe.md) | A crafted XML message makes the server read files or contact other systems. |
| [3f. XPath injection](./03f-xpath-injection.md) | Like SQL injection, but against data stored in XML. |
| [3g. LDAP injection](./03g-ldap-injection.md) | Input changes a search in the company's user directory. |
| [4. Insecure design](./04-insecure-design.md) | The weakness is in the plan itself, not in a coding mistake. |
| [5. Security misconfiguration](./05-security-misconfiguration.md) | The software is fine, but it was set up in an unsafe way. |
| [6. Vulnerable and outdated components](./06-outdated-components.md) | An old library or plugin with a known hole puts the whole site at risk. |
| [7. Identification and authentication failures](./07-authentication-failures.md) | The site cannot reliably tell who is really logging in. |
| [8. Software and data integrity failures](./08-integrity-failures.md) | The system trusts code or data without checking that nobody changed it. |
| [9. Security logging and monitoring failures](./09-logging-and-monitoring.md) | An attack happens and nobody notices. |
| [10. Server-side request forgery (SSRF)](./10-ssrf.md) | An attacker makes the server visit addresses on their behalf. |
| [11. Cross-site scripting (XSS)](./11-cross-site-scripting.md) | An attacker's script runs inside a website that the victim trusts. |
| [12. DOM-based XSS](./12-dom-based-xss.md) | The page's own JavaScript handles input unsafely. |
| [Content Security Policy (CSP)](./12a-content-security-policy.md) | A browser rule list that limits what a page may load. |
| [Dangling markup injection](./12b-dangling-markup.md) | An unfinished HTML tag swallows part of the page and sends it away. |
| [13. Cross-site request forgery (CSRF)](./13-csrf.md) | Another website makes your browser do something on a site where you are logged in. |
| [14. Buffer overflow](./14-buffer-overflow.md) | A program receives more data than it has room for. |
| [15. Clickjacking](./15-clickjacking.md) | You think you are clicking one thing, but you are clicking something hidden. |
| [16. Cross-origin resource sharing (CORS)](./16-cors.md) | Rules that decide which other websites may read a site's data. |
| [API basics](./17-api-basics.md) | How applications talk to each other. |
