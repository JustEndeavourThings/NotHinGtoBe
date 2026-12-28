[Home](../README.md) / [All topics](README.md) / Files and server

# Directory traversal

| At a glance | |
|---|---|
| **What it means** | A changed file path makes the server hand over files it should keep private. |
| **What can go wrong** | Passwords, keys and source code are read. |
| **Best fix** | Do not build file paths from user input. |
| **Practice** | 6 labs, step by step |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [How it works](#how-it-works) · [Types](#types) · [Labs](#labs) · [Mitigation](#mitigation)

## What it is

Directory traversal, also called path traversal, uses sequences such as `../` to leave the intended folder. It can expose:

- Application code and data
- Passwords for back-end systems
- Sensitive operating system files

## Impact

- Passwords, keys and source code are read.
- The attacker learns enough to plan the next step.
- If files can also be written, the attacker may take over the server.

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

**Method:** Go up three folders, then down to the file.

**Steps**

1. Set the file name and send it:

```text
../../../etc/passwd
```

</details>

<details>
<summary><b>Lab 2: Traversal blocked, absolute path accepted</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** `../` is blocked, so give the full address of the file.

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

**Method:** The filter removes `../` one time. What remains of `....//` is `../`.

**Steps**

1. Send:

```text
....//....//....//etc/passwd
```

</details>

<details>
<summary><b>Lab 4: Traversal removed before a second decode</b></summary>

**Goal:** Read `/etc/passwd`.

**Method:** The filter checks first and decodes afterwards. Encode twice, so it sees nothing suspicious.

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

**Method:** Begin with the folder the site expects, then walk out of it.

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

**Method:** `%00` is a null byte. In older software it ends the text early, so `.png` satisfies the check but is ignored.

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
