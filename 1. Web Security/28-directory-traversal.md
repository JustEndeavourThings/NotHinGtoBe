[Home](../README.md) / [Web security](README.md) / Files and server

# Directory traversal

| Reference | Details |
|---|---|
| **Summary** | Manipulated file paths give access to files outside the intended folder. |
| **Impact** | Disclosure of credentials, configuration and source code. |
| **Typical severity** | High |
| **CWE** | [CWE-22](https://cwe.mitre.org/data/definitions/22.html) |
| **OWASP Top 10 (2025)** | A01 Broken Access Control |
| **Where to test** | File and image parameters, download functions, archive extraction |
| **Tools** | Burp Suite, ffuf |
| **Remediation** | Avoid user input in file paths. Otherwise, resolve the path and confirm that it stays in the intended folder. |
| **Practice** | 6 step-by-step labs |

**On this page:** [Description](#description) · [Impact](#impact) · [How it works](#how-it-works) · [Types](#types) · [Labs](#labs) · [Mitigation](#mitigation)

## Description

Directory traversal, also called path traversal, uses sequences such as `../` to leave the intended folder. It can expose:

- Application code and data
- Passwords for back-end systems
- Sensitive operating system files

## Impact

- Disclosure of passwords, keys and source code.
- Disclosure of technical details that support further attacks.
- Possible server compromise if files can also be written.

## How it works

1. A page loads an image by name: `/loadImage?filename=218.png`
2. The server reads `/var/www/images/218.png`.
3. The attacker asks for `/loadImage?filename=../../../etc/passwd`.
4. The server reads `/var/www/images/../../../etc/passwd`, which is `/etc/passwd`.

On Windows, both `../` and `..\` work:

```text
https://insecure-website.com/loadImage?filename=..\..\..\windows\win.ini
```

## Types

| Type | Example request | Unsafe code |
|---|---|---|
| Relative path | `GET /download?file=../../../../etc/passwd` | `readfile("uploads/" . $_GET['file']);` |
| Absolute path | `GET /view?file=/etc/passwd` | `readfile($_GET['file']);` |
| Full control of the file name | `POST /export` with `filename=../../config.php` | `new File(request.getParameter("filename"));` |

## Labs

Select a lab to open its steps.

In all six labs, the goal is to read `/etc/passwd`. Start the same way: open a product, find the image request in Burp and send it to Repeater. Then change `filename`.

<details>
<summary><b>Lab 1: Simple case</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** A relative path moves three folders up and then to the target file.

**Steps**

1. Set the file name and send it:

```text
../../../etc/passwd
```

</details>

<details>
<summary><b>Lab 2: Traversal blocked, absolute path accepted</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** `../` is blocked, but absolute paths are accepted.

**Steps**

1. Try `../../../etc/passwd`. It fails.
2. Send:

```text
/etc/passwd
```

</details>

<details>
<summary><b>Lab 3: Traversal removed once</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** The filter removes `../` once and not recursively, so `....//` becomes `../`.

**Steps**

1. Send:

```text
....//....//....//etc/passwd
```

</details>

<details>
<summary><b>Lab 4: Traversal removed before a second decode</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** Validation takes place before decoding, so a double-encoded sequence bypasses it.

**Steps**

1. Try `%2e%2e%2f`. It fails.
2. Encode the percent sign too and send:

```text
..%252f..%252f..%252fetc/passwd
```

</details>

<details>
<summary><b>Lab 5: Start of the path is checked</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** The application checks only that the path starts with the expected folder.

**Steps**

1. See that the normal value starts with `/var/www/images/`.
2. Send:

```text
/var/www/images/../../../etc/passwd
```

</details>

<details>
<summary><b>Lab 6: File ending is checked</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** In older software, a null byte (`%00`) ends the file name, so the `.png` extension passes validation but is ignored.

**Steps**

1. Send:

```text
../../../etc/passwd%00.png
```

</details>

## Mitigation

- Do not build file paths from user input.
- If you must, compare the input with a list of allowed names and check that the final path stays in the intended folder.
- Restrict file permissions.
- Add a web application firewall (WAF) as an extra layer.

---

Previous: [WebSocket vulnerabilities](27-websockets.md) | Next: [File inclusion (LFI and RFI)](29-file-inclusion.md)
