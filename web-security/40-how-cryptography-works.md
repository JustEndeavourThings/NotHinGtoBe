[Home](../README.md) / [All topics](README.md) / Design, setup and data protection

# How cryptography achieves security

> **In plain words:** A beginner's guide to keys, hashes and digital signatures.

Keys, locks and wax seals. People have been doing this for thousands of years, and computers only made it faster. No maths needed on this page, I promise.

**On this page:** [So, what is it?](#so-what-is-it) · [Building blocks](#building-blocks) · [How each type works](#how-each-type-works) · [The whole process](#the-whole-process) · [Other techniques](#other-techniques) · [Where it is used](#where-it-is-used)

## So, what is it?

Cryptography is the science of keeping information private, unchanged and provably from the right person. This page explains how it works. For what goes wrong, see [Cryptographic failures](39-cryptographic-failures.md).

## Building blocks

### 1. Encryption and decryption

- **Encryption** turns readable data (plaintext) into unreadable data (ciphertext) using a key.
- **Decryption** turns it back.

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key | A public key and a private key |
| Algorithms | AES (DES and 3DES are outdated) | RSA, ECC |
| Strength | Fast, good for large data | No need to share a secret first |
| Weakness | Sharing the key safely is hard | Slower |

### 2. Hashing

- Turns data into a fixed-length value called a hash or digest.
- Cannot be reversed.
- Used to check integrity and to store passwords.
- Algorithms: SHA-256 and SHA-3. MD5 is outdated. Passwords need a slow hash such as bcrypt or Argon2.

### 3. Digital signatures

- Prove who sent the data and that it was not changed.
- The sender signs a hash of the data with their private key. The receiver checks it with the sender's public key.

### 4. Key exchange

- Lets two people agree on a key safely.
- Protocols: Diffie-Hellman and ECDH.

### 5. Random number generation

- Makes keys and tokens impossible to predict.

## How each type works

### Symmetric encryption

1. Alice and Bob share a secret key beforehand.
2. Alice encrypts her message with it.
3. Bob decrypts the message with the same key.

### Asymmetric encryption

1. Bob creates a public key and a private key.
2. Bob shares the public key and keeps the private key secret.
3. Alice encrypts her message with Bob's public key.
4. Only Bob's private key can decrypt it.

### Digital signature, step by step

1. The sender hashes the data and signs the hash with their **private** key.
2. The sender sends the encrypted data and the signature.
3. The receiver decrypts the data with their own private key.
4. The receiver uses the sender's **public** key to check the signature and get the original hash.
5. The receiver hashes the data again and compares the two hashes.
6. If they match, the data was not changed.

## The whole process

1. **Generate** secure keys.
2. **Prepare** the plaintext.
3. **Encrypt** it.
4. **Send or store** the ciphertext.
5. **Decrypt** it with the right key.
6. **Authenticate** the sender with the digital signature.
7. **Check integrity** to confirm nothing changed.

## Other techniques

- **Substitution** replaces letters, as in the Caesar cipher.
- **Transposition** rearranges letters, as in the rail fence cipher.
- **Public key infrastructure (PKI)** manages public keys and certificates.
- **Steganography** hides information inside other data, such as an image or audio file.

## Where it is used

- **Secure communication:** WhatsApp, Signal and HTTPS.
- **Data protection:** encrypted files and databases.
- **Authentication:** password hashing and multi-factor login.
- **Blockchain:** transactions and ledgers.
- **Digital rights management:** limiting unauthorized copies.

---

### Before you go

Keys, hashes and signatures, and no maths. I kept my promise! Next, what if the plan itself is wrong?

Previous: [Cryptographic failures](39-cryptographic-failures.md) | Next: [Insecure design](41-insecure-design.md)
