[Home](../README.md) / [All topics](README.md) / Access and login

# Race conditions

> **In plain words:** Two requests arrive together and the system loses count.

Two people grab the last cinema ticket at exactly the same moment. Who gets it? If the website isn't careful, both do. That tiny moment is what we're after.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [Labs](#labs) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

<details>
<summary><b>Jump to a lab (1)</b></summary>

1. [Limit overrun](#lab-limit-overrun)

</details>

## So, what is it?

A site handles several requests at the same moment without proper protection, and they affect the same data.

| Term | Meaning |
|---|---|
| Race window | The short time in which the collision is possible |
| Limit overrun | Going past a limit, such as using a coupon many times |
| TOCTOU | "Time of check to time of use": things change between the check and the action |
| Network jitter | Small changes in delivery time that make requests harder to line up |

## Impact: why should you care?

A few milliseconds can be expensive:

- Coupons, gift cards or votes used more often than allowed.
- Accounts overdrawn or stock sold twice.
- Login limits bypassed.
- Security checks skipped in the moment before they run.

## Labs

Fingers ready? This one is all about timing, so don't give up if the first try fails.

### Lab: Limit overrun

**Your goal:** Buy the jacket with your small credit.

**The method:** The site checks "coupon already used?" and saves the answer a moment later. Many requests can slip in between.

**Let's do it, step by step**

1. Log in, add the jacket to the cart and apply the coupon `PROMO20`.
2. Send `POST /cart/coupon` to Repeater, then remove the coupon from the cart.
3. Duplicate the tab about 20 times and put the tabs in one group.
4. Choose **Send group in parallel**.
5. Refresh the cart. The discount was applied several times.
6. If the price is still too high, remove the coupon and try again. Then order.

**Another way:** in **Custom actions**, create one from the **Trigger race condition** template. It sends 20 copies for you.

## Mitigation: how do we fix it?

We can't slow attackers down, but we can close the gap:

- Check and update the value in one database transaction.
- Use locks or unique rules in the database, such as "one coupon per order".
- Do not mix data from different places in one security check.
- Make important actions safe to repeat, so a second identical request changes nothing.
- Test with parallel requests, not only one at a time.

---

### Before you go

You just won a race against a computer. Now let's talk to its database.

Previous: [Business logic vulnerabilities](06-business-logic.md) | Next: [SQL injection](08-sql-injection.md)
