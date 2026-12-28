[Home](../README.md) / [All topics](README.md) / APIs and tools

# APIs: basics and testing

> **In plain words:** How applications talk to each other, and how to check those doors are locked.

**On this page:** [What is an API?](#what-is-an-api) · [SOAP, REST and RPC](#soap-rest-and-rpc) · [Data formats](#data-formats) · [API types compared](#api-types-compared) · [OWASP API Security Top 10](#owasp-api-security-top-10) · [Lab techniques](#lab-techniques) · [More to test](#more-to-test) · [Practice: One Request CTF](#practice-one-request-ctf) · [Practice: Vulnerable Bank](#practice-vulnerable-bank)

## What is an API?

An application programming interface (API) lets software systems communicate and share data. A web service is an API available over the web.

**Example:** you search a travel site for flights from India to London. The site asks many airlines, such as Air India and Qatar Airways, and shows all the answers in one place. It talks to the airlines through APIs.

## SOAP, REST and RPC

| Type | How it works | Think of it as |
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

## Lab techniques

### 1. Use the documentation

1. You see a request to `/api/user/wiener`.
2. Open the parent paths, such as `/api`, to find the documentation.
3. Send `DELETE /api/user/carlos`.

### 2. Find an unused endpoint

1. Test other methods on the price endpoint. `PATCH` is allowed.
2. Add `Content-Type: application/json`.
3. Send a new price for the jacket.

### 3. Mass assignment

Mass assignment lets users set fields they should not control.

1. Add an item to the cart and look at the `GET /api/checkout` reply. It contains a hidden discount field.
2. Add that field to the `POST` request when ordering.

## More to test

- SQL, NoSQL and XML injection also affect APIs.
- **Google dork:** `intitle:"api" site:victim.com`
- **Password spraying:** save a response from Postman and collect the email addresses for an authorized test:

```bash
grep -oE "[a-zA-Z0-9._]+@[a-zA-Z]+\.[a-zA-Z]+" response.json
```

- *To do: check for security misconfiguration with OWASP ZAP.*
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

---

Previous: [Information disclosure](46-information-disclosure.md) | Next: [Tools and reminders](48-tools-and-reminders.md)
