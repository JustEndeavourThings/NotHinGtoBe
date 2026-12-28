![NotHinGtoBe: web, mobile, network and cloud penetration testing notes](assets/banner.svg)

**[Contents](#contents)** · **[Getting started](#getting-started)** · **[Vulnerability index](vulnerability-index.md)** · **[About the author](#about-the-author)** · **[How to use these notes](#how-to-use-these-notes)** · **[Sources](#sources)**

A structured reference for penetration testing of web applications, APIs, mobile apps, Windows, Active Directory, networks and AWS. Each topic explains the weakness, its impact, how to test for it and how to fix it, in clear and simple English.

## Contents

| Area | What it covers | Pages | Practice |
|---|---|---|---|
| **[Web security](01-web-security/README.md)** | Vulnerabilities in websites, with labs and fixes | 47 | 211 labs |
| **[API security](02-api-security/README.md)** | API basics, labs and guides for testing tools | 14 | 3 labs, 12 tools |
| **[Android pentesting](03-android-pentesting/README.md)** | Static and dynamic testing of Android apps | 25 | 76 tests |
| **[iOS pentesting](04-ios-pentesting/README.md)** | Static and dynamic testing of iPhone and iPad apps | 16 | 40 tests |
| **[Windows privilege escalation](05-windows-privilege-escalation/README.md)** | Checks that show whether a normal user can gain full control of a Windows host | 32 | 71 tests |
| **[Active Directory](06-active-directory/README.md)** | Enumeration, attacks and defense of Windows domains | 29 | 67 tests |
| **[Network pentesting](07-network-pentesting/README.md)** | Scanning, service footprinting, file transfers, Metasploit and pivoting | 23 | 71 tests |
| **[Cloud security](08-cloud-security/README.md)** | AWS identity and access management (IAM): access, enumeration, privilege escalation and hardening | 5 | 5 tests |

Select an area to see its topics:

<details>
<summary><b>Web security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [OWASP Top 10 at a glance](01-web-security/01-owasp-top-10.md) · [Basics and key terms](01-web-security/02-basics.md) |
| **Access and login** | [Broken access control](01-web-security/03-broken-access-control.md) · [Authentication vulnerabilities](01-web-security/04-authentication.md) · [JWT attacks](01-web-security/05-jwt.md) · [Business logic vulnerabilities](01-web-security/06-business-logic.md) · [Race conditions](01-web-security/07-race-conditions.md) |
| **Injection** | [SQL injection](01-web-security/08-sql-injection.md) · [SQLMap and SQL injection commands](01-web-security/09-sqlmap-and-sqli.md) · [NoSQL injection](01-web-security/10-nosql-injection.md) · [OS command injection](01-web-security/11-os-command-injection.md) · [XML injection and XXE](01-web-security/12-xml-injection-xxe.md) · [XPath injection](01-web-security/13-xpath-injection.md) · [LDAP injection](01-web-security/14-ldap-injection.md) · [HTML injection](01-web-security/15-html-injection.md) · [Server-side template injection (SSTI)](01-web-security/16-ssti.md) · [CRLF injection](01-web-security/17-crlf-injection.md) · [DDL hijacking](01-web-security/18-ddl-hijacking.md) |
| **Browser attacks** | [Cross-site scripting (XSS)](01-web-security/19-cross-site-scripting.md) · [DOM-based XSS](01-web-security/20-dom-based-xss.md) · [Content Security Policy (CSP)](01-web-security/21-content-security-policy.md) · [Dangling markup injection](01-web-security/22-dangling-markup.md) · [Cross-site request forgery (CSRF)](01-web-security/23-csrf.md) · [Clickjacking](01-web-security/24-clickjacking.md) · [Cross-origin resource sharing (CORS)](01-web-security/25-cors.md) · [Prototype pollution](01-web-security/26-prototype-pollution.md) · [WebSocket vulnerabilities](01-web-security/27-websockets.md) |
| **Files and server** | [Directory traversal](01-web-security/28-directory-traversal.md) · [File inclusion (LFI and RFI)](01-web-security/29-file-inclusion.md) · [File upload vulnerabilities](01-web-security/30-file-upload.md) · [Directory listing](01-web-security/31-directory-listing.md) · [Server-side request forgery (SSRF)](01-web-security/32-ssrf.md) · [Insecure deserialization](01-web-security/33-insecure-deserialization.md) · [Buffer overflow](01-web-security/34-buffer-overflow.md) |
| **HTTP and caching** | [Host header injection](01-web-security/35-host-header.md) · [HTTP request smuggling](01-web-security/36-request-smuggling.md) · [Web cache poisoning](01-web-security/37-web-cache-poisoning.md) · [Web cache deception](01-web-security/38-web-cache-deception.md) |
| **Design, setup and data protection** | [Cryptographic failures](01-web-security/39-cryptographic-failures.md) · [How cryptography achieves security](01-web-security/40-how-cryptography-works.md) · [Insecure design](01-web-security/41-insecure-design.md) · [Security misconfiguration](01-web-security/42-security-misconfiguration.md) · [Vulnerable and outdated components](01-web-security/43-outdated-components.md) · [Software and data integrity failures](01-web-security/44-integrity-failures.md) · [Security logging and monitoring failures](01-web-security/45-logging-and-monitoring.md) · [Information disclosure](01-web-security/46-information-disclosure.md) |
| **Reminders** | [Tools and reminders](01-web-security/47-tools-and-reminders.md) |

</details>

<details>
<summary><b>API security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [APIs: basics and testing](02-api-security/01-apis.md) · [Which tool should I use?](02-api-security/02-choose-a-tool.md) |
| **Find and send** | [Postman](02-api-security/03-postman.md) · [Burp Suite for APIs](02-api-security/04-burp-suite.md) · [curl and jq](02-api-security/05-curl-and-jq.md) · [mitmproxy2swagger](02-api-security/06-mitmproxy2swagger.md) · [Kiterunner](02-api-security/07-kiterunner.md) · [ffuf](02-api-security/08-ffuf.md) · [Arjun](02-api-security/09-arjun.md) |
| **Test** | [sj (Swagger Jacker)](02-api-security/10-sj.md) · [jwt_tool](02-api-security/11-jwt-tool.md) · [OWASP ZAP](02-api-security/12-zap.md) · [Nuclei](02-api-security/13-nuclei.md) · [GraphQL tools](02-api-security/14-graphql-tools.md) |

</details>

<details>
<summary><b>Android pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [OWASP Mobile Top 10](03-android-pentesting/01-owasp-mobile-top-10.md) · [Android basics](03-android-pentesting/02-android-basics.md) · [Lab setup](03-android-pentesting/03-lab-setup.md) · [Test checklist](03-android-pentesting/04-test-checklist.md) |
| **Analyze an app** | [Static analysis](03-android-pentesting/05-static-analysis.md) · [Frida and objection](03-android-pentesting/06-frida-and-objection.md) · [Change and rebuild an app](03-android-pentesting/07-change-and-rebuild.md) |
| **Data on the device** | [Insecure data storage](03-android-pentesting/08-insecure-data-storage.md) · [Data leaks](03-android-pentesting/09-data-leaks.md) · [Unsafe manifest settings](03-android-pentesting/10-unsafe-manifest-settings.md) · [Hardcoded secrets and Firebase](03-android-pentesting/11-hardcoded-secrets-and-firebase.md) · [Weak cryptography](03-android-pentesting/12-weak-cryptography.md) |
| **App components** | [Exported activities](03-android-pentesting/13-exported-activities.md) · [Intent weaknesses](03-android-pentesting/14-intents.md) · [Broadcast receivers](03-android-pentesting/15-broadcast-receivers.md) · [Content providers](03-android-pentesting/16-content-providers.md) · [FileProvider exposure](03-android-pentesting/17-fileprovider.md) · [WebView weaknesses](03-android-pentesting/18-webview.md) · [Deep links](03-android-pentesting/19-deep-links.md) |
| **App protections** | [SSL pinning bypass](03-android-pentesting/20-ssl-pinning-bypass.md) · [Root and emulator detection](03-android-pentesting/21-root-and-emulator-detection.md) · [Biometric bypass](03-android-pentesting/22-biometric-bypass.md) · [App integrity](03-android-pentesting/23-app-integrity.md) |
| **More topics** | [Test automation](03-android-pentesting/24-automation.md) · [Malware analysis](03-android-pentesting/25-malware-analysis.md) |

</details>

<details>
<summary><b>iOS pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [iOS basics](04-ios-pentesting/01-ios-basics.md) · [Jailbreaking](04-ios-pentesting/02-jailbreaking.md) · [Lab setup](04-ios-pentesting/03-lab-setup.md) · [Test checklist](04-ios-pentesting/04-test-checklist.md) |
| **Analyze an app** | [Static analysis](04-ios-pentesting/05-static-analysis.md) · [Frida and objection](04-ios-pentesting/06-frida-and-objection.md) |
| **Data on the device** | [Insecure data storage](04-ios-pentesting/07-insecure-data-storage.md) · [Data leaks](04-ios-pentesting/08-data-leaks.md) · [Weak cryptography](04-ios-pentesting/09-weak-cryptography.md) |
| **Network and links** | [Insecure communication](04-ios-pentesting/10-insecure-communication.md) · [SSL pinning bypass](04-ios-pentesting/11-ssl-pinning-bypass.md) · [URL schemes and universal links](04-ios-pentesting/12-url-schemes.md) · [WebView weaknesses](04-ios-pentesting/13-webview.md) |
| **App protections** | [Binary protections](04-ios-pentesting/14-binary-protections.md) · [Jailbreak detection bypass](04-ios-pentesting/15-jailbreak-detection-bypass.md) · [Biometric bypass](04-ios-pentesting/16-biometric-bypass.md) |

</details>

<details>
<summary><b>Windows privilege escalation</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Introduction to Windows privilege escalation](05-windows-privilege-escalation/01-introduction.md) · [Useful tools](05-windows-privilege-escalation/02-useful-tools.md) · [Situational awareness](05-windows-privilege-escalation/03-situational-awareness.md) · [Initial enumeration](05-windows-privilege-escalation/04-initial-enumeration.md) · [Communication with processes](05-windows-privilege-escalation/05-communication-with-processes.md) |
| **User privileges** | [Windows privileges overview](05-windows-privilege-escalation/06-privileges-overview.md) · [SeImpersonate and SeAssignPrimaryToken](05-windows-privilege-escalation/07-seimpersonate.md) · [SeDebugPrivilege](05-windows-privilege-escalation/08-sedebug.md) · [SeTakeOwnershipPrivilege](05-windows-privilege-escalation/09-setakeownership.md) |
| **Privileged groups** | [Windows built-in groups](05-windows-privilege-escalation/10-built-in-groups.md) · [Backup Operators](05-windows-privilege-escalation/11-backup-operators.md) · [Event Log Readers](05-windows-privilege-escalation/12-event-log-readers.md) · [DnsAdmins](05-windows-privilege-escalation/13-dnsadmins.md) · [Hyper-V Administrators](05-windows-privilege-escalation/14-hyper-v-administrators.md) · [Print Operators](05-windows-privilege-escalation/15-print-operators.md) · [Server Operators](05-windows-privilege-escalation/16-server-operators.md) |
| **System weaknesses** | [User Account Control (UAC)](05-windows-privilege-escalation/17-user-account-control.md) · [Weak permissions](05-windows-privilege-escalation/18-weak-permissions.md) · [Kernel exploits](05-windows-privilege-escalation/19-kernel-exploits.md) · [Vulnerable services](05-windows-privilege-escalation/20-vulnerable-services.md) · [DLL injection and hijacking](05-windows-privilege-escalation/21-dll-injection.md) |
| **Credentials** | [Credential hunting](05-windows-privilege-escalation/22-credential-hunting.md) · [Other files](05-windows-privilege-escalation/23-other-files.md) · [Further credential theft](05-windows-privilege-escalation/24-further-credential-theft.md) · [Pillaging](05-windows-privilege-escalation/25-pillaging.md) |
| **Other techniques** | [Citrix breakout](05-windows-privilege-escalation/26-citrix-breakout.md) · [Interacting with users](05-windows-privilege-escalation/27-interacting-with-users.md) · [Miscellaneous techniques](05-windows-privilege-escalation/28-miscellaneous-techniques.md) |
| **Legacy systems** | [Legacy operating systems](05-windows-privilege-escalation/29-legacy-systems.md) · [Windows Server](05-windows-privilege-escalation/30-windows-server.md) · [Windows desktop versions](05-windows-privilege-escalation/31-windows-desktop.md) |
| **Defense** | [Windows hardening](05-windows-privilege-escalation/32-hardening.md) |

</details>

<details>
<summary><b>Active Directory</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Active Directory basics](06-active-directory/01-ad-basics.md) · [Tools](06-active-directory/02-tools.md) · [Red team basics](06-active-directory/03-red-team-basics.md) · [External reconnaissance](06-active-directory/04-external-reconnaissance.md) · [Initial enumeration](06-active-directory/05-initial-enumeration.md) |
| **First access** | [LLMNR and NBT-NS poisoning](06-active-directory/06-llmnr-poisoning.md) · [Password spraying](06-active-directory/07-password-spraying.md) |
| **Enumeration** | [Security controls](06-active-directory/08-security-controls.md) · [Credentialed enumeration](06-active-directory/09-credentialed-enumeration.md) · [PowerView reference](06-active-directory/10-powerview-reference.md) · [Living off the land: built-in tools and LDAP filters](06-active-directory/11-built-in-tools.md) |
| **Kerberos** | [How Kerberos works](06-active-directory/12-kerberos-explained.md) · [Kerberoasting](06-active-directory/13-kerberoasting.md) · [AS-REP roasting](06-active-directory/14-as-rep-roasting.md) · [Ticket and hash attacks](06-active-directory/15-ticket-attacks.md) · [Kerberos delegation](06-active-directory/16-kerberos-delegation.md) |
| **Permissions** | [ACL abuse: weak object permissions](06-active-directory/17-acl-abuse.md) · [DCSync](06-active-directory/18-dcsync.md) |
| **Lateral movement** | [Privileged access: RDP, WinRM and SQL Server](06-active-directory/19-privileged-access.md) · [Kerberos double hop problem](06-active-directory/20-double-hop.md) · [Example attack path](06-active-directory/21-attack-path.md) |
| **Vulnerabilities and misconfigurations** | [Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam](06-active-directory/22-recent-vulnerabilities.md) · [Miscellaneous misconfigurations](06-active-directory/23-misconfigurations.md) · [Group Policy abuse](06-active-directory/24-gpo-abuse.md) |
| **Domain trusts** | [Domain trusts](06-active-directory/25-trusts.md) · [Child to parent domain](06-active-directory/26-child-to-parent.md) · [Cross-forest attacks](06-active-directory/27-cross-forest.md) |
| **Defense** | [Active Directory hardening](06-active-directory/28-hardening.md) · [Active Directory auditing](06-active-directory/29-auditing.md) |

</details>

<details>
<summary><b>Network pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Methodology and checklist](07-network-pentesting/01-methodology.md) |
| **Scanning with Nmap** | [Nmap: host discovery](07-network-pentesting/02-nmap-host-discovery.md) · [Nmap: port scanning](07-network-pentesting/03-nmap-port-scanning.md) · [Nmap: services, scripts and output](07-network-pentesting/04-nmap-services-scripts.md) · [Nmap: performance and firewalls](07-network-pentesting/05-nmap-performance-firewalls.md) |
| **Footprinting** | [External information gathering](07-network-pentesting/06-external-recon.md) · [FTP and TFTP (21, 69)](07-network-pentesting/07-ftp-tftp.md) · [SMB (139, 445)](07-network-pentesting/08-smb.md) · [NFS and Rsync (111, 2049, 873)](07-network-pentesting/09-nfs-rsync.md) · [DNS (53)](07-network-pentesting/10-dns.md) · [Mail services (25, 110, 143, 993, 995)](07-network-pentesting/11-mail-services.md) · [SNMP (161, 162)](07-network-pentesting/12-snmp.md) · [Databases (1433, 1521, 3306)](07-network-pentesting/13-databases.md) · [IPMI (623)](07-network-pentesting/14-ipmi.md) · [Remote administration services](07-network-pentesting/15-remote-administration.md) |
| **File transfers** | [File transfer: Windows](07-network-pentesting/16-file-transfer-windows.md) · [File transfer: Linux and code](07-network-pentesting/17-file-transfer-linux.md) · [File transfer: protection and detection](07-network-pentesting/18-file-transfer-protection.md) |
| **Metasploit** | [Metasploit: basics](07-network-pentesting/19-metasploit-basics.md) · [Metasploit: payloads and handlers](07-network-pentesting/20-metasploit-payloads.md) · [Metasploit: sessions and database](07-network-pentesting/21-metasploit-sessions.md) |
| **Pivoting** | [Pivoting and port forwarding](07-network-pentesting/22-pivoting.md) · [Linux host review](07-network-pentesting/23-linux-host-review.md) |

</details>

<details>
<summary><b>Cloud security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [AWS access and credentials](08-cloud-security/01-aws-access.md) · [IAM basics](08-cloud-security/02-iam-basics.md) |
| **Testing** | [IAM enumeration](08-cloud-security/03-iam-enumeration.md) · [Policy version privilege escalation](08-cloud-security/04-iam-policy-versions.md) |
| **Defense** | [AWS IAM hardening](08-cloud-security/05-aws-hardening.md) |

</details>

> [!IMPORTANT]
> For learning and authorized testing only. Test systems you own or have written permission to test.

## Getting started

| Goal | Start with |
|---|---|
| Learn the basics | [OWASP Top 10 at a glance](01-web-security/01-owasp-top-10.md), then [Basics and key terms](01-web-security/02-basics.md) |
| Do your first lab | [Broken access control](01-web-security/03-broken-access-control.md) |
| Find a topic by severity, CWE or OWASP category | [Vulnerability index](vulnerability-index.md) |
| Prepare remediation advice | The topic page, then the **Mitigation** section |
| Test an API | [Which tool should I use?](02-api-security/02-choose-a-tool.md) |
| Test an Android app | [Android test checklist](03-android-pentesting/04-test-checklist.md) |
| Test an iOS app | [iOS test checklist](04-ios-pentesting/04-test-checklist.md) |
| Check a Windows host | [Situational awareness](05-windows-privilege-escalation/03-situational-awareness.md) |
| Test Active Directory | [Active Directory basics](06-active-directory/01-ad-basics.md) |
| Test a network | [Methodology and checklist](07-network-pentesting/01-methodology.md) |
| Review AWS permissions | [IAM enumeration](08-cloud-security/03-iam-enumeration.md) |
| Find a command | [SQLMap and SQL injection commands](01-web-security/09-sqlmap-and-sqli.md) |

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
