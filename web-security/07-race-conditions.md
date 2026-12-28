[Home](../README.md) / [All topics](README.md) / Access and login

# Race conditions

| At a glance | |
|---|---|
| **What it means** | Two requests arrive together and the system loses count. |
| **What can go wrong** | Coupons, gift cards or votes used more often than allowed. |
| **Best fix** | Check and update the value in one database transaction. |
| **Practice** | 1 lab, step by step |

**Go to:** [What it is](#what-it-is) · [Impact](#impact) · [Labs](#labs) · [Mitigation](#mitigation)

## What it is

A site handles several requests at the same moment without proper protection, and they affect the same data.

| Term | Meaning |
|---|---|
| Race window | The short time in which the collision is possible |
| Limit overrun | Going past a limit, such as using a coupon many times |
| TOCTOU | "Time of check to time of use": things change between the check and the action |
| Network jitter | Small changes in delivery time that make requests harder to line up |

## Impact

- Coupons, gift cards or votes used more often than allowed.
- Accounts overdrawn or stock sold twice.
- Login limits bypassed.
- Security checks skipped in the moment before they run.

## Labs

Select a lab to open its steps.

<details>
<summary><b>Lab 1: Limit overrun</b></summary>

**Goal:** Buy the jacket with your small credit.

**Method:** The site checks "coupon already used?" and saves the answer a moment later. Many requests can slip in between.

**Steps**

1. Log in, add the jacket to the cart and apply the coupon `PROMO20`.
2. Send `POST /cart/coupon` to Repeater, then remove the coupon from the cart.
3. Duplicate the tab about 20 times and put the tabs in one group.
4. Choose **Send group in parallel**.
5. Refresh the cart. The discount was applied several times.
6. If the price is still too high, remove the coupon and try again. Then order.

**Another way:** in **Custom actions**, create one from the **Trigger race condition** template. It sends 20 copies for you.

</details>

## Mitigation

- Check and update the value in one database transaction.
- Use locks or unique rules in the database, such as "one coupon per order".
- Do not mix data from different places in one security check.
- Make important actions safe to repeat, so a second identical request changes nothing.
- Test with parallel requests, not only one at a time.

---

Previous: [Business logic vulnerabilities](06-business-logic.md) | Next: [SQL injection](08-sql-injection.md)
