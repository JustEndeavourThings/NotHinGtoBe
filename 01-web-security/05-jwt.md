[Home](../README.md) / [Web security](README.md) / Access and login

# JWT attacks

| Reference | Details |
|---|---|
| **Summary** | Incorrect validation of JSON Web Tokens allows an attacker to forge identities or roles. |
| **Impact** | Impersonation of any user, including administrators. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-347](https://cwe.mitre.org/data/definitions/347.html), [CWE-327](https://cwe.mitre.org/data/definitions/327.html), [CWE-287](https://cwe.mitre.org/data/definitions/287.html) |
| **OWASP Top 10 (2025)** | A04 Cryptographic Failures, A07 Authentication Failures |
| **Where to test** | `Authorization` headers, session cookies, `alg`, `kid`, `jku` and `jwk` values |
| **Tools** | JWT Editor, jwt_tool, hashcat |
| **Remediation** | Verify every signature and accept only the expected algorithm and trusted keys. |
| **Practice** | 8 step-by-step labs |

**On this page:** [Description](#description) · [Impact](#impact) · [How signing works](#how-signing-works) · [Useful header fields](#useful-header-fields) · [Labs](#labs) · [Mitigation](#mitigation)

## Description

A JSON Web Token (JWT) carries signed data between systems. The server does not have to store the session, because the data is in the token.

```text
header.payload.signature
```

If the server handles tokens badly, an attacker can become another user or an administrator.

## Impact

- Impersonation of any user, including administrators.
- Privilege escalation.
- Account takeover without the password.
- Forged tokens can stay valid until the key is changed.

## How signing works

### Symmetric (HS256)

One secret key signs and checks the token:

```text
data = base64url(header) + "." + base64url(payload)
signature = HMAC-SHA256(data, secret_key)
```

### Asymmetric (RS256)

A private key signs, and a public key checks:

```text
data = base64url(header) + "." + base64url(payload)
signature = RSASSA-PKCS1-v1_5(SHA-256, private_key, data)
jwt = data + "." + base64url(signature)
```

1. The auth server creates a key pair. The private key stays secret, and the public key is published at a JWKS address.
2. The user logs in, and the auth server creates a token.
3. It signs the token with the private key.
4. The client sends it as `Authorization: Bearer <JWT>`.
5. The API gets the public key and checks the signature.
6. If it matches, the token is valid and unchanged.

An RSA public key contains `n` and `e`. The private key also has `d`, `p`, `q`, `dp`, `dq` and `qi`.

## Useful header fields

| Field | Meaning | Risk |
|---|---|---|
| `alg` | Signing method | Set to `none` or changed to another method |
| `jwk` | A public key inside the token | The attacker adds their own key |
| `jku` | Address of the public keys | The attacker points to their own server |
| `kid` | Which key to use | Path traversal or SQL injection |
| `cty` | Content type of the payload | Changed to `text/xml` or `application/x-java-serialized-object` |
| `x5c` | Certificate chain | The attacker adds a self-signed certificate |

## Labs

Select a lab to open its steps.

You need the **JWT Editor** extension in Burp. In every lab, the goal is to open `/admin` and delete `carlos`.

<details>
<summary><b>Lab 1: The signature is not checked</b></summary>

**Goal:** Become `administrator`.

**Method:** The application decodes the token but does not verify its signature.

**Steps**

1. Log in and send `GET /my-account` to Repeater.
2. Change the path to `/admin`. It is refused.
3. In the **JSON Web Token** tab, change `sub` to `administrator`.
4. Send it. The admin panel opens.
5. Send `/admin/delete?username=carlos` in the same way.

</details>

<details>
<summary><b>Lab 2: No signature needed</b></summary>

**Goal:** Become `administrator` with an unsigned token.

**Method:** The server accepts unsigned tokens with `alg: none`.

**Steps**

1. In Repeater, change the path to `/admin` and `sub` to `administrator`.
2. Change `alg` in the header to `none`.
3. Remove the signature but **keep the last dot**: `header.payload.`
4. Send it, then delete `carlos`.

</details>

<details>
<summary><b>Lab 3: Weak signing key</b></summary>

**Goal:** Find the secret and sign your own token.

**Method:** The signing secret is weak and can be recovered with a wordlist.

**Steps**

1. Check that the header says `HS256`.
2. Crack the secret:

```bash
hashcat -a 0 -m 16500 <jwt> <wordlist>
```

3. Encode the secret in Base64.
4. In **JWT Editor**, create a new symmetric key and paste that value into `k`.
5. In Repeater, change `sub` to `administrator`, click **Sign** and choose your key.
6. Open `/admin` and delete `carlos`.

</details>

<details>
<summary><b>Lab 4: jwk header injection</b></summary>

**Goal:** Make the server trust your key.

**Method:** The server trusts the public key embedded in the token header (`jwk`).

**Steps**

1. In **JWT Editor**, create a new RSA key.
2. In Repeater, change `sub` to `administrator`.
3. Click **Attack > Embedded JWK** and choose your key.
4. Send it. The server checks your seal with your own key and is happy.
5. Delete `carlos`.

```text
You create a key pair
  -> you sign the token with your private key
  -> you put your public key in the token (jwk)
  -> the server checks the token with that key
  -> the check passes
```

</details>

<details>
<summary><b>Lab 5: jku header injection</b></summary>

**Goal:** Make the server download your key.

**Method:** The server fetches keys from the address in `jku`. The `kid` value selects the key.

**Steps**

1. Create an RSA key and choose **Copy Public Key as JWK**.
2. On the exploit server, set the body to `{"keys": [ PASTE-KEY-HERE ]}` and store it.
3. In the token header, set `kid` to your key's ID and add `jku` with your exploit server's address.
4. Change `sub` to `administrator`.
5. Click **Sign**, choose your key and select **Don't modify header**.
6. Send it and delete `carlos`.

</details>

<details>
<summary><b>Lab 6: kid header path traversal</b></summary>

**Goal:** Choose a key whose content you already know.

**Method:** The `kid` value is used as a file path. Pointing it to `/dev/null` results in an empty signing key.

**Steps**

1. Create a symmetric key and replace `k` with `AA==`, a single null byte.
2. In the token header, set `kid` to:

```text
../../../../../../../dev/null
```

3. Change `sub` to `administrator`.
4. Sign with your key, send it and delete `carlos`.

</details>

<details>
<summary><b>Lab 7: Algorithm confusion</b></summary>

**Goal:** Use the server's public key as a secret.

**Method:** The server expects RS256 but also accepts HS256, so the **public** key is used as the HMAC secret (algorithm confusion).

**Steps**

1. Open `/jwks.json` and copy the key object.
2. In **JWT Editor**, create an RSA key from it and choose **Copy Public Key as PEM**.
3. Encode the PEM in Base64.
4. Create a symmetric key and paste that text into `k`.
5. In the token, set `alg` to `HS256` and `sub` to `administrator`.
6. Sign with the symmetric key, choosing **Don't modify header**.
7. Send it and delete `carlos`.

</details>

<details>
<summary><b>Lab 8: Algorithm confusion with no exposed key</b></summary>

**Goal:** Do the same when the public key is not published.

**Method:** The RSA public key can be derived from two tokens that were signed with the same key.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Steps**

1. Log in, copy your token, log out, log in again and copy the second one.
2. Calculate possible keys:

```bash
docker run --rm -it portswigger/sig2n <token1> <token2>
```

3. The tool prints several keys and a test token for each. Try the test tokens on `/my-account`.
4. The one that returns 200 belongs to the right key. Copy its Base64 X.509 key.
5. Create a symmetric key with that value in `k`, then continue as in the previous lab from step 5.

</details>

## Mitigation

- Use an up-to-date JWT library and make sure developers understand it.
- Always verify the signature.
- Allow only the expected algorithm.
- Allow only trusted hosts in `jku`.
- Protect `kid` against path traversal and SQL injection.

---

Previous: [Authentication vulnerabilities](04-authentication.md) | Next: [Business logic vulnerabilities](06-business-logic.md)
