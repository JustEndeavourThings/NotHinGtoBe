# Hey, welcome in!

I'm glad you're here. These are my notes on how websites get broken into, and how to stop it. But let's not make this a lecture. Let's just talk.

**You:** *"I'm not a hacker. Is this for me?"*

Yes! Every page starts with a small story. If you've ever stayed in a hotel or ordered from a waiter, you'll be fine.

**You:** *"I already know the theory. Where's the fun part?"*

I've got **214 labs** for you. In each one I'll tell you your goal, show you the method and then walk through it with you, step by step.

**You:** *"Can I try this on any website?"*

Please don't. Use practice labs, your own systems, or systems where you have written permission. Deal?

## So, what brings you here today?

- **"I'm completely new."**<br>Lovely, start with [the ten biggest risks](web-security/01-owasp-top-10.md). Then learn [the words everyone uses](web-security/02-basics.md).
- **"I want to break something, legally."**<br>Go to [Broken access control](web-security/03-broken-access-control.md). You'll be an admin in a few minutes.
- **"I'm a developer. How do I protect my site?"**<br>Open any topic below and jump to **"Mitigation: how do we fix it?"**
- **"I only need a command."**<br>No small talk, I get it. [Here you go](web-security/09-sqlmap-and-sqli.md).
- **"I'm just looking around."**<br>Then come into [the notes folder](web-security/README.md). I'm waiting there too.

## What are you wondering about?

Here's what people usually ask me, and what I tell them. Follow the link when one sounds like you.

### Start here

New here? Sit down with me for ten minutes. We'll look at the map and learn the language.

- **"Where do I even begin?"**<br>The ten most important web risks in one table. **[OWASP Top 10 at a glance](web-security/01-owasp-top-10.md)**
- **"What do all these words mean?"**<br>The short words and ideas used across these notes. **[Basics and key terms](web-security/02-basics.md)**

### Access and login

Let's stand in front of the door first. Who gets in, and does anybody check?

- **"Can I open a page that isn't mine?"**<br>A user can see or do something that should be off limits to them. **[Broken access control](web-security/03-broken-access-control.md)** (13 labs)
- **"Can someone log in as me?"**<br>Weak spots in passwords, two-factor codes, password resets and social login. **[Authentication vulnerabilities](web-security/04-authentication.md)** (19 labs)
- **"What is that long eyJ... text in my requests?"**<br>Forged digital passes that a careless server accepts. **[JWT attacks](web-security/05-jwt.md)** (8 labs)
- **"Can I buy something for less than nothing?"**<br>Every step works as built, but the rules can be abused. **[Business logic vulnerabilities](web-security/06-business-logic.md)** (12 labs)
- **"What happens if I click twice, really fast?"**<br>Two requests arrive together and the system loses count. **[Race conditions](web-security/07-race-conditions.md)** (1 lab)

### Injection

This is where we say something odd to a website, and it does what we say.

- **"Can I ask the database my own questions?"**<br>Text typed into a page changes the question the site asks its database. **[SQL injection](web-security/08-sql-injection.md)** (13 labs)
- **"Can you just give me the commands?"**<br>A command and payload reference for SQL injection. **[SQLMap and SQL injection commands](web-security/09-sqlmap-and-sqli.md)**
- **"Is it safe if I don't use SQL?"**<br>SQL injection's cousin for databases such as MongoDB. **[NoSQL injection](web-security/10-nosql-injection.md)** (3 labs)
- **"Can a web page run commands on the server?"**<br>Input from a web page is run as a command on the server. **[OS command injection](web-security/11-os-command-injection.md)** (5 labs)
- **"Why would a file read other files?"**<br>A crafted XML message makes the server read files or contact other systems. **[XML injection and XXE](web-security/12-xml-injection-xxe.md)** (9 labs)
- **"What if the data lives in XML instead?"**<br>Like SQL injection, but against data stored in XML. **[XPath injection](web-security/13-xpath-injection.md)**
- **"Can I search the company's address book?"**<br>Input changes a search in the company's user directory. **[LDAP injection](web-security/14-ldap-injection.md)**
- **"Is it dangerous without any script?"**<br>An attacker adds their own content to someone else's web page. **[HTML injection](web-security/15-html-injection.md)**
- **"Why did the page answer 49?"**<br>Input becomes part of the page's blueprint and runs on the server. **[Server-side template injection (SSTI)](web-security/16-ssti.md)** (7 labs)
- **"What can a line break do?"**<br>Hidden line breaks add extra lines to a server's reply. **[CRLF injection](web-security/17-crlf-injection.md)**
- **"Can someone change the database itself?"**<br>Changing the database's structure instead of reading its data. **[DDL hijacking](web-security/18-ddl-hijacking.md)**

### Browser attacks

Now we leave the server alone. The victim's own browser does the work for us.

- **"Can my comment run in your browser?"**<br>An attacker's script runs inside a website that the victim trusts. **[Cross-site scripting (XSS)](web-security/19-cross-site-scripting.md)** (19 labs)
- **"What if the server never sees the attack?"**<br>The page's own JavaScript handles input unsafely. **[DOM-based XSS](web-security/20-dom-based-xss.md)** (11 labs)
- **"Can the browser say no for me?"**<br>A browser rule list that limits what a page may load. **[Content Security Policy (CSP)](web-security/21-content-security-policy.md)** (1 lab)
- **"Can an unfinished tag steal something?"**<br>An unfinished HTML tag swallows part of the page and sends it away. **[Dangling markup injection](web-security/22-dangling-markup.md)** (1 lab)
- **"Can another website act as me?"**<br>Another website makes your browser do something on a site where you are logged in. **[Cross-site request forgery (CSRF)](web-security/23-csrf.md)** (12 labs)
- **"Did I really click that?"**<br>You think you are clicking one thing, but you are clicking something hidden. **[Clickjacking](web-security/24-clickjacking.md)** (5 labs)
- **"Which websites can read my data?"**<br>Rules that decide which other websites may read a site's data. **[Cross-origin resource sharing (CORS)](web-security/25-cors.md)** (3 labs)
- **"How can one object change them all?"**<br>One changed template affects every object in a JavaScript program. **[Prototype pollution](web-security/26-prototype-pollution.md)** (9 labs)
- **"Is the live chat safe?"**<br>Problems in live, two-way connections such as chat. **[WebSocket vulnerabilities](web-security/27-websockets.md)** (3 labs)

### Files and server

Curious what's in the back room? So am I.

- **"Can I climb out of this folder?"**<br>A changed file path makes the server hand over files it should keep private. **[Directory traversal](web-security/28-directory-traversal.md)** (6 labs)
- **"Can I choose which file the page loads?"**<br>The site loads a file chosen by the attacker. **[File inclusion (LFI and RFI)](web-security/29-file-inclusion.md)**
- **"What if my photo isn't a photo?"**<br>A harmful file is accepted as if it were a normal one. **[File upload vulnerabilities](web-security/30-file-upload.md)** (7 labs)
- **"Why can I see all these files?"**<br>The server shows a list of all files in a folder. **[Directory listing](web-security/31-directory-listing.md)**
- **"Can I send the server on an errand?"**<br>An attacker makes the server visit addresses on their behalf. **[Server-side request forgery (SSRF)](web-security/32-ssrf.md)** (7 labs)
- **"What is hiding inside my cookie?"**<br>Rebuilding an object from untrusted data can run hidden code. **[Insecure deserialization](web-security/33-insecure-deserialization.md)** (6 labs)
- **"What happens when it doesn't fit?"**<br>A program receives more data than it has room for. **[Buffer overflow](web-security/34-buffer-overflow.md)**

### HTTP and caching

Take a deep breath. This is the advanced corner, and it's worth it.

- **"What if I give the site a false name?"**<br>The site believes a false name for itself. **[Host header injection](web-security/35-host-header.md)** (7 labs)
- **"Where does one request end?"**<br>Two servers disagree about where one request ends and the next begins. **[HTTP request smuggling](web-security/36-request-smuggling.md)** (12 labs)
- **"Can one bad answer reach everybody?"**<br>A harmful page is saved and then served to everyone. **[Web cache poisoning](web-security/37-web-cache-poisoning.md)** (3 labs)
- **"Can my private page end up in public?"**<br>Your private page is stored where others can read it. **[Web cache deception](web-security/38-web-cache-deception.md)** (4 labs)

### Design, setup and data protection

No hacking gloves needed. These are the mistakes people make before an attacker even arrives.

- **"Is my data really locked?"**<br>Sensitive data is not protected properly, so someone else can read or change it. **[Cryptographic failures](web-security/39-cryptographic-failures.md)**
- **"How does a secret stay secret?"**<br>A beginner's guide to keys, hashes and digital signatures. **[How cryptography achieves security](web-security/40-how-cryptography-works.md)**
- **"What if the plan was wrong from the start?"**<br>The weakness is in the plan itself, not in a coding mistake. **[Insecure design](web-security/41-insecure-design.md)**
- **"Did somebody forget to change the password?"**<br>The software is fine, but it was set up in an unsafe way. **[Security misconfiguration](web-security/42-security-misconfiguration.md)**
- **"How old is that library?"**<br>An old library or plugin with a known hole puts the whole site at risk. **[Vulnerable and outdated components](web-security/43-outdated-components.md)**
- **"Who touched this before me?"**<br>The system trusts code or data without checking that nobody changed it. **[Software and data integrity failures](web-security/44-integrity-failures.md)**
- **"Would we even notice an attack?"**<br>An attack happens and nobody notices. **[Security logging and monitoring failures](web-security/45-logging-and-monitoring.md)**
- **"What is this site telling me by accident?"**<br>The site gives away details it should keep private. **[Information disclosure](web-security/46-information-disclosure.md)** (5 labs)

### APIs and tools

One last stop: the kitchen behind every app, and my drawer of small tools.

- **"What is happening behind the app?"**<br>How applications talk to each other, and how to check those doors are locked. **[APIs: basics and testing](web-security/47-apis.md)** (3 labs)
- **"Where did I put that little command?"**<br>Small commands and things to look up later. **[Tools and reminders](web-security/48-tools-and-reminders.md)**

## Two small things before you start

**When you see capital letters in a lab, that's your part.** Swap them for your own values:

| When I write | You use |
|---|---|
| `YOUR-LAB-ID` | The address of your own lab |
| `YOUR-EXPLOIT-SERVER` | Your lab's exploit server |
| `YOUR-COLLABORATOR` | Your Burp Collaborator address (Burp Professional) |

**When a lab has a note in *italics*, be a little careful.** It wasn't in my original notes, and I haven't run those steps again. Check them as you go.

## Would you rather read this as a web page?

I made one for you, with search. GitHub only shows its code, so choose **Code > Download ZIP**, unzip it and open `index.html` in your browser. It even works without internet.

## I had good teachers

Most of the labs come from the [PortSwigger Web Security Academy](https://portswigger.net/web-security). It's free and excellent, so go and say hello. I also learned from [OWASP](https://owasp.org) and [TryHackMe](https://tryhackme.com).

That's enough from me. Which question did you pick?
