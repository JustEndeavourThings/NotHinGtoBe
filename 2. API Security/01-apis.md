[Home](../README.md) / [API security](README.md) / API security: start here

# APIs: basics and testing

| Reference | Details |
|---|---|
| **Summary** | API concepts, common risks and test procedures. |
| **Impact** | Unauthorized access to other users' data and functions. |
| **Remediation** | Check authorization on the server for every object and function in each request. |
| **Practice** | 3 step-by-step labs |

**On this page:** [What is an API?](#what-is-an-api) · [Impact](#impact) · [SOAP, REST and RPC](#soap-rest-and-rpc) · [Data formats](#data-formats) · [API types compared](#api-types-compared) · [OWASP API Security Top 10](#owasp-api-security-top-10) · [Tools](#tools) · [Labs](#labs) · [More to test](#more-to-test) · [Practice: One Request CTF](#practice-one-request-ctf) · [Practice: Vulnerable Bank](#practice-vulnerable-bank) · [Mitigation](#mitigation)

## What is an API?

An application programming interface (API) lets software systems communicate and share data. A web service is an API available over the web.

**Example:** you search a travel site for flights from India to London. The site asks many airlines, such as Air India and Qatar Airways, and shows all the answers in one place. It talks to the airlines through APIs.

## Impact

- Access to other users' data through a modified object identifier.
- Access to administrative functions by standard users.
- Modification of hidden fields, such as a price or role.
- Automated, large-scale data collection.

## SOAP, REST and RPC

| Type | How it works | Comparison |
|---|---|---|
| SOAP | Sends XML with an envelope, header and body over HTTP, SMTP or other protocols. Heavier | A letter in an envelope |
| REST | A design style that uses HTTP methods such as `GET`, `POST`, `PATCH` and `DELETE`. Lighter | A postcard |
| RPC | The client calls a function on the server directly, using JSON or XML | A phone call asking for one task |

## Data formats

- **JSON** (JavaScript Object Notation) sends data as key and value pairs. It is light, so it is widely used.
- **POJO** (Plain Old Java Object) is a simple Java object.

A Java service usually works like this:

1. The client sends JSON.
2. The server turns the JSON into a POJO.
3. The server creates its answer as a POJO.
4. The answer is turned back into JSON.

## API types compared

| Type | Description |
|---|---|
| REST | Uses HTTP methods (`GET`, `POST`, `PUT`, `DELETE`), keeps no session state, and usually sends JSON. The most common |
| SOAP | Uses XML with strict rules. Supports WS-Security and transactions. Common in older enterprise systems |
| GraphQL | The client asks for exactly the data it needs in one request |
| gRPC | Uses HTTP/2 and protocol buffers. Efficient, suits microservices |
| WebSocket | Live, two-way communication |

## OWASP API Security Top 10

| # | Risk | Meaning | Example |
|---|---|---|---|
| 1 | Broken Object Level Authorization (BOLA) | Changing an ID shows another user's data | `/orders/123` to `/orders/124` |
| 2 | Broken Authentication | Weak login or session handling | Tokens that never expire |
| 3 | Broken Object Property Level Authorization (BOPLA) | Users can change or see fields they should not | Mass assignment |
| 4 | Unrestricted Resource Consumption | No limits on requests or size | Unlimited file size |
| 5 | Broken Function Level Authorization | Normal users can use admin functions | A user calls an admin endpoint |
| 6 | Unrestricted Access to Sensitive Business Flows | Important processes can be automated | Mass purchases or refunds |
| 7 | Server-Side Request Forgery | The API fetches a URL chosen by the user | `/api/fetch?url=http://internal-server/admin` |
| 8 | Security Misconfiguration | Unsafe settings | Open CORS, debug data, default passwords |
| 9 | Improper Inventory Management | Old versions are still available | `/api/v1/` works beside `/api/v2/` |
| 10 | Unsafe Consumption of APIs | Data from other APIs is trusted | Unchecked JSON from a partner |

## Tools

See [Which tool should I use?](02-choose-a-tool.md) for a guide to 12 API testing tools.

## Labs

Select a lab to open its steps.

<details>
<summary><b>Lab 1: Use the documentation</b></summary>

**Goal:** Delete `carlos`.

**Method:** The API documentation is publicly accessible.

**Steps**

1. Log in, change your email address and find `PATCH /api/user/wiener` in Burp.
2. Shorten the path step by step: `/api/user`, then `/api`.
3. `/api` shows the documentation.
4. Send `DELETE /api/user/carlos`.

</details>

<details>
<summary><b>Lab 2: Find and use an unused endpoint</b></summary>

**Goal:** Buy the jacket for nothing.

**Method:** The endpoint exposes the price for reading but also accepts updates.

**Steps**

1. Open the jacket and find `GET /api/products/1/price`.
2. In Repeater, change the method to `OPTIONS`. `GET` and `PATCH` are allowed.
3. Log in and use `PATCH`. The errors tell you what is missing: first the content type, then the `price`.
4. Send this body with `Content-Type: application/json`:

```json
{"price": 0}
```

5. Reload the page, add the jacket to the cart and order it.

</details>

<details>
<summary><b>Lab 3: Mass assignment</b></summary>

**Goal:** Buy the jacket with no credit.

**Method:** The server binds all supplied fields, including those that the form does not display (mass assignment).

**Steps**

1. Add the jacket to the cart and compare `GET /api/checkout` with `POST /api/checkout`. The `GET` reply has an extra field, `chosen_discount`.
2. Add it to the `POST` request:

```json
{
  "chosen_discount": {"percentage": 100},
  "chosen_products": [{"product_id": "1", "quantity": 1}]
}
```

3. Send it. The order is free.

</details>

## More to test

- SQL, NoSQL and XML injection also affect APIs.
- **Google dork:** `intitle:"api" site:victim.com`
- **Password spraying:** save a response from Postman and collect the email addresses for an authorized test:

```bash
grep -oE "[a-zA-Z0-9._]+@[a-zA-Z]+\.[a-zA-Z]+" response.json
```

- **Security misconfiguration:** scan the API with [OWASP ZAP](12-zap.md) or [Nuclei](13-nuclei.md).
- **To read:** [redteamer403's web API notes](https://redteamer403.github.io/notes/web/api/)

## Practice: One Request CTF

- [Challenge](https://one-request.malteksolutions.com/docs#/)
- [Public write-up by MRE Security](https://mresecurity.com/blog/apisec-con-ctf-2025-writeup)

> Spoilers below. The final flags are left out.

1. **Get access to `/v2/locations`.** It is blocked at first. Delete the user, then request a new token from `/token` with `x-api-version: legacy` instead of `v2`.
2. **Find the user.** Search the locations for "Osgiliath Ruins", the best match for the description. Its reviews contain the `user_id` of Celebrimbor.
3. **Find the group and activity.** Request the location's activities page by page. There are about 80,000, so use a script, then filter:

```bash
jq '.items[] | select(.group_id != null and .group.owner_id == "<USER_ID>")' location_activities.json
```

4. **Find the admin support request.** Look at `/support/summary`, then run a script over `/support/<id>`. ID 9 is marked `[ADMIN]`.
5. **Read the error.** `DELETE /support/9` fails because the old API is read-only, but the error contains the whole conversation. It mentions `/palantir/glimpse` and `/palantir/groups/<id>/chats`.
6. **Get a stronger token.** `POST /palantir/glimpse` returns one that lasts 5 minutes.
7. **Read the group chat.** `GET /palantir/groups/<GROUP_ID>/chats` contains the invite code.
8. **Send the final request.** Every value is marked as valid and the flag is returned:

```text
POST /one/request/groups/<GROUP_ID>/activities/<ACTIVITY_ID>/schedule/<LOCATION_ID>
```

**Lessons:** old API versions, detailed errors and excessive data in replies can be combined into one serious attack.

## Practice: Vulnerable Bank

A deliberately vulnerable training site.

### SSRF through the profile picture

1. The site can import a profile picture from a URL. Send an internal address:

```http
POST /upload_profile_picture_url HTTP/1.1
Host: vulnbank.org
Content-Type: application/json

{"image_url":"http://127.0.0.1:5000/internal/secret"}
```

2. The reply contains a path under `static/uploads/`, so the server fetched the address.
3. Open that path. It contains demonstration secrets, including database settings and a JWT secret.

## Mitigation

- Check on the server, for every request, that this user may use this object and this function.
- Accept only the fields you expect, and return only the fields that are needed.
- Limit request rates and sizes.
- Allow only the methods and content types that each endpoint needs.
- Keep a list of all versions and turn off old ones.
- Protect the documentation if the API is not public.
- Limit which addresses the server may fetch.

---

Previous: [Tools and reminders](../1.%20Web%20Security/47-tools-and-reminders.md) | Next: [Which tool should I use?](02-choose-a-tool.md)
