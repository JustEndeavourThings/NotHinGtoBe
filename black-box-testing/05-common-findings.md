[Home](../README.md) / [Black box testing](README.md)

# 5. Common findings and severity

> **In plain words:** What each finding means, how serious it is and how to fix it.

**On this page:** [Overview](#overview) · [1. Certificate validation](#1-certificate-validation) · [2. Clickjacking](#2-clickjacking) · [3. crossdomain.xml](#3-crossdomainxml) · [4. Directory traversal](#4-directory-traversal) · [5. Improper error handling](#5-improper-error-handling) · [6. HTTP methods](#6-http-methods) · [7. Missing HttpOnly and Secure flags](#7-missing-httponly-and-secure-flags) · [8. Site available over HTTP](#8-site-available-over-http) · [9. Missing security headers](#9-missing-security-headers) · [10. robots.txt](#10-robotstxt) · [11. Server banner disclosure](#11-server-banner-disclosure) · [12. sitemap.xml](#12-sitemapxml) · [13. Sweet32](#13-sweet32) · [14. SSRF](#14-ssrf) · [15. Host header injection](#15-host-header-injection)

> The severity levels are my working guide. Always rate a finding by its real impact on the system you are testing.

## Overview

| Finding | Usual severity |
|---|---|
| Certificate validation | High to critical |
| Clickjacking | Medium to high |
| `crossdomain.xml` | High to critical |
| Directory traversal | Depends on the files exposed |
| Improper error handling | Medium to high |
| HTTP methods | Medium to critical |
| Missing cookie flags | High |
| Site available over HTTP | High |
| Missing security headers | Critical in my notes, usually lower without a working attack |
| `robots.txt` | Low |
| Server banner | Informational to critical |
| `sitemap.xml` | Informational to critical |
| Sweet32 | Medium |
| SSRF | High to critical |
| Host header injection | Medium |

## 1. Certificate validation

- **Severity:** high to critical on public apps, critical on financial apps.
- **Impact:** man-in-the-middle attacks, spoofing and intercepted data.
- **Mitigation:** renew certificates automatically, enforce HSTS and monitor regularly.

## 2. Clickjacking

- **Severity:** high if it allows account takeover or payments. Medium for small actions, such as social media likes.
- **Mitigation:** set one of these:

```http
X-Frame-Options: DENY
Content-Security-Policy: frame-ancestors 'none';
Content-Security-Policy: frame-ancestors 'self';
```

## 3. crossdomain.xml

- **What it is:** a file that let old clients such as Flash, Adobe AIR and Silverlight use data across domains.
- **Severity:** high if it allows a limited group of domains, critical if it allows all.
- **Mitigation:** the same as for [security misconfiguration](../owasp/05-security-misconfiguration.md). Remove the file if nothing needs it.

## 4. Directory traversal

- **Impact:** exposed code, data, back-end passwords and system files.
- **Mitigation:** least privilege, restricted file permissions and a WAF.

## 5. Improper error handling

- **Severity:** high for database errors, medium if usernames are shown.
- **Mitigation:** validate input, handle exceptions and add headers:

```http
X-Content-Type-Options: nosniff
Content-Security-Policy: default-src 'self'
```

## 6. HTTP methods

- **Severity:** critical if `PUT` or `DELETE` can be misused, medium if `OPTIONS` lists all methods.
- **Mitigation:** allow only the methods you need, and require authentication and authorization. For CORS:

```http
Access-Control-Allow-Methods: GET, POST
```

## 7. Missing HttpOnly and Secure flags

- **Severity:** high.
- **Impact:** session hijacking, man-in-the-middle attacks and stolen cookies that avoid 2FA.
- **Mitigation:**

```http
Set-Cookie: sessionid=EXAMPLE; Secure; HttpOnly; SameSite=Lax
```

## 8. Site available over HTTP

- **Severity:** high. Traffic between the browser and server is not encrypted.
- **Impact:** account takeover, identity theft, phishing, injected malware and man-in-the-middle attacks.
- **Mitigation:** enforce HTTPS and enable HSTS.

## 9. Missing security headers

- **Impact:** less protection against XSS, MIME sniffing, clickjacking and data exposure.
- **Mitigation:** add the headers.

## 10. robots.txt

- **Severity:** low. See [Information gathering](01-information-gathering.md).

## 11. Server banner disclosure

| Scenario | CVSS score | Risk |
|---|---|---|
| Basic server version | 3.7-4.3 (low to medium) | Informational |
| Version with known flaws | 6.5-8.2 (medium to high) | Larger attack surface |
| Full stack (OS, middleware, versions) | 7.4-8.5 (high) | Easier targeted attacks |
| Cloud metadata service exposed | 9.0+ (critical) | Cloud takeover |

## 12. sitemap.xml

| Scenario | Severity | CVSS score | Possible impact |
|---|---|---|---|
| Normal public sitemap | Informational | 0.1-2.0 | Normal search engine use |
| Hidden or admin paths | Medium | 4.3-5.5 | Larger attack surface |
| Development or UAT addresses | High | 6.5-7.4 | Pre-production systems at risk |
| Sensitive endpoints | High to critical | 7.5-8.5+ | API or admin portal found |
| Dynamic sitemap with time stamps | Medium | 5.3-6.1 | Activity patterns visible |

## 13. Sweet32

- **What it is:** an attack on old 64-bit block ciphers such as 3DES.
- **Severity:** medium.
- **Impact:** session hijacking and decrypted sensitive data.
- **Mitigation:** use TLS 1.2 or 1.3 and disable 3DES.

## 14. SSRF

- **Severity:** high to critical. High if it can read local files.
- **Mitigation:** validate input, limit outgoing connections, monitor and test regularly.

## 15. Host header injection

- **Severity:** medium.
- **Impact:** redirects to harmful sites, bypassed authentication, access to internal systems, cache poisoning and phishing.
- **Mitigation:** *not written in my notes.* The usual fix is to accept only known host names and to build links from a fixed setting. See [Host header injection](../nothing-much/09-host-header.md).

*My original list also has a few empty numbers and an item named only "php.php".*

---

Previous: [4. Login and logic checklist](04-login-and-logic-checklist.md) | Next: [6. Payloads and test cases](06-payloads-and-test-cases.md)
