[Home](../README.md) / [Nothing Much](README.md)

# Business logic vulnerabilities

> **In plain words:** Every step works as built, but the rules can be abused.

**On this page:** [What it is](#what-it-is) · [Shopping and payment](#shopping-and-payment) · [Accounts and access](#accounts-and-access) · [Topics still to write](#topics-still-to-write)

## What it is

The design does not consider unusual behaviour, so an attacker can use normal features in a harmful way.

## Shopping and payment

### Trusting the browser

Intercept **Add to cart** and change the price.

### Negative quantity

1. Add the expensive item.
2. Add another item with a negative quantity.
3. The total becomes small enough to pay.

### Number overflow

1. Add 99 items at a time, repeatedly, with Intruder and null payloads.
2. The total grows until it becomes negative.
3. Add items until the total is between 0 and your credit limit.

### Reusing coupons

The site only checks that the same coupon is not used twice in a row. Switch between two coupons to keep getting discounts.

### Skipping payment

1. Buy a cheap item and note the confirmation URL.
2. Add the expensive item.
3. Open the confirmation URL directly.

## Accounts and access

### Inconsistent security controls

1. Register with your own email address.
2. Change it to an address ending in `@dontwannacry.com`, the company domain shown in the lab.
3. The admin panel appears.

### Weak isolation on a shared endpoint

1. Intercept a password change.
2. Remove the current password parameter and change the username to `administrator`.
3. Log in as the administrator.

### Flawed state machine

1. Log in. The site asks you to choose a role.
2. Drop that request and open the home page.
3. The site gives you the administrator role by default.

### Password reset and 2FA

These are covered under [Authentication](04-authentication.md):

- Broken password reset: change the username in the reset request.
- Simple 2FA bypass: go from step 1 to step 3.
- Broken 2FA logic: change the `verify` parameter.

## Topics still to write

*My notes have only headings for these:*

- Inconsistent handling of exceptional input
- Infinite money logic flaw
- Authentication bypass via encryption oracle
- Bypassing access controls using email address parsing discrepancies

---

Previous: [Authentication vulnerabilities](04-authentication.md) | Next: [Prototype pollution](06-prototype-pollution.md)
