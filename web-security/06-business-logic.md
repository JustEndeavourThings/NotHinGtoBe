[Home](../README.md) / [Web security](README.md) / Access and login

# Business logic vulnerabilities

| Reference | Details |
|---|---|
| **Summary** | Legitimate functions can be used in an unintended order or with unintended values. |
| **Impact** | Financial loss and bypass of limits, payments or approval steps. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-841](https://cwe.mitre.org/data/definitions/841.html), [CWE-1284](https://cwe.mitre.org/data/definitions/1284.html) |
| **OWASP Top 10 (2025)** | A06 Insecure Design |
| **Where to test** | Prices, quantities, coupons, multi-step workflows, role selection |
| **Tools** | Burp Suite (Repeater) |
| **Remediation** | Validate prices, quantities, roles and the order of steps on the server. |
| **Practice** | 12 step-by-step labs |

**On this page:** [Description](#description) · [Impact](#impact) · [Labs: shopping and payment](#labs-shopping-and-payment) · [Labs: accounts and access](#labs-accounts-and-access) · [Mitigation](#mitigation)

## Description

The design does not consider unusual behaviour, so an attacker can misuse legitimate features.

## Impact

- Purchases at a reduced price or without payment.
- Limits, approvals and payment steps skipped.
- Access to admin functions or other accounts.
- Losses that automated scanners do not detect, because each request is valid.

## Labs: shopping and payment

Select a lab to open its steps.

The usual goal is to buy the leather jacket with too little money.

<details>
<summary><b>Lab 1: Trusting the browser</b></summary>

**Goal:** Buy the jacket cheaply.

**Method:** The price is supplied by the client and accepted by the server.

**Steps**

1. Add the jacket to the cart and send `POST /cart` to Repeater.
2. Change `price` to a small number, such as `1`.
3. Refresh the cart and place the order.

</details>

<details>
<summary><b>Lab 2: Negative quantity</b></summary>

**Goal:** Lower the total with items you don't want.

**Method:** The server accepts a negative quantity.

**Steps**

1. Add the jacket to the cart.
2. Add a cheap item, intercept the request and set `quantity` to a negative number.
3. Adjust it until the total is above zero but below your credit.
4. Place the order.

</details>

<details>
<summary><b>Lab 3: Number overflow</b></summary>

**Goal:** Make the total so large that it becomes negative.

**Method:** The total exceeds the maximum integer value and wraps around to a negative number (integer overflow).

**Steps**

1. Send `POST /cart` for the jacket to Intruder with `quantity=99`.
2. Use null payloads, continue indefinitely, with 1 request at a time.
3. Watch the cart. The total grows, then turns negative.
4. Clear the cart. Send exactly 323 payloads of 99, then one request with 47 jackets. The total is about -$1221.96.
5. Add another item until the total is between $0 and $100.
6. Place the order.

</details>

<details>
<summary><b>Lab 4: Reusing coupons</b></summary>

**Goal:** Use the same discounts again and again.

**Method:** The application only prevents the same coupon from being used twice in succession.

**Steps**

1. Copy the new customer code from the top of the page.
2. Sign up for the newsletter at the bottom to get a second code.
3. Apply them in turn: first, second, first, second.
4. Stop when the total is below your credit, and order.

</details>

<details>
<summary><b>Lab 5: Skipping the payment step</b></summary>

**Goal:** Get the jacket without paying.

**Method:** The confirmation page completes the order without verifying the payment.

**Steps**

1. Buy something cheap and note this request:

```text
GET /cart/order-confirmation?order-confirmed=true
```

2. Send it to Repeater.
3. Add the jacket to your cart.
4. Send the saved request. The order is complete.

</details>

<details>
<summary><b>Lab 6: Infinite money</b></summary>

**Goal:** Create credit from nothing.

**Method:** A $10 gift card costs $7 with a 30% coupon, so each cycle generates $3 of credit.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Sign up for the newsletter to get the `SIGNUP30` coupon.
2. Buy a gift card with it, then redeem the card on **My account**. You gain $3.
3. In **Settings > Sessions**, create a macro with these requests: add the card to the cart, apply the coupon, check out, open the confirmation, redeem the card.
4. In the macro, extract the gift card code from the confirmation page and pass it to the last request.
5. Send `GET /my-account` to Intruder with 412 null payloads and 1 request at a time.
6. When you have enough credit, buy the jacket.

</details>

## Labs: accounts and access

<details>
<summary><b>Lab 7: Inconsistent security controls</b></summary>

**Goal:** Reach the admin panel.

**Method:** Company email addresses receive administrative access, and a changed address is not verified.

**Steps**

1. Open `/admin`. It says only `DontWannaCry` users have access.
2. Register with the lab's email address and confirm it.
3. On **My account**, change it to `anything@dontwannacry.com`.
4. Open the admin panel and delete `carlos`.

</details>

<details>
<summary><b>Lab 8: Inconsistent handling of exceptional input</b></summary>

**Goal:** Register an address that looks like a company one.

**Method:** The address is truncated to 255 characters after the confirmation email has been sent.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Register with a very long address and see that your account page shows only 255 characters.
2. Build an address in which the `m` of `@dontwannacry.com` is character number 255:

```text
VERY-LONG-TEXT@dontwannacry.com.YOUR-EMAIL-ID.web-security-academy.net
```

3. Register and confirm it. The email still reaches you.
4. Log in. The end has been cut off, so you have a `@dontwannacry.com` address.
5. Open the admin panel and delete `carlos`.

</details>

<details>
<summary><b>Lab 9: Weak isolation on a dual-use endpoint</b></summary>

**Goal:** Take over the administrator.

**Method:** One endpoint serves users and administrators. Omitting the current password parameter skips the check.

**Steps**

1. Change your own password and send the request to Repeater.
2. Remove the `current-password` parameter completely. It still works.
3. Change the username to `administrator` and send it.
4. Log in with the new password and delete `carlos`.

</details>

<details>
<summary><b>Lab 10: Flawed state machine</b></summary>

**Goal:** Get the admin role by skipping a question.

**Method:** The role is assigned in a separate step after login. If that step is skipped, the role defaults to administrator.

**Steps**

1. Turn on intercept and log in.
2. Forward `POST /login`, then **drop** the next request, `GET /role-selector`.
3. Open the home page. You are an administrator.
4. Delete `carlos`.

</details>

<details>
<summary><b>Lab 11: Encryption oracle</b></summary>

**Goal:** Forge the administrator's login cookie.

**Method:** One function encrypts user input in a cookie and another decrypts it. The login cookie uses the same key (encryption oracle).

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Log in with **Stay logged in**.
2. Post a comment with an invalid email address. The error text is stored, encrypted, in the `notification` cookie.
3. Send that comment request to Repeater (the "encrypt" tab) and the page that shows the error (the "decrypt" tab).
4. Put your `stay-logged-in` cookie into `notification` in the decrypt tab. It shows `wiener:TIMESTAMP`. Copy the time stamp.
5. In the encrypt tab, use the email `xxxxxxxxxadministrator:TIMESTAMP`. The error adds 23 characters in front, and the nine `x` make that 32, which is two full blocks.
6. In Decoder, decode the new cookie from URL and Base64, delete the first 32 bytes and encode it again.
7. Check it in the decrypt tab. It should show `administrator:TIMESTAMP`.
8. Use it as `stay-logged-in`, remove the session cookie and open the home page.
9. Delete `carlos`.

</details>

<details>
<summary><b>Lab 12: Email parsing differences</b></summary>

**Goal:** Register with a company address you don't own.

**Method:** The registration check and the mail server interpret an encoded address differently.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Try a normal address. Only `ginandjuice.shop` is allowed.
2. Test encoded addresses. UTF-8 is blocked, but UTF-7 isn't.
3. Register with this address, where `&AEA-` means `@` and `&ACA-` means a space:

```text
=?utf-7?q?attacker&AEA-YOUR-EXPLOIT-SERVER&ACA-?=@ginandjuice.shop
```

4. The email arrives at your exploit server. Confirm it and log in.
5. Open the admin panel and delete `carlos`.

</details>

### Related techniques

These labs are explained step by step on the [Authentication](04-authentication.md) page:

- Password reset with broken logic
- Simple 2FA bypass
- Broken 2FA logic

## Mitigation

- Never trust values from the browser, such as prices, roles and quantities.
- Set sensible limits, including a minimum of one item.
- Check on every step that the earlier steps were really completed.
- Write down the assumptions behind each feature, then test what happens when they are false.
- Use one shared way to read input, such as email addresses, in every part of the system.
- Consider how each feature could be misused in every design review.

---

Previous: [JWT attacks](05-jwt.md) | Next: [Race conditions](07-race-conditions.md)
