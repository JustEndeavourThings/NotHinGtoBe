![NotHinGtoBe: web, mobile, network and cloud penetration testing notes](assets/banner.svg)

> *"In order to become nothing, you should first become everything."*

**[Contents](#contents)** · **[Getting started](#getting-started)** · **[Vulnerability index](vulnerability-index.md)** · **[About the author](#about-the-author)** · **[How to use these notes](#how-to-use-these-notes)** · **[Sources](#sources)**

A structured reference for penetration testing of web applications, APIs, mobile apps, Windows, Active Directory, networks and AWS. Each topic explains the weakness, its impact, how to test for it and how to fix it, in clear and simple English.

## Contents

| Area | What it covers | Pages | Practice |
|---|---|---|---|
| **[Web security](1.%20Web%20Security/README.md)** | Vulnerabilities in websites, with labs and fixes | 47 | 211 labs |
| **[API security](2.%20API%20Security/README.md)** | API basics, labs and guides for testing tools | 14 | 3 labs, 12 tools |
| **[Android pentesting](3.%20Android%20Pentesting/README.md)** | Static and dynamic testing of Android apps | 25 | 76 tests |
| **[iOS pentesting](4.%20iOS%20Pentesting/README.md)** | Static and dynamic testing of iPhone and iPad apps | 16 | 40 tests |
| **[Windows privilege escalation](5.%20Windows%20Privilege%20Escalation/README.md)** | Checks that show whether a normal user can gain full control of a Windows host | 32 | 71 tests |
| **[Active Directory](6.%20Active%20Directory/README.md)** | Enumeration, attacks and defense of Windows domains | 29 | 67 tests |
| **[Network pentesting](7.%20Network%20Pentesting/README.md)** | Scanning, service footprinting, file transfers, Metasploit and pivoting | 23 | 71 tests |
| **[Cloud security](8.%20Cloud%20Security/README.md)** | AWS identity and access management (IAM): access, enumeration, privilege escalation and hardening | 5 | 5 tests |

Select an area to see its topics:

<details>
<summary><b>Web security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [OWASP Top 10 at a glance](1.%20Web%20Security/01-owasp-top-10.md) · [Basics and key terms](1.%20Web%20Security/02-basics.md) |
| **Access and login** | [Broken access control](1.%20Web%20Security/03-broken-access-control.md) · [Authentication vulnerabilities](1.%20Web%20Security/04-authentication.md) · [JWT attacks](1.%20Web%20Security/05-jwt.md) · [Business logic vulnerabilities](1.%20Web%20Security/06-business-logic.md) · [Race conditions](1.%20Web%20Security/07-race-conditions.md) |
| **Injection** | [SQL injection](1.%20Web%20Security/08-sql-injection.md) · [SQLMap and SQL injection commands](1.%20Web%20Security/09-sqlmap-and-sqli.md) · [NoSQL injection](1.%20Web%20Security/10-nosql-injection.md) · [OS command injection](1.%20Web%20Security/11-os-command-injection.md) · [XML injection and XXE](1.%20Web%20Security/12-xml-injection-xxe.md) · [XPath injection](1.%20Web%20Security/13-xpath-injection.md) · [LDAP injection](1.%20Web%20Security/14-ldap-injection.md) · [HTML injection](1.%20Web%20Security/15-html-injection.md) · [Server-side template injection (SSTI)](1.%20Web%20Security/16-ssti.md) · [CRLF injection](1.%20Web%20Security/17-crlf-injection.md) · [DDL hijacking](1.%20Web%20Security/18-ddl-hijacking.md) |
| **Browser attacks** | [Cross-site scripting (XSS)](1.%20Web%20Security/19-cross-site-scripting.md) · [DOM-based XSS](1.%20Web%20Security/20-dom-based-xss.md) · [Content Security Policy (CSP)](1.%20Web%20Security/21-content-security-policy.md) · [Dangling markup injection](1.%20Web%20Security/22-dangling-markup.md) · [Cross-site request forgery (CSRF)](1.%20Web%20Security/23-csrf.md) · [Clickjacking](1.%20Web%20Security/24-clickjacking.md) · [Cross-origin resource sharing (CORS)](1.%20Web%20Security/25-cors.md) · [Prototype pollution](1.%20Web%20Security/26-prototype-pollution.md) · [WebSocket vulnerabilities](1.%20Web%20Security/27-websockets.md) |
| **Files and server** | [Directory traversal](1.%20Web%20Security/28-directory-traversal.md) · [File inclusion (LFI and RFI)](1.%20Web%20Security/29-file-inclusion.md) · [File upload vulnerabilities](1.%20Web%20Security/30-file-upload.md) · [Directory listing](1.%20Web%20Security/31-directory-listing.md) · [Server-side request forgery (SSRF)](1.%20Web%20Security/32-ssrf.md) · [Insecure deserialization](1.%20Web%20Security/33-insecure-deserialization.md) · [Buffer overflow](1.%20Web%20Security/34-buffer-overflow.md) |
| **HTTP and caching** | [Host header injection](1.%20Web%20Security/35-host-header.md) · [HTTP request smuggling](1.%20Web%20Security/36-request-smuggling.md) · [Web cache poisoning](1.%20Web%20Security/37-web-cache-poisoning.md) · [Web cache deception](1.%20Web%20Security/38-web-cache-deception.md) |
| **Design, setup and data protection** | [Cryptographic failures](1.%20Web%20Security/39-cryptographic-failures.md) · [How cryptography achieves security](1.%20Web%20Security/40-how-cryptography-works.md) · [Insecure design](1.%20Web%20Security/41-insecure-design.md) · [Security misconfiguration](1.%20Web%20Security/42-security-misconfiguration.md) · [Vulnerable and outdated components](1.%20Web%20Security/43-outdated-components.md) · [Software and data integrity failures](1.%20Web%20Security/44-integrity-failures.md) · [Security logging and monitoring failures](1.%20Web%20Security/45-logging-and-monitoring.md) · [Information disclosure](1.%20Web%20Security/46-information-disclosure.md) |
| **Reminders** | [Tools and reminders](1.%20Web%20Security/47-tools-and-reminders.md) |

</details>

<details>
<summary><b>API security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [APIs: basics and testing](2.%20API%20Security/01-apis.md) · [Which tool should I use?](2.%20API%20Security/02-choose-a-tool.md) |
| **Find and send** | [Postman](2.%20API%20Security/03-postman.md) · [Burp Suite for APIs](2.%20API%20Security/04-burp-suite.md) · [curl and jq](2.%20API%20Security/05-curl-and-jq.md) · [mitmproxy2swagger](2.%20API%20Security/06-mitmproxy2swagger.md) · [Kiterunner](2.%20API%20Security/07-kiterunner.md) · [ffuf](2.%20API%20Security/08-ffuf.md) · [Arjun](2.%20API%20Security/09-arjun.md) |
| **Test** | [sj (Swagger Jacker)](2.%20API%20Security/10-sj.md) · [jwt_tool](2.%20API%20Security/11-jwt-tool.md) · [OWASP ZAP](2.%20API%20Security/12-zap.md) · [Nuclei](2.%20API%20Security/13-nuclei.md) · [GraphQL tools](2.%20API%20Security/14-graphql-tools.md) |

</details>

<details>
<summary><b>Android pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [OWASP Mobile Top 10](3.%20Android%20Pentesting/01-owasp-mobile-top-10.md) · [Android basics](3.%20Android%20Pentesting/02-android-basics.md) · [Lab setup](3.%20Android%20Pentesting/03-lab-setup.md) · [Test checklist](3.%20Android%20Pentesting/04-test-checklist.md) |
| **Analyze an app** | [Static analysis](3.%20Android%20Pentesting/05-static-analysis.md) · [Frida and objection](3.%20Android%20Pentesting/06-frida-and-objection.md) · [Change and rebuild an app](3.%20Android%20Pentesting/07-change-and-rebuild.md) |
| **Data on the device** | [Insecure data storage](3.%20Android%20Pentesting/08-insecure-data-storage.md) · [Data leaks](3.%20Android%20Pentesting/09-data-leaks.md) · [Unsafe manifest settings](3.%20Android%20Pentesting/10-unsafe-manifest-settings.md) · [Hardcoded secrets and Firebase](3.%20Android%20Pentesting/11-hardcoded-secrets-and-firebase.md) · [Weak cryptography](3.%20Android%20Pentesting/12-weak-cryptography.md) |
| **App components** | [Exported activities](3.%20Android%20Pentesting/13-exported-activities.md) · [Intent weaknesses](3.%20Android%20Pentesting/14-intents.md) · [Broadcast receivers](3.%20Android%20Pentesting/15-broadcast-receivers.md) · [Content providers](3.%20Android%20Pentesting/16-content-providers.md) · [FileProvider exposure](3.%20Android%20Pentesting/17-fileprovider.md) · [WebView weaknesses](3.%20Android%20Pentesting/18-webview.md) · [Deep links](3.%20Android%20Pentesting/19-deep-links.md) |
| **App protections** | [SSL pinning bypass](3.%20Android%20Pentesting/20-ssl-pinning-bypass.md) · [Root and emulator detection](3.%20Android%20Pentesting/21-root-and-emulator-detection.md) · [Biometric bypass](3.%20Android%20Pentesting/22-biometric-bypass.md) · [App integrity](3.%20Android%20Pentesting/23-app-integrity.md) |
| **More topics** | [Test automation](3.%20Android%20Pentesting/24-automation.md) · [Malware analysis](3.%20Android%20Pentesting/25-malware-analysis.md) |

</details>

<details>
<summary><b>iOS pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [iOS basics](4.%20iOS%20Pentesting/01-ios-basics.md) · [Jailbreaking](4.%20iOS%20Pentesting/02-jailbreaking.md) · [Lab setup](4.%20iOS%20Pentesting/03-lab-setup.md) · [Test checklist](4.%20iOS%20Pentesting/04-test-checklist.md) |
| **Analyze an app** | [Static analysis](4.%20iOS%20Pentesting/05-static-analysis.md) · [Frida and objection](4.%20iOS%20Pentesting/06-frida-and-objection.md) |
| **Data on the device** | [Insecure data storage](4.%20iOS%20Pentesting/07-insecure-data-storage.md) · [Data leaks](4.%20iOS%20Pentesting/08-data-leaks.md) · [Weak cryptography](4.%20iOS%20Pentesting/09-weak-cryptography.md) |
| **Network and links** | [Insecure communication](4.%20iOS%20Pentesting/10-insecure-communication.md) · [SSL pinning bypass](4.%20iOS%20Pentesting/11-ssl-pinning-bypass.md) · [URL schemes and universal links](4.%20iOS%20Pentesting/12-url-schemes.md) · [WebView weaknesses](4.%20iOS%20Pentesting/13-webview.md) |
| **App protections** | [Binary protections](4.%20iOS%20Pentesting/14-binary-protections.md) · [Jailbreak detection bypass](4.%20iOS%20Pentesting/15-jailbreak-detection-bypass.md) · [Biometric bypass](4.%20iOS%20Pentesting/16-biometric-bypass.md) |

</details>

<details>
<summary><b>Windows privilege escalation</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Introduction to Windows privilege escalation](5.%20Windows%20Privilege%20Escalation/01-introduction.md) · [Useful tools](5.%20Windows%20Privilege%20Escalation/02-useful-tools.md) · [Situational awareness](5.%20Windows%20Privilege%20Escalation/03-situational-awareness.md) · [Initial enumeration](5.%20Windows%20Privilege%20Escalation/04-initial-enumeration.md) · [Communication with processes](5.%20Windows%20Privilege%20Escalation/05-communication-with-processes.md) |
| **User privileges** | [Windows privileges overview](5.%20Windows%20Privilege%20Escalation/06-privileges-overview.md) · [SeImpersonate and SeAssignPrimaryToken](5.%20Windows%20Privilege%20Escalation/07-seimpersonate.md) · [SeDebugPrivilege](5.%20Windows%20Privilege%20Escalation/08-sedebug.md) · [SeTakeOwnershipPrivilege](5.%20Windows%20Privilege%20Escalation/09-setakeownership.md) |
| **Privileged groups** | [Windows built-in groups](5.%20Windows%20Privilege%20Escalation/10-built-in-groups.md) · [Backup Operators](5.%20Windows%20Privilege%20Escalation/11-backup-operators.md) · [Event Log Readers](5.%20Windows%20Privilege%20Escalation/12-event-log-readers.md) · [DnsAdmins](5.%20Windows%20Privilege%20Escalation/13-dnsadmins.md) · [Hyper-V Administrators](5.%20Windows%20Privilege%20Escalation/14-hyper-v-administrators.md) · [Print Operators](5.%20Windows%20Privilege%20Escalation/15-print-operators.md) · [Server Operators](5.%20Windows%20Privilege%20Escalation/16-server-operators.md) |
| **System weaknesses** | [User Account Control (UAC)](5.%20Windows%20Privilege%20Escalation/17-user-account-control.md) · [Weak permissions](5.%20Windows%20Privilege%20Escalation/18-weak-permissions.md) · [Kernel exploits](5.%20Windows%20Privilege%20Escalation/19-kernel-exploits.md) · [Vulnerable services](5.%20Windows%20Privilege%20Escalation/20-vulnerable-services.md) · [DLL injection and hijacking](5.%20Windows%20Privilege%20Escalation/21-dll-injection.md) |
| **Credentials** | [Credential hunting](5.%20Windows%20Privilege%20Escalation/22-credential-hunting.md) · [Other files](5.%20Windows%20Privilege%20Escalation/23-other-files.md) · [Further credential theft](5.%20Windows%20Privilege%20Escalation/24-further-credential-theft.md) · [Pillaging](5.%20Windows%20Privilege%20Escalation/25-pillaging.md) |
| **Other techniques** | [Citrix breakout](5.%20Windows%20Privilege%20Escalation/26-citrix-breakout.md) · [Interacting with users](5.%20Windows%20Privilege%20Escalation/27-interacting-with-users.md) · [Miscellaneous techniques](5.%20Windows%20Privilege%20Escalation/28-miscellaneous-techniques.md) |
| **Legacy systems** | [Legacy operating systems](5.%20Windows%20Privilege%20Escalation/29-legacy-systems.md) · [Windows Server](5.%20Windows%20Privilege%20Escalation/30-windows-server.md) · [Windows desktop versions](5.%20Windows%20Privilege%20Escalation/31-windows-desktop.md) |
| **Defense** | [Windows hardening](5.%20Windows%20Privilege%20Escalation/32-hardening.md) |

</details>

<details>
<summary><b>Active Directory</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Active Directory basics](6.%20Active%20Directory/01-ad-basics.md) · [Tools](6.%20Active%20Directory/02-tools.md) · [Red team basics](6.%20Active%20Directory/03-red-team-basics.md) · [External reconnaissance](6.%20Active%20Directory/04-external-reconnaissance.md) · [Initial enumeration](6.%20Active%20Directory/05-initial-enumeration.md) |
| **First access** | [LLMNR and NBT-NS poisoning](6.%20Active%20Directory/06-llmnr-poisoning.md) · [Password spraying](6.%20Active%20Directory/07-password-spraying.md) |
| **Enumeration** | [Security controls](6.%20Active%20Directory/08-security-controls.md) · [Credentialed enumeration](6.%20Active%20Directory/09-credentialed-enumeration.md) · [PowerView reference](6.%20Active%20Directory/10-powerview-reference.md) · [Living off the land: built-in tools and LDAP filters](6.%20Active%20Directory/11-built-in-tools.md) |
| **Kerberos** | [How Kerberos works](6.%20Active%20Directory/12-kerberos-explained.md) · [Kerberoasting](6.%20Active%20Directory/13-kerberoasting.md) · [AS-REP roasting](6.%20Active%20Directory/14-as-rep-roasting.md) · [Ticket and hash attacks](6.%20Active%20Directory/15-ticket-attacks.md) · [Kerberos delegation](6.%20Active%20Directory/16-kerberos-delegation.md) |
| **Permissions** | [ACL abuse: weak object permissions](6.%20Active%20Directory/17-acl-abuse.md) · [DCSync](6.%20Active%20Directory/18-dcsync.md) |
| **Lateral movement** | [Privileged access: RDP, WinRM and SQL Server](6.%20Active%20Directory/19-privileged-access.md) · [Kerberos double hop problem](6.%20Active%20Directory/20-double-hop.md) · [Example attack path](6.%20Active%20Directory/21-attack-path.md) |
| **Vulnerabilities and misconfigurations** | [Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam](6.%20Active%20Directory/22-recent-vulnerabilities.md) · [Miscellaneous misconfigurations](6.%20Active%20Directory/23-misconfigurations.md) · [Group Policy abuse](6.%20Active%20Directory/24-gpo-abuse.md) |
| **Domain trusts** | [Domain trusts](6.%20Active%20Directory/25-trusts.md) · [Child to parent domain](6.%20Active%20Directory/26-child-to-parent.md) · [Cross-forest attacks](6.%20Active%20Directory/27-cross-forest.md) |
| **Defense** | [Active Directory hardening](6.%20Active%20Directory/28-hardening.md) · [Active Directory auditing](6.%20Active%20Directory/29-auditing.md) |

</details>

<details>
<summary><b>Network pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Methodology and checklist](7.%20Network%20Pentesting/01-methodology.md) |
| **Scanning with Nmap** | [Nmap: host discovery](7.%20Network%20Pentesting/02-nmap-host-discovery.md) · [Nmap: port scanning](7.%20Network%20Pentesting/03-nmap-port-scanning.md) · [Nmap: services, scripts and output](7.%20Network%20Pentesting/04-nmap-services-scripts.md) · [Nmap: performance and firewalls](7.%20Network%20Pentesting/05-nmap-performance-firewalls.md) |
| **Footprinting** | [External information gathering](7.%20Network%20Pentesting/06-external-recon.md) · [FTP and TFTP (21, 69)](7.%20Network%20Pentesting/07-ftp-tftp.md) · [SMB (139, 445)](7.%20Network%20Pentesting/08-smb.md) · [NFS and Rsync (111, 2049, 873)](7.%20Network%20Pentesting/09-nfs-rsync.md) · [DNS (53)](7.%20Network%20Pentesting/10-dns.md) · [Mail services (25, 110, 143, 993, 995)](7.%20Network%20Pentesting/11-mail-services.md) · [SNMP (161, 162)](7.%20Network%20Pentesting/12-snmp.md) · [Databases (1433, 1521, 3306)](7.%20Network%20Pentesting/13-databases.md) · [IPMI (623)](7.%20Network%20Pentesting/14-ipmi.md) · [Remote administration services](7.%20Network%20Pentesting/15-remote-administration.md) |
| **File transfers** | [File transfer: Windows](7.%20Network%20Pentesting/16-file-transfer-windows.md) · [File transfer: Linux and code](7.%20Network%20Pentesting/17-file-transfer-linux.md) · [File transfer: protection and detection](7.%20Network%20Pentesting/18-file-transfer-protection.md) |
| **Metasploit** | [Metasploit: basics](7.%20Network%20Pentesting/19-metasploit-basics.md) · [Metasploit: payloads and handlers](7.%20Network%20Pentesting/20-metasploit-payloads.md) · [Metasploit: sessions and database](7.%20Network%20Pentesting/21-metasploit-sessions.md) |
| **Pivoting** | [Pivoting and port forwarding](7.%20Network%20Pentesting/22-pivoting.md) · [Linux host review](7.%20Network%20Pentesting/23-linux-host-review.md) |

</details>

<details>
<summary><b>Cloud security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [AWS access and credentials](8.%20Cloud%20Security/01-aws-access.md) · [IAM basics](8.%20Cloud%20Security/02-iam-basics.md) |
| **Testing** | [IAM enumeration](8.%20Cloud%20Security/03-iam-enumeration.md) · [Policy version privilege escalation](8.%20Cloud%20Security/04-iam-policy-versions.md) |
| **Defense** | [AWS IAM hardening](8.%20Cloud%20Security/05-aws-hardening.md) |

</details>

> [!IMPORTANT]
> For learning and authorized testing only. Test systems you own or have written permission to test.

## Getting started

| Goal | Start with |
|---|---|
| Learn the basics | [OWASP Top 10 at a glance](1.%20Web%20Security/01-owasp-top-10.md), then [Basics and key terms](1.%20Web%20Security/02-basics.md) |
| Do your first lab | [Broken access control](1.%20Web%20Security/03-broken-access-control.md) |
| Find a topic by severity, CWE or OWASP category | [Vulnerability index](vulnerability-index.md) |
| Prepare remediation advice | The topic page, then the **Mitigation** section |
| Test an API | [Which tool should I use?](2.%20API%20Security/02-choose-a-tool.md) |
| Test an Android app | [Android test checklist](3.%20Android%20Pentesting/04-test-checklist.md) |
| Test an iOS app | [iOS test checklist](4.%20iOS%20Pentesting/04-test-checklist.md) |
| Check a Windows host | [Situational awareness](5.%20Windows%20Privilege%20Escalation/03-situational-awareness.md) |
| Test Active Directory | [Active Directory basics](6.%20Active%20Directory/01-ad-basics.md) |
| Test a network | [Methodology and checklist](7.%20Network%20Pentesting/01-methodology.md) |
| Review AWS permissions | [IAM enumeration](8.%20Cloud%20Security/03-iam-enumeration.md) |
| Find a command | [SQLMap and SQL injection commands](1.%20Web%20Security/09-sqlmap-and-sqli.md) |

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

## How to use these notes

Each vulnerability page starts with a reference table: summary, impact, typical severity, CWE, OWASP category, where to test, tools and remediation. The description, labs or tests, and mitigation follow. Select a lab or test to open its goal, method and numbered steps.

<details>
<summary><b>Values to replace before you run a command</b></summary>

| Text in the notes | Replace with |
|---|---|
| `YOUR-LAB-ID` | The address of your lab |
| `YOUR-EXPLOIT-SERVER` | The address of your exploit server |
| `YOUR-COLLABORATOR` | Your Burp Collaborator address (Burp Professional) |
| `api.example.com` | The API you are testing |
| `<TOKEN>` | Your test token |
| `com.example.app` | The name of the app you are testing |
| `192.168.1.10`, `ATTACKER_IP` | Your computer's IP address |
| `TARGET`, `HOST_IP`, `HOST01` | The host you are testing |
| `DC_IP`, `DC01` | The domain controller |
| `example.local` | The domain you are testing |
| `USER`, `PASSWORD` | Your test account |

</details>

<details>
<summary><b>Read and search the notes offline</b></summary>

1. Choose **Code > Download ZIP** and unzip the file.
2. Open `index.html` in your browser. It contains every page, with search.

</details>

> [!NOTE]
> Text in *italics* marks labs and tests that were added to the original notes. Their steps have not been run again, so check each one as you go.

## Sources

[PortSwigger Web Security Academy](https://portswigger.net/web-security) (most labs), [OWASP](https://owasp.org) and [TryHackMe](https://tryhackme.com). The network, Windows and Active Directory pages follow the topics of the Hack The Box CPTS path, rewritten in my own structure without lab answers. The Active Directory pages also use my CRTA study notes. The cloud pages follow my MCRTA study. The API and mobile pages also use the tools' official documentation and [OWASP MAS](https://mas.owasp.org).
