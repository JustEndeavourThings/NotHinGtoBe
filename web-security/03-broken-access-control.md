[Home](../README.md) / [All topics](README.md) / Access and login

# Broken access control

| At a glance | |
|---|---|
| **What it means** | A user can see or do something that should be off limits to them. |
| **What can go wrong** | People see or change data that isn't theirs, or become an admin. |
| **Best fix** | Deny by default, and check permissions on the server for every request. |
| **Practice** | 13 labs, step by step |

**Go to:** [What it is](#what-it-is) · [Types of access control](#types-of-access-control) · [Where hidden functions leak](#where-hidden-functions-leak) · [Ways it breaks](#ways-it-breaks) · [Labs](#labs) · [Impact](#impact) · [Mitigation](#mitigation)

## What it is

Access control decides whether a user is allowed to perform an action. It is broken when a user can reach data or functions outside their permissions.

## Types of access control

| Type | What it limits | Example |
|---|---|---|
| Vertical | Functions, by type of user | Only an admin can delete accounts |
| Horizontal | Data, by individual user | You can see your account but not someone else's |
| Context-dependent | Actions, by order or state | You cannot change a cart after paying |

**Privilege escalation** means gaining access beyond your authorized level:

- **Vertical:** a normal user reaches an admin function.
- **Horizontal:** a user reaches another user's data.

## Where hidden functions leak

- In `robots.txt`.
- In JavaScript code, visible in the page source.
- In a cookie or parameter such as `admin=true`.

Hiding a page behind an unusual URL is "security by obscurity". It does not protect the page.

## Ways it breaks

### Platform misconfiguration

Some apps block access by URL and HTTP method, for example:

```text
DENY: POST, /admin/deleteUser, managers
```

This can be bypassed when:

- The framework accepts `X-Original-URL` or `X-Rewrite-URL`, which replace the URL in the request.
- The same action also works with a different HTTP method.

### URL matching differences

The access check and the app may read the same URL differently:

- **Capital letters:** `/ADMIN/DELETEUSER` may still open `/admin/deleteUser`.
- **File endings:** `/admin/deleteUser.anything` may match in Spring when `useSuffixPatternMatch` is on. It was on by default before Spring 5.3.

### Insecure direct object references (IDOR)

The app uses a value from the user to find a record and does not check who owns it.

```text
https://insecure-website.com/customer_account?customer_number=132355
```

Changing `customer_number` shows another customer's record. Two related cases:

- **Unpredictable IDs (GUIDs):** they are hard to guess, but may appear elsewhere, such as in blog posts or reviews.
- **Second-order IDOR:** the ID is stored first and used later by another feature.

### Multi-step processes

A change may take several steps:

1. Load the form.
2. Submit the change.
3. Confirm the change.

If only steps 1 and 2 are checked, an attacker can send step 3 directly.

### Referer-based control

The app checks the main `/admin` page properly but only checks the `Referer` header on pages such as `/admin/deleteUser`. The attacker controls that header, so it can be forged.

### Location-based control

Limits based on country can often be avoided with a proxy, a VPN or changed browser location data.

## Labs

Select a lab to open its steps.

In most of these labs you log in as `wiener`, and your target is `carlos` or the admin panel.

<details>
<summary><b>Lab 1: Unprotected admin page</b></summary>

**Goal:** Reach the admin panel and delete `carlos`.

**Method:** The page is hidden, not protected. `robots.txt` tells us where it is.

**Steps**

1. Open `/robots.txt`.
2. Look for a `Disallow` line. It names the admin path.
3. Open that path in your browser.
4. Delete `carlos`.

</details>

<details>
<summary><b>Lab 2: Admin page with an unpredictable URL</b></summary>

**Goal:** Find an admin page with a random name.

**Method:** The page's own JavaScript contains the address, so anyone can read it.

**Steps**

1. Open the home page and view its source.
2. Search for `admin`. A script contains the full path.
3. Open the path and delete `carlos`.

</details>

<details>
<summary><b>Lab 3: Role stored in a cookie</b></summary>

**Goal:** Become an admin by changing one word.

**Method:** The site trusts a cookie that you control.

**Steps**

1. Log in and look at your cookies in Burp.
2. Find `Admin=false` and change it to `Admin=true`.
3. Open `/admin` with the changed cookie.
4. Delete `carlos`, keeping the changed cookie on that request too.

</details>

<details>
<summary><b>Lab 4: Role can be changed in the profile</b></summary>

**Goal:** Give yourself the admin role.

**Method:** The email form accepts extra fields that it should ignore.

**Steps**

1. Change your email address and send that request to Repeater.
2. Look at the response. It contains `roleid`.
3. Add `"roleid":2` to the JSON you send. In this lab, 2 means admin.
4. Send it, then open `/admin` and delete `carlos`.

</details>

<details>
<summary><b>Lab 5: URL-based control can be bypassed</b></summary>

**Goal:** Use the admin panel although `/admin` is blocked.

**Method:** The front end blocks the URL, but the back end reads the address from another header.

**Steps**

1. Open `/admin`. The plain "access denied" suggests that a front-end system blocked it.
2. In Repeater, change the path to `/` and add `X-Original-URL: /invalid`.
3. A "not found" reply shows that the back end reads this header.
4. Set `X-Original-URL: /admin/delete` and put the user in the real path:

```http
GET /?username=carlos HTTP/1.1
X-Original-URL: /admin/delete
```

5. Send it. `carlos` is deleted.

</details>

<details>
<summary><b>Lab 6: Method-based control can be bypassed</b></summary>

**Goal:** Promote yourself to admin.

**Method:** The app blocks `POST` for normal users but forgets about `GET`.

**Steps**

1. Log in as the admin, upgrade `carlos` and send that request to Repeater.
2. In a private window, log in as `wiener` and copy that session cookie.
3. Paste the `wiener` cookie into the request in Repeater. It is refused.
4. Right-click and choose **Change request method** to turn it into a `GET`.
5. Change the username to `wiener` and send it. You are now an admin.

</details>

<details>
<summary><b>Lab 7: User ID in the request</b></summary>

**Goal:** Get the API key that belongs to `carlos`.

**Method:** The page shows whichever user the URL asks for.

**Steps**

1. Log in and open **My account**. Your username is in the URL.
2. Change `id=wiener` to `id=carlos`.
3. Copy the API key and submit it.

</details>

<details>
<summary><b>Lab 8: Unpredictable user ID</b></summary>

**Goal:** Read another account even though the IDs are random.

**Method:** The ID can't be guessed, but the site shows it somewhere else.

**Steps**

1. Find a blog post written by `carlos`.
2. Click the author's name and copy the ID from the URL.
3. Use that ID in your own **My account** URL.
4. Copy the API key and submit it.

</details>

<details>
<summary><b>Lab 9: Data leak in a redirect</b></summary>

**Goal:** Read data from a page that sends you away.

**Method:** The browser follows the redirect, but the first response still contains the page.

**Steps**

1. Send your **My account** request to Repeater.
2. Change the ID to `carlos` and send it.
3. The reply is a redirect. Read its body anyway.
4. Copy the API key and submit it.

</details>

<details>
<summary><b>Lab 10: Password disclosure</b></summary>

**Goal:** Log in as the administrator.

**Method:** The password is hidden with dots on screen, but it is plain text in the HTML.

**Steps**

1. Open **My account** and change the ID to `administrator`.
2. Look at the response in Burp and find the password field's value.
3. Log in as `administrator` with it.
4. Delete `carlos`.

</details>

<details>
<summary><b>Lab 11: Chat transcript IDOR</b></summary>

**Goal:** Find a password in someone else's chat.

**Method:** Transcripts are saved as numbered files, and nobody checks who asks for them.

**Steps**

1. Send a message in the live chat and click **View transcript**.
2. In Burp, see that it downloads a file such as `2.txt`.
3. Change it to `1.txt`.
4. Read the password in that chat and log in as `carlos`.

</details>

<details>
<summary><b>Lab 12: Multi-step process with one unchecked step</b></summary>

**Goal:** Promote yourself to admin.

**Method:** The first step is protected, but the confirmation step isn't.

**Steps**

1. As the admin, upgrade `carlos` and click through to the confirmation.
2. Send the **confirmation** request to Repeater. It contains `confirmed=true`.
3. In a private window, log in as `wiener` and copy the session cookie.
4. Put that cookie in the request and change the username to `wiener`.
5. Send it. The unchecked step promotes you.

</details>

<details>
<summary><b>Lab 13: Referer-based control</b></summary>

**Goal:** Promote yourself to admin.

**Method:** The app only checks that the request seems to come from `/admin`. You control that header.

**Steps**

1. As the admin, upgrade `carlos` and send the request to Repeater.
2. Open the same URL directly as `wiener`. Without the header it is refused.
3. In Repeater, use the `wiener` cookie and username, and keep the `Referer` header.
4. Send it. You are promoted.

</details>

## Impact

1. Unauthorized data access
2. Privilege escalation
3. Data changed or deleted
4. Account takeover (ATO)
5. Damage to reputation
6. Financial loss

## Mitigation

- **Deny by default.** Allow access only where it is needed.
- **Check on the server,** never only in the browser.
- **Use one access control mechanism** for the whole application.
- **Use role-based access control (RBAC)** and give users the least access they need.
- **Protect sensitive endpoints,** including APIs and files.
- **Require multi-factor authentication** for sensitive actions.
- **Log and monitor** access attempts.
- **Test regularly,** both by hand and with tools.
- **Use proven frameworks,** such as Django or Spring Security.
- **Train developers** in secure coding.

---

Previous: [Basics and key terms](02-basics.md) | Next: [Authentication vulnerabilities](04-authentication.md)
