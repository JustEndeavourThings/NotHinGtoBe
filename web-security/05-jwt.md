[Home](../README.md) / [All topics](README.md) / Access and login

# JWT attacks

> **In plain words:** Forged digital passes that a careless server accepts.

Think of a JWT as a festival wristband. It says who you are, and a special seal proves it's real. But what if the guard never looks at the seal? Let's make some wristbands.

**On this page:** [So, what is it?](#so-what-is-it) · [Impact: why should you care?](#impact-why-should-you-care) · [How signing works](#how-signing-works) · [Useful header fields](#useful-header-fields) · [Labs](#labs) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

<details>
<summary><b>Jump to a lab (8)</b></summary>

1. [The signature is not checked](#lab-the-signature-is-not-checked)
2. [No signature needed](#lab-no-signature-needed)
3. [Weak signing key](#lab-weak-signing-key)
4. [jwk header injection](#lab-jwk-header-injection)
5. [jku header injection](#lab-jku-header-injection)
6. [kid header path traversal](#lab-kid-header-path-traversal)
7. [Algorithm confusion](#lab-algorithm-confusion)
8. [Algorithm confusion with no exposed key](#lab-algorithm-confusion-with-no-exposed-key)

</details>

## So, what is it?

A JSON Web Token (JWT) carries signed data between systems. The server does not have to store the session, because the data is in the token.

```text
header.payload.signature
```

If the server handles tokens badly, an attacker can become another user or an administrator.

## Impact: why should you care?

If you can write your own wristband, you decide who you are:

- Become any user, including an administrator.
- Raise your own permissions.
- Take over accounts without knowing a password.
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

Open Burp and get the JWT Editor ready. We'll start with a guard who doesn't look at all.

You need the **JWT Editor** extension in Burp. In every lab, the goal is to open `/admin` and delete `carlos`.

### Lab: The signature is not checked

**Your goal:** Become `administrator`.

**The method:** The developer decodes the token but never verifies it.

**Let's do it, step by step**

1. Log in and send `GET /my-account` to Repeater.
2. Change the path to `/admin`. It is refused.
3. In the **JSON Web Token** tab, change `sub` to `administrator`.
4. Send it. The admin panel opens.
5. Send `/admin/delete?username=carlos` in the same way.

### Lab: No signature needed

**Your goal:** Become `administrator` with an unsigned token.

**The method:** The server accepts `alg: none`, which means "no seal needed".

**Let's do it, step by step**

1. In Repeater, change the path to `/admin` and `sub` to `administrator`.
2. Change `alg` in the header to `none`.
3. Remove the signature but **keep the last dot**: `header.payload.`
4. Send it, then delete `carlos`.

### Lab: Weak signing key

**Your goal:** Find the secret and sign your own token.

**The method:** The secret is a common word, so a wordlist finds it.

**Let's do it, step by step**

1. Check that the header says `HS256`.
2. Crack the secret:

```bash
hashcat -a 0 -m 16500 <jwt> <wordlist>
```

3. Encode the secret in Base64.
4. In **JWT Editor**, create a new symmetric key and paste that value into `k`.
5. In Repeater, change `sub` to `administrator`, click **Sign** and choose your key.
6. Open `/admin` and delete `carlos`.

### Lab: jwk header injection

**Your goal:** Make the server trust your key.

**The method:** The server uses whichever public key is inside the token itself.

**Let's do it, step by step**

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

### Lab: jku header injection

**Your goal:** Make the server download your key.

**The method:** `jku` says "fetch the keys from this address", and `kid` says which one to use.

**Let's do it, step by step**

1. Create an RSA key and choose **Copy Public Key as JWK**.
2. On the exploit server, set the body to `{"keys": [ PASTE-KEY-HERE ]}` and store it.
3. In the token header, set `kid` to your key's ID and add `jku` with your exploit server's address.
4. Change `sub` to `administrator`.
5. Click **Sign**, choose your key and select **Don't modify header**.
6. Send it and delete `carlos`.

### Lab: kid header path traversal

**Your goal:** Choose a key whose content you already know.

**The method:** `kid` is used as a file path, and `/dev/null` is always empty.

**Let's do it, step by step**

1. Create a symmetric key and replace `k` with `AA==`, a single null byte.
2. In the token header, set `kid` to:

```text
../../../../../../../dev/null
```

3. Change `sub` to `administrator`.
4. Sign with your key, send it and delete `carlos`.

### Lab: Algorithm confusion

**Your goal:** Use the server's public key as a secret.

**The method:** The server expects RS256 but also accepts HS256. It then uses its **public** key as the shared secret, and everyone can read that key.

**Let's do it, step by step**

1. Open `/jwks.json` and copy the key object.
2. In **JWT Editor**, create an RSA key from it and choose **Copy Public Key as PEM**.
3. Encode the PEM in Base64.
4. Create a symmetric key and paste that text into `k`.
5. In the token, set `alg` to `HS256` and `sub` to `administrator`.
6. Sign with the symmetric key, choosing **Don't modify header**.
7. Send it and delete `carlos`.

### Lab: Algorithm confusion with no exposed key

**Your goal:** Do the same when the public key is not published.

**The method:** Two tokens signed with the same RSA key are enough to calculate the public key.

*This lab was not in my original notes. The steps come from general knowledge and have not been run again, so check each one as you go.*

**Let's do it, step by step**

1. Log in, copy your token, log out, log in again and copy the second one.
2. Calculate possible keys:

```bash
docker run --rm -it portswigger/sig2n <token1> <token2>
```

3. The tool prints several keys and a test token for each. Try the test tokens on `/my-account`.
4. The one that returns 200 belongs to the right key. Copy its Base64 X.509 key.
5. Create a symmetric key with that value in `k`, then continue as in the previous lab from step 5.

## Mitigation: how do we fix it?

How do we wake that guard up?

- Use an up-to-date JWT library and make sure developers understand it.
- Always verify the signature.
- Allow only the expected algorithm.
- Allow only trusted hosts in `jku`.
- Protect `kid` against path traversal and SQL injection.

---

### Before you go

Next time you see `eyJ` in a request, you'll smile. Shall we go shopping with minus one jacket?

Previous: [Authentication vulnerabilities](04-authentication.md) | Next: [Business logic vulnerabilities](06-business-logic.md)
