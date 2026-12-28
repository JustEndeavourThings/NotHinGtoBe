[Home](../README.md) / [API security](README.md) / API security: start here

# Which tool should I use?

> A quick guide to the tools in this folder and the order to use them.

**Go to:** [Pick a tool by task](#pick-a-tool-by-task) · [A simple order to follow](#a-simple-order-to-follow) · [Match the tools to the OWASP API Top 10](#match-the-tools-to-the-owasp-api-top-10) · [Safe testing rules](#safe-testing-rules)

## Pick a tool by task

| I want to | Use | Works on |
|---|---|---|
| Send requests by hand and save them | [Postman](03-postman.md) | Any API |
| Send quick requests from a terminal | [curl and jq](05-curl-and-jq.md) | Any API |
| See and change the requests an app sends | [Burp Suite](04-burp-suite.md) | Any API |
| Create documentation when there is none | [mitmproxy2swagger](06-mitmproxy2swagger.md) | REST |
| Find hidden endpoints with realistic API paths | [Kiterunner](07-kiterunner.md) | REST |
| Find hidden paths, versions and IDs | [ffuf](08-ffuf.md) | Any API |
| Find hidden parameters | [Arjun](09-arjun.md) | REST |
| Check which documented endpoints need no login | [sj (Swagger Jacker)](10-sj.md) | OpenAPI and Swagger |
| Test login tokens | [jwt_tool](11-jwt-tool.md) | APIs that use JWT |
| Run an automatic scan from the documentation | [OWASP ZAP](12-zap.md) | OpenAPI, SOAP, GraphQL |
| Check for known problems quickly | [Nuclei](13-nuclei.md) | Any API |
| Test GraphQL | [GraphQL tools](14-graphql-tools.md) | GraphQL |

## A simple order to follow

1. **Get permission** in writing, and agree on what you may test.
2. **Find the documentation.** Try `/swagger.json`, `/openapi.json`, `/v3/api-docs`, `/api-docs` and `/graphql`.
3. **Import it** into Postman, or build it with mitmproxy2swagger.
4. **Send everything through Burp Suite,** so that you have a record.
5. **Look for what is missing** from the documentation with Kiterunner, ffuf and Arjun.
6. **Test logins and tokens** with sj and jwt_tool.
7. **Test permissions by hand** with two accounts. This finds the most serious problems.
8. **Scan** with ZAP and Nuclei.
9. **Confirm every result by hand** before you report it.

## Match the tools to the OWASP API Top 10

| Risk | Good starting tools |
|---|---|
| 1. Broken object level authorization (BOLA) | Burp Suite with two accounts, Postman |
| 2. Broken authentication | jwt_tool, sj |
| 3. Broken object property level authorization | Arjun, Burp Suite |
| 4. Unrestricted resource consumption | Burp Suite, GraphQL Cop. Only with clear permission |
| 5. Broken function level authorization | Burp Suite with two accounts, ffuf |
| 6. Sensitive business flows | By hand. Tools do not understand business rules |
| 7. Server-side request forgery | Burp Suite with Collaborator, Nuclei |
| 8. Security misconfiguration | ZAP, Nuclei |
| 9. Improper inventory management | Kiterunner, ffuf |
| 10. Unsafe consumption of APIs | By hand, with a code review |

## Safe testing rules

- Test only systems you own or have written permission to test.
- Start slowly and watch how the server reacts.
- Be careful with `POST`, `PUT`, `PATCH` and `DELETE`. Automatic tools can create, change or delete real data.
- Use test accounts, and never paste real tokens into online tools.

---

Previous: [APIs: basics and testing](01-apis.md) | Next: [Postman](03-postman.md)
