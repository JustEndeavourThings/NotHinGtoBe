# NotHinGtoBe

A structured reference for web, API and mobile application penetration testing. Each topic explains the vulnerability, its impact, how to test for it and how to fix it, in clear and simple English.

## Contents

| Area | Pages | Practice |
|---|---|---|
| [Web security](web-security/README.md) | 47 | 211 labs |
| [API security](api-security/README.md) | 14 | 3 labs, 12 tools |
| [Android pentesting](android-pentesting/README.md) | 25 | 76 tests |
| [iOS pentesting](ios-pentesting/README.md) | 16 | 40 tests |

> For learning and authorized testing only. Test systems you own or have written permission to test.

## About the author

**Zeeshan Siddique** | Penetration Tester, Vulnerability Assessment and Penetration Testing (VAPT)

I assess the security of web, API, mobile and desktop applications. My work covers finding vulnerabilities, confirming their real impact, and giving development teams clear steps to fix them.

| Area | Experience and tools |
|---|---|
| **Web and API security** | OWASP Top 10 and OWASP API Security Top 10, manual testing with Burp Suite, SQLMap |
| **Mobile security** | Android and iOS static and dynamic analysis with Frida, objection, jadx, apktool and MobSF |
| **Desktop and developer tools** | Thick client applications and VS Code extensions |
| **Current study** | Active Directory, Windows privilege escalation and cloud security |

### Professional development

| Stage | Focus | Training and practice |
|---|---|---|
| 1 | Systems and networking | NDG Linux Essentials, CCNA |
| 2 | Security operations | CyberOps Associate |
| 3 | Web application security | PortSwigger Web Security Academy, TryHackMe |
| 4 | API security | OWASP API Security Top 10, API labs and a capture the flag (CTF) challenge |
| 5 | Mobile application security | InsecureShop, AndroGoat, DVIA-v2 |
| 6 | Network and Active Directory security | CPTS study topics |
| 7 | Cloud security | Multi-Cloud Red Team Analyst (MCRTA) study |

### Working principles

- **Authorization first.** Testing takes place only with written permission and within the agreed scope.
- **Manual verification.** Tool results are confirmed by hand before they are reported.
- **Clear reporting.** Each finding explains the risk, the evidence and the fix.
- **Confidentiality.** Client names and data are left out of these notes.

## Getting started

| Goal | Start with |
|---|---|
| Learn the basics | [OWASP Top 10 at a glance](web-security/01-owasp-top-10.md), then [Basics and key terms](web-security/02-basics.md) |
| Do your first lab | [Broken access control](web-security/03-broken-access-control.md) |
| Fix a weakness | Its topic below, then the **Mitigation** section |
| Test an API | [Which tool should I use?](api-security/02-choose-a-tool.md) |
| Test an Android app | [Android test checklist](android-pentesting/04-test-checklist.md) |
| Test an iOS app | [iOS test checklist](ios-pentesting/04-test-checklist.md) |
| Find a command | [SQLMap and SQL injection commands](web-security/09-sqlmap-and-sqli.md) |

## Topic index

Select an area to see all its pages.

<details>
<summary><b>Web security</b></summary>

### Start here

The basics and the ten main risks.

| Topic | What it means | Labs |
|---|---|---|
| [OWASP Top 10 at a glance](web-security/01-owasp-top-10.md) | The ten most important web risks in one table. | – |
| [Basics and key terms](web-security/02-basics.md) | The short words and ideas used across these notes. | – |

### Access and login

Who you are and what you may do.

| Topic | What it means | Labs |
|---|---|---|
| [Broken access control](web-security/03-broken-access-control.md) | A user can see or do something that should be off limits to them. | 13 |
| [Authentication vulnerabilities](web-security/04-authentication.md) | Weak spots in passwords, two-factor codes, password resets and social login. | 19 |
| [JWT attacks](web-security/05-jwt.md) | Forged digital passes that a careless server accepts. | 8 |
| [Business logic vulnerabilities](web-security/06-business-logic.md) | Every step works as built, but the rules can be abused. | 12 |
| [Race conditions](web-security/07-race-conditions.md) | Two requests arrive together and the system loses count. | 1 |

### Injection

Input that is treated as a command or as code.

| Topic | What it means | Labs |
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

| Topic | What it means | Labs |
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

| Topic | What it means | Labs |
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

| Topic | What it means | Labs |
|---|---|---|
| [Host header injection](web-security/35-host-header.md) | The site believes a false name for itself. | 7 |
| [HTTP request smuggling](web-security/36-request-smuggling.md) | Two servers disagree about where one request ends and the next begins. | 12 |
| [Web cache poisoning](web-security/37-web-cache-poisoning.md) | A harmful page is saved and then served to everyone. | 3 |
| [Web cache deception](web-security/38-web-cache-deception.md) | Your private page is stored where others can read it. | 4 |

### Design, setup and data protection

Weaknesses in planning, settings and operations.

| Topic | What it means | Labs |
|---|---|---|
| [Cryptographic failures](web-security/39-cryptographic-failures.md) | Sensitive data is not protected properly, so someone else can read or change it. | – |
| [How cryptography achieves security](web-security/40-how-cryptography-works.md) | A beginner's guide to keys, hashes and digital signatures. | – |
| [Insecure design](web-security/41-insecure-design.md) | The weakness is in the plan itself, not in a coding mistake. | – |
| [Security misconfiguration](web-security/42-security-misconfiguration.md) | The software is fine, but it was set up in an unsafe way. | – |
| [Vulnerable and outdated components](web-security/43-outdated-components.md) | An old library or plugin with a known hole puts the whole site at risk. | – |
| [Software and data integrity failures](web-security/44-integrity-failures.md) | The system trusts code or data without checking that nobody changed it. | – |
| [Security logging and monitoring failures](web-security/45-logging-and-monitoring.md) | An attack happens and nobody notices. | – |
| [Information disclosure](web-security/46-information-disclosure.md) | The site gives away details it should keep private. | 5 |

### Reminders

Small commands to remember.

| Topic | What it means | Labs |
|---|---|---|
| [Tools and reminders](web-security/47-tools-and-reminders.md) | Small commands and things to look up later. | – |

</details>

<details>
<summary><b>API security</b></summary>

### API security: start here

Learn how APIs work, then choose a tool.

| Topic | What it means | Labs |
|---|---|---|
| [APIs: basics and testing](api-security/01-apis.md) | How applications talk to each other, and how to check those doors are locked. | 3 |
| [Which tool should I use?](api-security/02-choose-a-tool.md) | A quick guide to the tools in this folder and the order to use them. | – |

### API tools: find and send

See, send and discover API requests.

| Tool | What it does |
|---|---|
| [Postman](api-security/03-postman.md) | An app for sending API requests and saving them in collections. |
| [Burp Suite for APIs](api-security/04-burp-suite.md) | Catches the requests between an app and its API, so you can read and change them. |
| [curl and jq](api-security/05-curl-and-jq.md) | curl sends requests from the terminal. jq reads the JSON that comes back. |
| [mitmproxy2swagger](api-security/06-mitmproxy2swagger.md) | Turns recorded traffic into API documentation (OpenAPI). |
| [Kiterunner](api-security/07-kiterunner.md) | Finds hidden API endpoints with paths, methods and values taken from real APIs. |
| [ffuf](api-security/08-ffuf.md) | Tries a long list of words in any part of a request, very quickly. |
| [Arjun](api-security/09-arjun.md) | Finds hidden parameters that an endpoint accepts. |

### API tools: test

Check logins, permissions and known problems.

| Tool | What it does |
|---|---|
| [sj (Swagger Jacker)](api-security/10-sj.md) | Reads an API's documentation and checks which endpoints work without a login. |
| [jwt_tool](api-security/11-jwt-tool.md) | Reads, checks and changes JSON Web Tokens (JWT). |
| [OWASP ZAP](api-security/12-zap.md) | A free scanner that reads the API's documentation and tests every endpoint. |
| [Nuclei](api-security/13-nuclei.md) | Checks a target against thousands of ready-made tests, called templates. |
| [GraphQL tools](api-security/14-graphql-tools.md) | Three tools for reading a GraphQL schema and finding common problems. |

</details>

<details>
<summary><b>Android pentesting</b></summary>

### Android: start here

Learn how Android works and prepare your lab.

| Topic | What it means | Tests |
|---|---|---|
| [OWASP Mobile Top 10](android-pentesting/01-owasp-mobile-top-10.md) | The ten most important mobile app risks in one table. | – |
| [Android basics](android-pentesting/02-android-basics.md) | How Android and its apps are built, in simple words. | – |
| [Lab setup](android-pentesting/03-lab-setup.md) | Prepare a test phone or emulator, a proxy and the main tools. | – |
| [Test checklist](android-pentesting/04-test-checklist.md) | Every check for an Android app, in a sensible order. | – |

### Android: analyze an app

Read, watch and change an app.

| Topic | What it means | Tests |
|---|---|---|
| [Static analysis](android-pentesting/05-static-analysis.md) | Read the app's code and settings without running it. | 5 |
| [Frida and objection](android-pentesting/06-frida-and-objection.md) | Watch and change an app while it is running. | 3 |
| [Change and rebuild an app](android-pentesting/07-change-and-rebuild.md) | Edit an app, sign it again and install it. | 2 |

### Android: data on the device

What the app saves, leaks or hides badly.

| Topic | What it means | Tests |
|---|---|---|
| [Insecure data storage](android-pentesting/08-insecure-data-storage.md) | The app saves private data where others can read it. | 4 |
| [Data leaks](android-pentesting/09-data-leaks.md) | Private data escapes through logs, screenshots, the keyboard, the clipboard or memory. | 5 |
| [Unsafe manifest settings](android-pentesting/10-unsafe-manifest-settings.md) | Settings that allow backups, debugging, plain HTTP or too many permissions. | 4 |
| [Hardcoded secrets and Firebase](android-pentesting/11-hardcoded-secrets-and-firebase.md) | Keys are left inside the app, or its cloud database is open to everyone. | 3 |
| [Weak cryptography](android-pentesting/12-weak-cryptography.md) | Old encryption, fixed keys or predictable random numbers. | 4 |

### Android: app components

Parts of the app that other apps can reach.

| Topic | What it means | Tests |
|---|---|---|
| [Exported activities](android-pentesting/13-exported-activities.md) | A private screen can be opened by any app, without logging in. | 2 |
| [Intent weaknesses](android-pentesting/14-intents.md) | Messages between app parts are faked, redirected or read by another app. | 4 |
| [Broadcast receivers](android-pentesting/15-broadcast-receivers.md) | Any app can send a fake event that triggers an action. | 2 |
| [Content providers](android-pentesting/16-content-providers.md) | An app's data can be read or changed by any other app. | 4 |
| [FileProvider exposure](android-pentesting/17-fileprovider.md) | File sharing is set too wide, so private files can be reached. | 1 |
| [WebView weaknesses](android-pentesting/18-webview.md) | The browser inside an app opens harmful pages or gives them too much power. | 5 |
| [Deep links](android-pentesting/19-deep-links.md) | A link opens a screen inside the app without the right checks. | 3 |

### Android: app protections

Checks that try to stop you, and how strong they are.

| Topic | What it means | Tests |
|---|---|---|
| [SSL pinning bypass](android-pentesting/20-ssl-pinning-bypass.md) | Read an app's encrypted traffic in your lab when it refuses your proxy. | 9 |
| [Root and emulator detection](android-pentesting/21-root-and-emulator-detection.md) | Find and switch off checks for rooted phones, emulators and developer mode. | 5 |
| [Biometric bypass](android-pentesting/22-biometric-bypass.md) | The fingerprint or screen lock check is skipped. | 3 |
| [App integrity](android-pentesting/23-app-integrity.md) | The app does not notice that it was changed, or is easy to read and copy. | 4 |

### Android: more topics

Automatic tools and harmful apps.

| Topic | What it means | Tests |
|---|---|---|
| [Test automation](android-pentesting/24-automation.md) | Tools that repeat the common Android checks for you. | 2 |
| [Malware analysis](android-pentesting/25-malware-analysis.md) | Find out whether an Android app is harmful, and what it does. | 2 |

</details>

<details>
<summary><b>iOS pentesting</b></summary>

### iOS: start here

Learn how iOS works and prepare your lab.

| Topic | What it means | Tests |
|---|---|---|
| [iOS basics](ios-pentesting/01-ios-basics.md) | How iOS protects apps, and what is inside an app file. | – |
| [Jailbreaking](ios-pentesting/02-jailbreaking.md) | Remove Apple's limits on a test phone so that you can look inside apps. | – |
| [Lab setup](ios-pentesting/03-lab-setup.md) | Prepare a test iPhone, a proxy and the main tools. | – |
| [Test checklist](ios-pentesting/04-test-checklist.md) | Every check for an iOS app, in a sensible order. | – |

### iOS: analyze an app

Read, watch and change an app.

| Topic | What it means | Tests |
|---|---|---|
| [Static analysis](ios-pentesting/05-static-analysis.md) | Read the app's settings and code without running it. | 6 |
| [Frida and objection](ios-pentesting/06-frida-and-objection.md) | Watch and change an iOS app while it is running. | 2 |

### iOS: data on the device

What the app saves, leaks or hides badly.

| Topic | What it means | Tests |
|---|---|---|
| [Insecure data storage](ios-pentesting/07-insecure-data-storage.md) | The app saves private data where others can read it. | 4 |
| [Data leaks](ios-pentesting/08-data-leaks.md) | Private data escapes through logs, screenshots, the keyboard, the clipboard or memory. | 5 |
| [Weak cryptography](ios-pentesting/09-weak-cryptography.md) | Old encryption, fixed keys or weak hashes. | 2 |

### iOS: network and links

How the app sends data and opens links.

| Topic | What it means | Tests |
|---|---|---|
| [Insecure communication](ios-pentesting/10-insecure-communication.md) | Data travels without encryption, or false certificates are accepted. | 3 |
| [SSL pinning bypass](ios-pentesting/11-ssl-pinning-bypass.md) | Read an app's encrypted traffic in your lab when it refuses your proxy. | 5 |
| [URL schemes and universal links](ios-pentesting/12-url-schemes.md) | A link from another app or website opens a screen without the right checks. | 2 |
| [WebView weaknesses](ios-pentesting/13-webview.md) | The browser inside an app opens harmful pages or gives them too much power. | 2 |

### iOS: app protections

Checks that try to stop you, and how strong they are.

| Topic | What it means | Tests |
|---|---|---|
| [Binary protections](ios-pentesting/14-binary-protections.md) | Check that the app file uses the built-in defenses against memory attacks. | 5 |
| [Jailbreak detection bypass](ios-pentesting/15-jailbreak-detection-bypass.md) | Find and switch off the check for jailbroken phones. | 2 |
| [Biometric bypass](ios-pentesting/16-biometric-bypass.md) | The Face ID or Touch ID check is skipped. | 2 |

</details>

## Page structure

| Section | What you get |
|---|---|
| **At a glance** | The whole topic in four lines |
| **What it is** | A simple explanation |
| **Impact** | What can go wrong |
| **Labs** or **Tests** | Goal, method and numbered steps. Select one to open it |
| **Mitigation** | How to fix it |

## Placeholders

Replace these values with your own before you run a command:

| Text in the lab | Replace with |
|---|---|
| `YOUR-LAB-ID` | The address of your lab |
| `YOUR-EXPLOIT-SERVER` | The address of your exploit server |
| `YOUR-COLLABORATOR` | Your Burp Collaborator address (Burp Professional) |

For the API tools, replace `api.example.com` with your target and `<TOKEN>` with your test token. For the mobile pages, replace `com.example.app` with your app's name and `192.168.1.10` with your computer's IP address.

A note in *italics* means that the lab or test was not in my original notes and its steps have not been run again.

## Offline version

`index.html` contains all notes in one searchable page. To use it:

1. Choose **Code > Download ZIP** and unzip the file.
2. Open `index.html` in your browser. It works offline.

## Sources

[PortSwigger Web Security Academy](https://portswigger.net/web-security) (most labs), [OWASP](https://owasp.org) and [TryHackMe](https://tryhackme.com). The API and mobile pages also use the tools' official documentation and [OWASP MAS](https://mas.owasp.org).
