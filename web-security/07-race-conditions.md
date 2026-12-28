[Home](../README.md) / [All topics](README.md) / Access and login

# Race conditions

> **In plain words:** Two requests arrive together and the system loses count.

## What it is

A site handles several requests at the same moment without proper protection, and they affect the same data.

| Term | Meaning |
|---|---|
| Race window | The short time in which the collision is possible |
| Limit overrun | Going past a limit, such as using a coupon many times |
| TOCTOU | "Time of check to time of use": things change between the check and the action |
| Network jitter | Small changes in delivery time that make requests harder to line up |

## Lab: limit overrun

1. Apply the coupon and send that request to Repeater.
2. Remove the coupon from the cart.
3. Open **Custom actions**, create one from the **Trigger race condition** template, and run it with 20 requests.
4. Refresh the cart. The discount has been applied several times.
5. Buy the jacket.

---

Previous: [Business logic vulnerabilities](06-business-logic.md) | Next: [SQL injection](08-sql-injection.md)
