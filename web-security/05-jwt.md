[Home](../README.md) / [All topics](README.md) / Access and login

# JWT attacks

> **In plain words:** Forged digital passes that a careless server accepts.

**On this page:** [What it is](#what-it-is) · [How signing works](#how-signing-works) · [Useful header fields](#useful-header-fields) · [Lab techniques](#lab-techniques) · [Mitigation](#mitigation)

## What it is

A JSON Web Token (JWT) carries signed data between systems. The server does not have to store the session, because the data is in the token.

```text
header.payload.signature
```

If the server handles tokens badly, an attacker can become another user or an administrator.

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

## Lab techniques

These use the **JWT Editor** extension in Burp.

### 1. The signature is not checked

The developer decodes the token but does not verify it. Change `sub` from `wiener` to `administrator` and open `/admin`.

### 2. No signature needed

1. Set `alg` to `none`.
2. Change the user to `administrator`.
3. Remove the signature but keep the last dot.

### 3. Weak secret

1. Confirm that the header says `HS256`.
2. Find the secret with a wordlist:

```bash
hashcat -a 0 -m 16500 <jwt> <wordlist>
```

3. Change the user and sign the token with that secret.

### 4. `jwk` injection

1. Create a new RSA key in JWT Editor.
2. Change the user to `administrator`.
3. Choose **Attack > Embedded JWK** and select your key.
4. The server uses the key inside the token, so it trusts your signature.

### 5. `jku` injection

`jku` tells the server where to fetch the keys, and `kid` tells it which one to use.

1. Create an RSA key and copy its public part.
2. Put it on the exploit server as a key set: `{"keys": [ ... ]}`.
3. Set `kid` to your key's ID and `jku` to your exploit server.
4. Change the user, then sign with your key without letting the tool change the header.

### 6. `kid` path traversal

1. Create a symmetric key and set `k` to `AA==`, which is a null byte.
2. Point `kid` at an empty file:

```text
../../../../../../../dev/null
```

3. Change `sub` to `administrator` and sign with that key.

### 7. Algorithm confusion

The server expects RS256 but accepts HS256. It then uses its **public** key as the shared secret, which anyone can get.

1. Get the public key from `/jwks.json` or `/.well-known/jwks.json`.
2. In JWT Editor, create an RSA key from it and copy it as PEM.
3. Encode the PEM in Base64.
4. Create a symmetric key and paste that text into `k`.
5. Change `alg` to `HS256` and `sub` to `administrator`.
6. Sign with the symmetric key and send the request.

*One lab in this topic is still to do.*

## Mitigation

- Use an up-to-date JWT library and make sure developers understand it.
- Always verify the signature.
- Allow only the expected algorithm.
- Allow only trusted hosts in `jku`.
- Protect `kid` against path traversal and SQL injection.

---

Previous: [Authentication vulnerabilities](04-authentication.md) | Next: [Business logic vulnerabilities](06-business-logic.md)
