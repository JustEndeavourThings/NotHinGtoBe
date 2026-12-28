[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Information disclosure

| Reference | Details |
|---|---|
| **Summary** | The application reveals technical or sensitive information unintentionally. |
| **Impact** | Disclosure of credentials or technical details that support further attacks. |
| **Typical severity** | Low to High |
| **CWE** | [CWE-200](https://cwe.mitre.org/data/definitions/200.html), [CWE-209](https://cwe.mitre.org/data/definitions/209.html), [CWE-540](https://cwe.mitre.org/data/definitions/540.html) |
| **OWASP Top 10 (2025)** | A01 Broken Access Control |
| **Where to test** | Error messages, comments, `robots.txt`, backup files, `.git`, debug pages |
| **Tools** | Burp Suite, ffuf |
| **Remediation** | Return generic error messages and remove debug content from production. |
| **Practice** | 5 step-by-step labs |

**On this page:** [Description](#description) · [Causes](#causes) · [Impact](#impact) · [Labs](#labs) · [Mitigation](#mitigation)

## Description

A website unintentionally reveals sensitive information.

## Causes

- Internal content left in public pages
- Insecure settings
- Flawed design

## Impact

- **Direct:** passwords, keys or personal data are exposed.
- **Indirect:** version numbers and source code help an attacker find the next weakness.
- How serious it is depends on what can be done with the information.

## Labs

Select a lab to open its steps.

<details>
<summary><b>Lab 1: Error messages</b></summary>

**Goal:** Find the version of the framework.

**Method:** Unexpected input triggers a detailed error message.

**Steps**

1. Open a product and send the request to Repeater.
2. Change `productId=1` to `productId=abcd`.
3. The error shows a long trace with the name and version of Apache Struts. Submit the version.

</details>

<details>
<summary><b>Lab 2: Debug page</b></summary>

**Goal:** Find the secret key.

**Method:** An HTML comment discloses the address of a debug page.

**Steps**

1. Look for comments in the home page's source, or use Burp's **Discover content**.
2. Open the page found under `/cgi-bin`, `phpinfo.php`.
3. Find `SECRET_KEY` and submit it.

</details>

<details>
<summary><b>Lab 3: Backup files</b></summary>

**Goal:** Find the database password.

**Method:** `robots.txt` discloses a folder that contains backup files.

**Steps**

1. Open `/robots.txt`. It names `/backup`.
2. Open `/backup` and then the backup of the source code.
3. Find the database password in the code and submit it.

</details>

<details>
<summary><b>Lab 4: Authentication bypass with a hidden header</b></summary>

**Goal:** Open the admin panel and delete `carlos`.

**Method:** The `TRACE` method returns the request, including a header added by the front end.

**Steps**

1. Open `/admin`. It is only for local users.
2. Send the request with the method `TRACE`. The reply shows `X-Custom-IP-Authorization` with your IP address.
3. In Burp's **Match and replace**, add this header to every request:

```http
X-Custom-IP-Authorization: 127.0.0.1
```

4. Open the home page, then the admin panel, and delete `carlos`.

</details>

<details>
<summary><b>Lab 5: Version control history</b></summary>

**Goal:** Find the administrator's password and delete `carlos`.

**Method:** The `.git` folder contains earlier versions, including one with the password.

**Steps**

1. Check that `/.git` is accessible and download it:

```bash
wget -r https://YOUR-LAB-ID.web-security-academy.net/.git/
```

2. In the downloaded folder, view the history:

```bash
git log -p
```

3. One change removed the admin password from `admin.conf`. The old line is still there.
4. Log in as `administrator` and delete `carlos`.

</details>

## Mitigation

- Show users general errors and keep the details in private logs.
- Turn off debug pages and methods such as `TRACE` in production.
- Remove comments, backups and `.git` folders before release.
- Don't put secrets in code. If one leaks, replace it.
- Don't rely on `robots.txt` to hide anything.

---

Previous: [Security logging and monitoring failures](45-logging-and-monitoring.md) | Next: [Tools and reminders](47-tools-and-reminders.md)
