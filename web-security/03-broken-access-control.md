[Home](../README.md) / [All topics](README.md) / Access and login

# Broken access control

> **In plain words:** A user can see or do something that should be off limits to them.

**On this page:** [What it is](#what-it-is) · [Types of access control](#types-of-access-control) · [Where hidden functions leak](#where-hidden-functions-leak) · [Ways it breaks](#ways-it-breaks) · [Lab walkthroughs](#lab-walkthroughs) · [Impact](#impact) · [Mitigation](#mitigation)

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

## Lab walkthroughs

### User role can be changed in the profile

1. Turn on intercept and change your email address.
2. Notice `roleid` in the response.
3. Add `"roleid":2` to the JSON request and forward it. In this lab, 2 is the admin role.
4. The admin panel appears.

### URL-based control can be bypassed

1. Open the admin panel. A plain "access denied" suggests that the front-end system blocked it.
2. Intercept the request, change the path to `/` and add `X-Original-URL: /invalid`.
3. A "not found" reply shows that the back end reads this header.
4. Set `X-Original-URL: /admin/delete` and add `?username=carlos` to the real URL.
5. Forward the request. The user is deleted.

### Method-based control can be bypassed

1. Log in as the admin, upgrade `carlos` and send that request to Repeater.
2. In a private window, log in as `wiener` and copy that session cookie.
3. In Repeater, swap in the `wiener` cookie.
4. Change the request method to `GET` and the username to `wiener`.
5. Send it. `wiener` becomes an admin.

### User ID in the request

1. Log in as `wiener` and open **My account**.
2. Change the username in the URL to `carlos`.
3. The page shows the API key that belongs to `carlos`.

### Unpredictable user ID

1. Find a blog post written by `carlos`.
2. Click the author name and copy the GUID from the URL.
3. Use that GUID in your own account URL.

### Data leak in a redirect

1. Send the **My account** request to Repeater.
2. Change `wiener` to `carlos` and send it.
3. The app redirects, but the response body still contains the API key. You only see it in Burp.

### Password disclosure

1. Log in as `wiener`. The account page holds the password in a masked field.
2. Change the user ID to `administrator`.
3. Read the password from the response in Burp, then log in as the administrator.

### Chat transcript IDOR

1. Use the live chat, then click **View transcript** with intercept on.
2. Change the file name from `2.txt` to `1.txt`.
3. The older transcript contains a password.

### Multi-step process with one unchecked step

1. As the admin, upgrade a user and capture the **confirmation** request.
2. Send it to Repeater.
3. Replace the session cookie with the `wiener` cookie and the username with `wiener`.
4. Send it. The last step is not checked, so it works.

### Referer-based control

1. As the admin, capture the upgrade request.
2. Swap in the `wiener` cookie and username, and keep the `Referer` header.
3. The request works. Without the `Referer` header it is refused.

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
