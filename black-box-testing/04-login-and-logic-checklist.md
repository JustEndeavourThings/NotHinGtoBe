[Home](../README.md) / [Black box testing](README.md)

# 4. Login and logic checklist

> **In plain words:** Checks to do on every login and every important action.

## Login

| # | Check | How to test | Problem if |
|---|---|---|---|
| 1 | User enumeration | Enter a wrong username, then a wrong password | The message says which one is wrong |
| 2 | Login limit | Enter 5 wrong passwords | The account is not locked or slowed down |
| 3 | Plain-text password | Look at the login request | The password is sent without HTTPS |
| 4 | Response manipulation | Log in with wrong details and change the reply to a valid one, for example `false` to `true` | You get access |
| 5 | Session fixation | Note the session ID before login and compare it after login | The ID stays the same |
| 6 | Session after logout | Log out and reuse the old session ID | It still works |

## One-time passwords (OTP)

| # | Check | How to test | Problem if |
|---|---|---|---|
| 7 | OTP flooding | Request more than 5 codes | More codes keep arriving. A pause, such as 15 minutes, is expected |
| 8 | OTP timeout | Use a code after 5 minutes | It is still accepted |
| 9 | OTP reuse | Use the same code twice | The second use works |

## Access and data

| # | Check | How to test | Problem if |
|---|---|---|---|
| 10 | Privilege escalation | Open admin functions as a normal user | They work |
| 11 | IDOR | Change `user_id=123` to `user_id=124` | You see another user's data |
| 12 | File upload | Upload harmful or very large files | They are accepted |
| 13 | Price manipulation | Change `price=100` to `price=1` | The server accepts it |
| 14 | CORS | Send `Origin: https://attacker.com` | `Access-Control-Allow-Origin` repeats it |
| 15 | CSV injection | Save a value that starts with `=`, such as `=1+1`, and export it | The spreadsheet runs it as a formula |

---

Previous: [3. Basic checks](03-basic-checks.md) | Next: [5. Common findings and severity](05-common-findings.md)
