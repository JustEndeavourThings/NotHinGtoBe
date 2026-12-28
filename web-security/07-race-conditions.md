[Home](../README.md) / [Web security](README.md) / Access and login

# Race conditions

| Reference | Details |
|---|---|
| **Summary** | Parallel requests act on the same data before a check or update is complete. |
| **Impact** | Limits on coupons, balances or votes are exceeded. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-362](https://cwe.mitre.org/data/definitions/362.html), [CWE-367](https://cwe.mitre.org/data/definitions/367.html) |
| **OWASP Top 10 (2025)** | A06 Insecure Design |
| **Where to test** | Coupons, balances, votes, one-time codes, file uploads |
| **Tools** | Burp Suite (parallel requests), Turbo Intruder |
| **Remediation** | Check and update the value within a single database transaction. |
| **Practice** | 1 step-by-step lab |

**On this page:** [Description](#description) · [Impact](#impact) · [Labs](#labs) · [Mitigation](#mitigation)

## Description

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
- Bypass of security checks during the interval before they run.

## Labs

Select a lab to open its steps.

<details>
<summary><b>Lab 1: Limit overrun</b></summary>

**Goal:** Buy the jacket with your small credit.

**Method:** The coupon is checked before its use is recorded. Parallel requests can complete within this race window.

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
