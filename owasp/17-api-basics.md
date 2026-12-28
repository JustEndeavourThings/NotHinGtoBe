[Home](../README.md) / [OWASP](README.md)

# API basics

> **In plain words:** How applications talk to each other.

## What is an API?

An application programming interface (API) lets software systems communicate and share data. A web service is an API available over the web.

**Example:** you search a travel site for flights from India to London. The site asks many airlines, such as Air India and Qatar Airways, and shows all the answers in one place. It talks to the airlines through APIs.

## Types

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

For security testing, see [API testing](../nothing-much/23-api-testing.md).

---

Previous: [16. Cross-origin resource sharing (CORS)](16-cors.md) | Next: [OWASP Top 10 at a glance](../nothing-much/01-owasp-top-10.md)
