[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# Information disclosure

> **In plain words:** The site gives away details it should keep private.

Sometimes you don't need to break in. You just listen. Websites talk too much: in errors, in backups, in forgotten folders. Get comfortable and take notes.

**On this page:** [What it is](#what-it-is) · [Causes](#causes) · [Impact](#impact) · [Labs](#labs) · [Mitigation](#mitigation)

<details>
<summary><b>Jump to a lab (5)</b></summary>

1. [Error messages](#lab-error-messages)
2. [Debug page](#lab-debug-page)
3. [Backup files](#lab-backup-files)
4. [Authentication bypass with a hidden header](#lab-authentication-bypass-with-a-hidden-header)
5. [Version control history](#lab-version-control-history)

</details>

## What it is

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

### Lab: Error messages

**Goal:** Find the version of the framework.

**Method:** Send something unexpected and read the complaint.

**Steps**

1. Open a product and send the request to Repeater.
2. Change `productId=1` to `productId=abcd`.
3. The error shows a long trace with the name and version of Apache Struts. Submit the version.

### Lab: Debug page

**Goal:** Find the secret key.

**Method:** A comment in the HTML points to a forgotten debug page.

**Steps**

1. Look for comments in the home page's source, or use Burp's **Discover content**.
2. Open the page found under `/cgi-bin`, `phpinfo.php`.
3. Find `SECRET_KEY` and submit it.

### Lab: Backup files

**Goal:** Find the database password.

**Method:** `robots.txt` tells search engines to stay away from a folder, so we go straight there.

**Steps**

1. Open `/robots.txt`. It names `/backup`.
2. Open `/backup` and then the backup of the source code.
3. Find the database password in the code and submit it.

### Lab: Authentication bypass with a hidden header

**Goal:** Open the admin panel and delete `carlos`.

**Method:** `TRACE` makes the server repeat your request, including a header that the front end added.

**Steps**

1. Open `/admin`. It is only for local users.
2. Send the request with the method `TRACE`. The reply shows `X-Custom-IP-Authorization` with your IP address.
3. In Burp's **Match and replace**, add this header to every request:

```http
X-Custom-IP-Authorization: 127.0.0.1
```

4. Open the home page, then the admin panel, and delete `carlos`.

### Lab: Version control history

**Goal:** Find the administrator's password and delete `carlos`.

**Method:** The `.git` folder contains every old version, including the one with the password.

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

## Mitigation

- Show users general errors and keep the details in private logs.
- Turn off debug pages and methods such as `TRACE` in production.
- Remove comments, backups and `.git` folders before release.
- Don't put secrets in code. If one leaks, replace it.
- Don't rely on `robots.txt` to hide anything.

---

Previous: [Security logging and monitoring failures](45-logging-and-monitoring.md) | Next: [APIs: basics and testing](47-apis.md)
