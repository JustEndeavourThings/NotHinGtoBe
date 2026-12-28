[Home](../README.md) / [API security](README.md) / API tools: find and send

# Burp Suite for APIs

| Reference | Details |
|---|---|
| **Purpose** | Catches the requests between an app and its API, so you can read and change them. |
| **When to use** | Every API test |
| **Requirements** | Burp Suite. The Community edition is enough to start |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Find permission problems with Autorize](#find-permission-problems-with-autorize) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

Download it from [portswigger.net](https://portswigger.net/burp/communitydownload). Useful free extensions are **Autorize**, **JWT Editor** and **InQL**, under **Extensions > BApp Store**.

## Procedure

1. Open **Proxy > Open browser** and use the app normally. Click every feature.
2. Open **Proxy > HTTP history** and filter for `/api`, `/v1` or `/graphql`.
3. Send an interesting request to **Repeater** with `Ctrl+R`.
4. Change one thing at a time and compare the replies:

| Change | Example | Tests for |
|---|---|---|
| ID | `/orders/123` to `/orders/124` | Access to other users' data |
| Method | `GET` to `PUT` or `DELETE` | Forgotten functions |
| Token | Remove it, or use another user's | Missing login checks |
| Extra field | Add `"role":"admin"` | Mass assignment |
| Version | `/v2/` to `/v1/` | Old versions |
| Content type | JSON to XML | XXE and weak filters |

5. Send repeated tests to **Intruder** and mark the value to change.

## Find permission problems with Autorize

1. Log in as a **low-privilege** user and copy the cookie or token.
2. Paste it into the **Autorize** tab and turn Autorize on.
3. In the browser, log in as a **high-privilege** user and use the app.
4. Autorize repeats each request with the low-privilege login.
5. Check every row marked **Bypassed!** by hand. Some are false alarms.

## Interpreting the results

- The same reply for two different users.
- Detailed errors with versions or file paths.
- Fields in the reply that the app never displays.

## Tips

- Autorize repeats real requests, including deletions. Use test data.
- The Community edition slows down Intruder. Use [ffuf](08-ffuf.md) for long lists.

---

Previous: [Postman](03-postman.md) | Next: [curl and jq](05-curl-and-jq.md)
