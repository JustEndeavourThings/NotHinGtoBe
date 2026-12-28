[Home](../README.md)

# API security

How to test APIs, and a step-by-step page for each tool.

> For learning and authorized testing only. Test systems you own or have written permission to test.

**New here?** Read [APIs: basics and testing](01-apis.md), then [Which tool should I use?](02-choose-a-tool.md)

### API security: start here

Learn how APIs work, then choose a tool.

| Topic | What it means | Labs |
|---|---|---|
| [APIs: basics and testing](./01-apis.md) | How applications talk to each other, and how to check those doors are locked. | 3 |
| [Which tool should I use?](./02-choose-a-tool.md) | A quick guide to the tools in this folder and the order to use them. | – |

### API tools: find and send

See, send and discover API requests.

| Tool | What it does |
|---|---|
| [Postman](./03-postman.md) | An app for sending API requests and saving them in collections. |
| [Burp Suite for APIs](./04-burp-suite.md) | Catches the requests between an app and its API, so you can read and change them. |
| [curl and jq](./05-curl-and-jq.md) | curl sends requests from the terminal. jq reads the JSON that comes back. |
| [mitmproxy2swagger](./06-mitmproxy2swagger.md) | Turns recorded traffic into API documentation (OpenAPI). |
| [Kiterunner](./07-kiterunner.md) | Finds hidden API endpoints with paths, methods and values taken from real APIs. |
| [ffuf](./08-ffuf.md) | Tries a long list of words in any part of a request, very quickly. |
| [Arjun](./09-arjun.md) | Finds hidden parameters that an endpoint accepts. |

### API tools: test

Check logins, permissions and known problems.

| Tool | What it does |
|---|---|
| [sj (Swagger Jacker)](./10-sj.md) | Reads an API's documentation and checks which endpoints work without a login. |
| [jwt_tool](./11-jwt-tool.md) | Reads, checks and changes JSON Web Tokens (JWT). |
| [OWASP ZAP](./12-zap.md) | A free scanner that reads the API's documentation and tests every endpoint. |
| [Nuclei](./13-nuclei.md) | Checks a target against thousands of ready-made tests, called templates. |
| [GraphQL tools](./14-graphql-tools.md) | Three tools for reading a GraphQL schema and finding common problems. |
