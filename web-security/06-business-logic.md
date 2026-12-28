[Home](../README.md) / [All topics](README.md) / Access and login

# Business logic vulnerabilities

> **In plain words:** Every step works as built, but the rules can be abused.

No fancy payloads here. We just use the shop exactly as it was built, only a little too creatively. What happens if you buy minus one jacket? Let's find out.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Labs: shopping and payment](#labs-shopping-and-payment) · [Labs: accounts and access](#labs-accounts-and-access) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

<details>
<summary><b>Jump to a lab (12)</b></summary>

1. [Trusting the browser](#lab-trusting-the-browser)
2. [Negative quantity](#lab-negative-quantity)
3. [Number overflow](#lab-number-overflow)
4. [Reusing coupons](#lab-reusing-coupons)
5. [Skipping the payment step](#lab-skipping-the-payment-step)
6. [Infinite money](#lab-infinite-money)
7. [Inconsistent security controls](#lab-inconsistent-security-controls)
8. [Inconsistent handling of exceptional input](#lab-inconsistent-handling-of-exceptional-input)
9. [Weak isolation on a dual-use endpoint](#lab-weak-isolation-on-a-dual-use-endpoint)
10. [Flawed state machine](#lab-flawed-state-machine)
11. [Encryption oracle](#lab-encryption-oracle)
12. [Email parsing differences](#lab-email-parsing-differences)

</details>

## So, what is it?

The design does not consider unusual behaviour, so an attacker can use normal features in a harmful way.

## Impact: why should you care?

It sounds funny until it's your shop:

- Goods bought for less, or for nothing.
- Limits, approvals and payment steps skipped.
- Access to admin functions or other accounts.
- Losses that scanners don't notice, because every request looks normal.

## Labs: shopping and payment

Forget payloads. For these labs you only need a naughty imagination.

The usual goal is to buy the leather jacket with too little money.

### Lab: Trusting the browser

**Your goal:** Buy the jacket cheaply.

**The method:** The price is sent by the browser, and the server believes it.

**Let's do it, step by step**

1. Add the jacket to the cart and send `POST /cart` to Repeater.
2. Change `price` to a small number, such as `1`.
3. Refresh the cart and place the order.

### Lab: Negative quantity

**Your goal:** Lower the total with items you don't want.

**The method:** The server accepts a negative number of items.

**Let's do it, step by step**

1. Add the jacket to the cart.
2. Add a cheap item, intercept the request and set `quantity` to a negative number.
3. Adjust it until the total is above zero but below your credit.
4. Place the order.

### Lab: Number overflow

**Your goal:** Make the total so large that it becomes negative.

**The method:** A whole number has a maximum. Go past it and it starts again from the lowest negative value.

**Let's do it, step by step**

1. Send `POST /cart` for the jacket to Intruder with `quantity=99`.
2. Use null payloads, continue indefinitely, with 1 request at a time.
3. Watch the cart. The total grows, then turns negative.
4. Clear the cart. Send exactly 323 payloads of 99, then one request with 47 jackets. The total is about -$1221.96.
5. Add another item until the total is between $0 and $100.
6. Place the order.

### Lab: Reusing coupons

**Your goal:** Use the same discounts again and again.

**The method:** The site only checks whether you used the same coupon *twice in a row*.

**Let's do it, step by step**

1. Copy the new customer code from the top of the page.
2. Sign up for the newsletter at the bottom to get a second code.
3. Apply them in turn: first, second, first, second.
4. Stop when the total is below your credit, and order.

### Lab: Skipping the payment step

**Your goal:** Get the jacket without paying.

**The method:** The confirmation page completes the order and never checks that you paid.

**Let's do it, step by step**

1. Buy something cheap and note this request:

```text
GET /cart/order-confirmation?order-confirmed=true
```

2. Send it to Repeater.
3. Add the jacket to your cart.
4. Send the saved request. The order is complete.

### Lab: Infinite money

**Your goal:** Create credit from nothing.

**The method:** A gift card costs $10, but a 30% coupon makes it $7. Each round earns $3.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Let's do it, step by step**

1. Sign up for the newsletter to get the `SIGNUP30` coupon.
2. Buy a gift card with it, then redeem the card on **My account**. You gain $3.
3. In **Settings > Sessions**, create a macro with these requests: add the card to the cart, apply the coupon, check out, open the confirmation, redeem the card.
4. In the macro, extract the gift card code from the confirmation page and pass it to the last request.
5. Send `GET /my-account` to Intruder with 412 null payloads and 1 request at a time.
6. When you have enough credit, buy the jacket.

## Labs: accounts and access

### Lab: Inconsistent security controls

**Your goal:** Reach the admin panel.

**The method:** Company email addresses get admin rights, and nobody confirms a *changed* address.

**Let's do it, step by step**

1. Open `/admin`. It says only `DontWannaCry` users have access.
2. Register with the lab's email address and confirm it.
3. On **My account**, change it to `anything@dontwannacry.com`.
4. Open the admin panel and delete `carlos`.

### Lab: Inconsistent handling of exceptional input

**Your goal:** Register an address that looks like a company one.

**The method:** The site cuts long addresses to 255 characters *after* sending the confirmation email.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Let's do it, step by step**

1. Register with a very long address and see that your account page shows only 255 characters.
2. Build an address in which the `m` of `@dontwannacry.com` is character number 255:

```text
VERY-LONG-TEXT@dontwannacry.com.YOUR-EMAIL-ID.web-security-academy.net
```

3. Register and confirm it. The email still reaches you.
4. Log in. The end has been cut off, so you have a `@dontwannacry.com` address.
5. Open the admin panel and delete `carlos`.

### Lab: Weak isolation on a dual-use endpoint

**Your goal:** Take over the administrator.

**The method:** One form serves users and admins. Leave out the current password and the check is skipped.

**Let's do it, step by step**

1. Change your own password and send the request to Repeater.
2. Remove the `current-password` parameter completely. It still works.
3. Change the username to `administrator` and send it.
4. Log in with the new password and delete `carlos`.

### Lab: Flawed state machine

**Your goal:** Get the admin role by skipping a question.

**The method:** The site gives you a role after login. If you never choose, the default is administrator.

**Let's do it, step by step**

1. Turn on intercept and log in.
2. Forward `POST /login`, then **drop** the next request, `GET /role-selector`.
3. Open the home page. You are an administrator.
4. Delete `carlos`.

### Lab: Encryption oracle

**Your goal:** Forge the administrator's login cookie.

**The method:** The site encrypts any text you give it in one cookie and decrypts it for you in another place. The login cookie uses the same key.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Let's do it, step by step**

1. Log in with **Stay logged in**.
2. Post a comment with an invalid email address. The error text is stored, encrypted, in the `notification` cookie.
3. Send that comment request to Repeater (the "encrypt" tab) and the page that shows the error (the "decrypt" tab).
4. Put your `stay-logged-in` cookie into `notification` in the decrypt tab. It shows `wiener:TIMESTAMP`. Copy the time stamp.
5. In the encrypt tab, use the email `xxxxxxxxxadministrator:TIMESTAMP`. The error adds 23 characters in front, and the nine `x` make that 32, which is two full blocks.
6. In Decoder, decode the new cookie from URL and Base64, delete the first 32 bytes and encode it again.
7. Check it in the decrypt tab. It should show `administrator:TIMESTAMP`.
8. Use it as `stay-logged-in`, remove the session cookie and open the home page.
9. Delete `carlos`.

### Lab: Email parsing differences

**Your goal:** Register with a company address you don't own.

**The method:** The registration check and the mail server read an encoded address differently.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Let's do it, step by step**

1. Try a normal address. Only `ginandjuice.shop` is allowed.
2. Test encoded addresses. UTF-8 is blocked, but UTF-7 isn't.
3. Register with this address, where `&AEA-` means `@` and `&ACA-` means a space:

```text
=?utf-7?q?attacker&AEA-YOUR-EXPLOIT-SERVER&ACA-?=@ginandjuice.shop
```

4. The email arrives at your exploit server. Confirm it and log in.
5. Open the admin panel and delete `carlos`.

### Also in this family

These labs are explained step by step on the [Authentication](04-authentication.md) page:

- Password reset with broken logic
- Simple 2FA bypass
- Broken 2FA logic

## Mitigation: how do we fix it?

So how do you protect rules that nobody wrote down? Write them down:

- Never trust values from the browser, such as prices, roles and quantities.
- Set sensible limits, including a minimum of one item.
- Check on every step that the earlier steps were really completed.
- Write down the assumptions behind each feature, then test what happens when they are false.
- Use one shared way to read input, such as email addresses, in every part of the system.
- Ask "how would someone cheat here?" in every design review.

---

### Before you go

Did you notice that every request looked normal? That's why people beat scanners here. Next, let's be fast.

Previous: [JWT attacks](05-jwt.md) | Next: [Race conditions](07-race-conditions.md)
