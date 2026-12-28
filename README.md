![NotHinGtoBe: web, mobile, network and cloud penetration testing notes](assets/banner.svg)

**[Contents](#contents)** · **[Getting started](#getting-started)** · **[Vulnerability index](vulnerability-index.md)** · **[About the author](#about-the-author)** · **[How to use these notes](#how-to-use-these-notes)** · **[Sources](#sources)**

A structured reference for penetration testing of web applications, APIs, mobile apps, networks, Windows, Active Directory and AWS. Each topic explains the weakness, its impact, how to test for it and how to fix it, in clear and simple English.

## Contents

| Area | What it covers | Pages | Practice |
|---|---|---|---|
| **[Web security](web-security/README.md)** | Vulnerabilities in websites, with labs and fixes | 47 | 211 labs |
| **[API security](api-security/README.md)** | API basics, labs and guides for testing tools | 14 | 3 labs, 12 tools |
| **[Android pentesting](android-pentesting/README.md)** | Static and dynamic testing of Android apps | 25 | 76 tests |
| **[iOS pentesting](ios-pentesting/README.md)** | Static and dynamic testing of iPhone and iPad apps | 16 | 40 tests |
| **[Network pentesting](network-pentesting/README.md)** | Scanning, service footprinting, file transfers, Metasploit and pivoting | 23 | 71 tests |
| **[Windows privilege escalation](windows-privilege-escalation/README.md)** | Checks that show whether a normal user can gain full control of a Windows host | 32 | 71 tests |
| **[Active Directory](active-directory/README.md)** | Enumeration, attacks and defense of Windows domains | 29 | 67 tests |
| **[Cloud security](cloud-security/README.md)** | AWS identity and access management (IAM): access, enumeration, privilege escalation and hardening | 5 | 5 tests |

Select an area to see its topics:

<details>
<summary><b>Web security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [OWASP Top 10 at a glance](web-security/01-owasp-top-10.md) · [Basics and key terms](web-security/02-basics.md) |
| **Access and login** | [Broken access control](web-security/03-broken-access-control.md) · [Authentication vulnerabilities](web-security/04-authentication.md) · [JWT attacks](web-security/05-jwt.md) · [Business logic vulnerabilities](web-security/06-business-logic.md) · [Race conditions](web-security/07-race-conditions.md) |
| **Injection** | [SQL injection](web-security/08-sql-injection.md) · [SQLMap and SQL injection commands](web-security/09-sqlmap-and-sqli.md) · [NoSQL injection](web-security/10-nosql-injection.md) · [OS command injection](web-security/11-os-command-injection.md) · [XML injection and XXE](web-security/12-xml-injection-xxe.md) · [XPath injection](web-security/13-xpath-injection.md) · [LDAP injection](web-security/14-ldap-injection.md) · [HTML injection](web-security/15-html-injection.md) · [Server-side template injection (SSTI)](web-security/16-ssti.md) · [CRLF injection](web-security/17-crlf-injection.md) · [DDL hijacking](web-security/18-ddl-hijacking.md) |
| **Browser attacks** | [Cross-site scripting (XSS)](web-security/19-cross-site-scripting.md) · [DOM-based XSS](web-security/20-dom-based-xss.md) · [Content Security Policy (CSP)](web-security/21-content-security-policy.md) · [Dangling markup injection](web-security/22-dangling-markup.md) · [Cross-site request forgery (CSRF)](web-security/23-csrf.md) · [Clickjacking](web-security/24-clickjacking.md) · [Cross-origin resource sharing (CORS)](web-security/25-cors.md) · [Prototype pollution](web-security/26-prototype-pollution.md) · [WebSocket vulnerabilities](web-security/27-websockets.md) |
| **Files and server** | [Directory traversal](web-security/28-directory-traversal.md) · [File inclusion (LFI and RFI)](web-security/29-file-inclusion.md) · [File upload vulnerabilities](web-security/30-file-upload.md) · [Directory listing](web-security/31-directory-listing.md) · [Server-side request forgery (SSRF)](web-security/32-ssrf.md) · [Insecure deserialization](web-security/33-insecure-deserialization.md) · [Buffer overflow](web-security/34-buffer-overflow.md) |
| **HTTP and caching** | [Host header injection](web-security/35-host-header.md) · [HTTP request smuggling](web-security/36-request-smuggling.md) · [Web cache poisoning](web-security/37-web-cache-poisoning.md) · [Web cache deception](web-security/38-web-cache-deception.md) |
| **Design, setup and data protection** | [Cryptographic failures](web-security/39-cryptographic-failures.md) · [How cryptography achieves security](web-security/40-how-cryptography-works.md) · [Insecure design](web-security/41-insecure-design.md) · [Security misconfiguration](web-security/42-security-misconfiguration.md) · [Vulnerable and outdated components](web-security/43-outdated-components.md) · [Software and data integrity failures](web-security/44-integrity-failures.md) · [Security logging and monitoring failures](web-security/45-logging-and-monitoring.md) · [Information disclosure](web-security/46-information-disclosure.md) |
| **Reminders** | [Tools and reminders](web-security/47-tools-and-reminders.md) |

</details>

<details>
<summary><b>API security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [APIs: basics and testing](api-security/01-apis.md) · [Which tool should I use?](api-security/02-choose-a-tool.md) |
| **Find and send** | [Postman](api-security/03-postman.md) · [Burp Suite for APIs](api-security/04-burp-suite.md) · [curl and jq](api-security/05-curl-and-jq.md) · [mitmproxy2swagger](api-security/06-mitmproxy2swagger.md) · [Kiterunner](api-security/07-kiterunner.md) · [ffuf](api-security/08-ffuf.md) · [Arjun](api-security/09-arjun.md) |
| **Test** | [sj (Swagger Jacker)](api-security/10-sj.md) · [jwt_tool](api-security/11-jwt-tool.md) · [OWASP ZAP](api-security/12-zap.md) · [Nuclei](api-security/13-nuclei.md) · [GraphQL tools](api-security/14-graphql-tools.md) |

</details>

<details>
<summary><b>Android pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [OWASP Mobile Top 10](android-pentesting/01-owasp-mobile-top-10.md) · [Android basics](android-pentesting/02-android-basics.md) · [Lab setup](android-pentesting/03-lab-setup.md) · [Test checklist](android-pentesting/04-test-checklist.md) |
| **Analyze an app** | [Static analysis](android-pentesting/05-static-analysis.md) · [Frida and objection](android-pentesting/06-frida-and-objection.md) · [Change and rebuild an app](android-pentesting/07-change-and-rebuild.md) |
| **Data on the device** | [Insecure data storage](android-pentesting/08-insecure-data-storage.md) · [Data leaks](android-pentesting/09-data-leaks.md) · [Unsafe manifest settings](android-pentesting/10-unsafe-manifest-settings.md) · [Hardcoded secrets and Firebase](android-pentesting/11-hardcoded-secrets-and-firebase.md) · [Weak cryptography](android-pentesting/12-weak-cryptography.md) |
| **App components** | [Exported activities](android-pentesting/13-exported-activities.md) · [Intent weaknesses](android-pentesting/14-intents.md) · [Broadcast receivers](android-pentesting/15-broadcast-receivers.md) · [Content providers](android-pentesting/16-content-providers.md) · [FileProvider exposure](android-pentesting/17-fileprovider.md) · [WebView weaknesses](android-pentesting/18-webview.md) · [Deep links](android-pentesting/19-deep-links.md) |
| **App protections** | [SSL pinning bypass](android-pentesting/20-ssl-pinning-bypass.md) · [Root and emulator detection](android-pentesting/21-root-and-emulator-detection.md) · [Biometric bypass](android-pentesting/22-biometric-bypass.md) · [App integrity](android-pentesting/23-app-integrity.md) |
| **More topics** | [Test automation](android-pentesting/24-automation.md) · [Malware analysis](android-pentesting/25-malware-analysis.md) |

</details>

<details>
<summary><b>iOS pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [iOS basics](ios-pentesting/01-ios-basics.md) · [Jailbreaking](ios-pentesting/02-jailbreaking.md) · [Lab setup](ios-pentesting/03-lab-setup.md) · [Test checklist](ios-pentesting/04-test-checklist.md) |
| **Analyze an app** | [Static analysis](ios-pentesting/05-static-analysis.md) · [Frida and objection](ios-pentesting/06-frida-and-objection.md) |
| **Data on the device** | [Insecure data storage](ios-pentesting/07-insecure-data-storage.md) · [Data leaks](ios-pentesting/08-data-leaks.md) · [Weak cryptography](ios-pentesting/09-weak-cryptography.md) |
| **Network and links** | [Insecure communication](ios-pentesting/10-insecure-communication.md) · [SSL pinning bypass](ios-pentesting/11-ssl-pinning-bypass.md) · [URL schemes and universal links](ios-pentesting/12-url-schemes.md) · [WebView weaknesses](ios-pentesting/13-webview.md) |
| **App protections** | [Binary protections](ios-pentesting/14-binary-protections.md) · [Jailbreak detection bypass](ios-pentesting/15-jailbreak-detection-bypass.md) · [Biometric bypass](ios-pentesting/16-biometric-bypass.md) |

</details>

<details>
<summary><b>Network pentesting</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Methodology and checklist](network-pentesting/01-methodology.md) |
| **Scanning with Nmap** | [Nmap: host discovery](network-pentesting/02-nmap-host-discovery.md) · [Nmap: port scanning](network-pentesting/03-nmap-port-scanning.md) · [Nmap: services, scripts and output](network-pentesting/04-nmap-services-scripts.md) · [Nmap: performance and firewalls](network-pentesting/05-nmap-performance-firewalls.md) |
| **Footprinting** | [External information gathering](network-pentesting/06-external-recon.md) · [FTP and TFTP (21, 69)](network-pentesting/07-ftp-tftp.md) · [SMB (139, 445)](network-pentesting/08-smb.md) · [NFS and Rsync (111, 2049, 873)](network-pentesting/09-nfs-rsync.md) · [DNS (53)](network-pentesting/10-dns.md) · [Mail services (25, 110, 143, 993, 995)](network-pentesting/11-mail-services.md) · [SNMP (161, 162)](network-pentesting/12-snmp.md) · [Databases (1433, 1521, 3306)](network-pentesting/13-databases.md) · [IPMI (623)](network-pentesting/14-ipmi.md) · [Remote administration services](network-pentesting/15-remote-administration.md) |
| **File transfers** | [File transfer: Windows](network-pentesting/16-file-transfer-windows.md) · [File transfer: Linux and code](network-pentesting/17-file-transfer-linux.md) · [File transfer: protection and detection](network-pentesting/18-file-transfer-protection.md) |
| **Metasploit** | [Metasploit: basics](network-pentesting/19-metasploit-basics.md) · [Metasploit: payloads and handlers](network-pentesting/20-metasploit-payloads.md) · [Metasploit: sessions and database](network-pentesting/21-metasploit-sessions.md) |
| **Pivoting** | [Pivoting and port forwarding](network-pentesting/22-pivoting.md) · [Linux host review](network-pentesting/23-linux-host-review.md) |

</details>

<details>
<summary><b>Windows privilege escalation</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Introduction to Windows privilege escalation](windows-privilege-escalation/01-introduction.md) · [Useful tools](windows-privilege-escalation/02-useful-tools.md) · [Situational awareness](windows-privilege-escalation/03-situational-awareness.md) · [Initial enumeration](windows-privilege-escalation/04-initial-enumeration.md) · [Communication with processes](windows-privilege-escalation/05-communication-with-processes.md) |
| **User privileges** | [Windows privileges overview](windows-privilege-escalation/06-privileges-overview.md) · [SeImpersonate and SeAssignPrimaryToken](windows-privilege-escalation/07-seimpersonate.md) · [SeDebugPrivilege](windows-privilege-escalation/08-sedebug.md) · [SeTakeOwnershipPrivilege](windows-privilege-escalation/09-setakeownership.md) |
| **Privileged groups** | [Windows built-in groups](windows-privilege-escalation/10-built-in-groups.md) · [Backup Operators](windows-privilege-escalation/11-backup-operators.md) · [Event Log Readers](windows-privilege-escalation/12-event-log-readers.md) · [DnsAdmins](windows-privilege-escalation/13-dnsadmins.md) · [Hyper-V Administrators](windows-privilege-escalation/14-hyper-v-administrators.md) · [Print Operators](windows-privilege-escalation/15-print-operators.md) · [Server Operators](windows-privilege-escalation/16-server-operators.md) |
| **System weaknesses** | [User Account Control (UAC)](windows-privilege-escalation/17-user-account-control.md) · [Weak permissions](windows-privilege-escalation/18-weak-permissions.md) · [Kernel exploits](windows-privilege-escalation/19-kernel-exploits.md) · [Vulnerable services](windows-privilege-escalation/20-vulnerable-services.md) · [DLL injection and hijacking](windows-privilege-escalation/21-dll-injection.md) |
| **Credentials** | [Credential hunting](windows-privilege-escalation/22-credential-hunting.md) · [Other files](windows-privilege-escalation/23-other-files.md) · [Further credential theft](windows-privilege-escalation/24-further-credential-theft.md) · [Pillaging](windows-privilege-escalation/25-pillaging.md) |
| **Other techniques** | [Citrix breakout](windows-privilege-escalation/26-citrix-breakout.md) · [Interacting with users](windows-privilege-escalation/27-interacting-with-users.md) · [Miscellaneous techniques](windows-privilege-escalation/28-miscellaneous-techniques.md) |
| **Legacy systems** | [Legacy operating systems](windows-privilege-escalation/29-legacy-systems.md) · [Windows Server](windows-privilege-escalation/30-windows-server.md) · [Windows desktop versions](windows-privilege-escalation/31-windows-desktop.md) |
| **Defense** | [Windows hardening](windows-privilege-escalation/32-hardening.md) |

</details>

<details>
<summary><b>Active Directory</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [Active Directory basics](active-directory/01-ad-basics.md) · [Tools](active-directory/02-tools.md) · [Red team basics](active-directory/03-red-team-basics.md) · [External reconnaissance](active-directory/04-external-reconnaissance.md) · [Initial enumeration](active-directory/05-initial-enumeration.md) |
| **First access** | [LLMNR and NBT-NS poisoning](active-directory/06-llmnr-poisoning.md) · [Password spraying](active-directory/07-password-spraying.md) |
| **Enumeration** | [Security controls](active-directory/08-security-controls.md) · [Credentialed enumeration](active-directory/09-credentialed-enumeration.md) · [PowerView reference](active-directory/10-powerview-reference.md) · [Living off the land: built-in tools and LDAP filters](active-directory/11-built-in-tools.md) |
| **Kerberos** | [How Kerberos works](active-directory/12-kerberos-explained.md) · [Kerberoasting](active-directory/13-kerberoasting.md) · [AS-REP roasting](active-directory/14-as-rep-roasting.md) · [Ticket and hash attacks](active-directory/15-ticket-attacks.md) · [Kerberos delegation](active-directory/16-kerberos-delegation.md) |
| **Permissions** | [ACL abuse: weak object permissions](active-directory/17-acl-abuse.md) · [DCSync](active-directory/18-dcsync.md) |
| **Lateral movement** | [Privileged access: RDP, WinRM and SQL Server](active-directory/19-privileged-access.md) · [Kerberos double hop problem](active-directory/20-double-hop.md) · [Example attack path](active-directory/21-attack-path.md) |
| **Vulnerabilities and misconfigurations** | [Bleeding edge vulnerabilities: noPac, PrintNightmare and PetitPotam](active-directory/22-recent-vulnerabilities.md) · [Miscellaneous misconfigurations](active-directory/23-misconfigurations.md) · [Group Policy abuse](active-directory/24-gpo-abuse.md) |
| **Domain trusts** | [Domain trusts](active-directory/25-trusts.md) · [Child to parent domain](active-directory/26-child-to-parent.md) · [Cross-forest attacks](active-directory/27-cross-forest.md) |
| **Defense** | [Active Directory hardening](active-directory/28-hardening.md) · [Active Directory auditing](active-directory/29-auditing.md) |

</details>

<details>
<summary><b>Cloud security</b></summary>

| Group | Topics |
|---|---|
| **Start here** | [AWS access and credentials](cloud-security/01-aws-access.md) · [IAM basics](cloud-security/02-iam-basics.md) |
| **Testing** | [IAM enumeration](cloud-security/03-iam-enumeration.md) · [Policy version privilege escalation](cloud-security/04-iam-policy-versions.md) |
| **Defense** | [AWS IAM hardening](cloud-security/05-aws-hardening.md) |

</details>

> [!IMPORTANT]
> For learning and authorized testing only. Test systems you own or have written permission to test.

## Getting started

| Goal | Start with |
|---|---|
| Learn the basics | [OWASP Top 10 at a glance](web-security/01-owasp-top-10.md), then [Basics and key terms](web-security/02-basics.md) |
| Do your first lab | [Broken access control](web-security/03-broken-access-control.md) |
| Find a topic by severity, CWE or OWASP category | [Vulnerability index](vulnerability-index.md) |
| Prepare remediation advice | The topic page, then the **Mitigation** section |
| Test an API | [Which tool should I use?](api-security/02-choose-a-tool.md) |
| Test an Android app | [Android test checklist](android-pentesting/04-test-checklist.md) |
| Test an iOS app | [iOS test checklist](ios-pentesting/04-test-checklist.md) |
| Test a network | [Methodology and checklist](network-pentesting/01-methodology.md) |
| Check a Windows host | [Situational awareness](windows-privilege-escalation/03-situational-awareness.md) |
| Test Active Directory | [Active Directory basics](active-directory/01-ad-basics.md) |
| Review AWS permissions | [IAM enumeration](cloud-security/03-iam-enumeration.md) |
| Find a command | [SQLMap and SQL injection commands](web-security/09-sqlmap-and-sqli.md) |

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
