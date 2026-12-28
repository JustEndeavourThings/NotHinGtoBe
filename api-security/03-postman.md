[Home](../README.md) / [API security](README.md) / API tools: find and send

# Postman

| Reference | Details |
|---|---|
| **Purpose** | An app for sending API requests and saving them in collections. |
| **When to use** | You have the documentation, or want to test by hand |
| **Requirements** | The Postman app |

**On this page:** [Install](#install) · [Procedure](#procedure) · [Send Postman traffic through Burp](#send-postman-traffic-through-burp) · [Run a collection from the terminal](#run-a-collection-from-the-terminal) · [Interpreting the results](#interpreting-the-results) · [Tips](#tips)

## Install

Download it from [postman.com](https://www.postman.com/downloads/).

## Procedure

1. **Import the API.** Choose **Import** and select the OpenAPI file or paste its URL. Postman creates a collection with every request.
2. **Create an environment.** Add these variables:

| Variable | Example |
|---|---|
| `baseUrl` | `https://api.example.com` |
| `tokenA` | Token of the first test user |
| `tokenB` | Token of the second test user |

3. **Set the login.** Open the collection's **Authorization** tab, choose **Bearer Token** and enter `{{tokenA}}`.
4. **Send each request once** and save a good reply as an example.
5. **Test permissions.** Change the token to `{{tokenB}}` and request user A's data again.
6. **Test without a login.** Choose **No Auth** and send the request again.

## Send Postman traffic through Burp

1. Open **Settings > Proxy**.
2. Turn on the custom proxy and enter `127.0.0.1` and port `8080`.
3. For a lab, turn off **SSL certificate verification** in the general settings, or install Burp's certificate. Turn it on again afterwards.

## Run a collection from the terminal

```bash
npm install -g newman
newman run collection.json -e environment.json -r cli,json
```

## Interpreting the results

- User B can read or change user A's data: **BOLA**.
- A request works without a token: **broken authentication**.
- The reply contains more fields than the app shows: **too much data**.
- Old versions, such as `/v1/`, still work.

## Tips

- Postman can sync collections to its cloud. Keep client tokens and data out of synced workspaces.

---

Previous: [Which tool should I use?](02-choose-a-tool.md) | Next: [Burp Suite for APIs](04-burp-suite.md)
