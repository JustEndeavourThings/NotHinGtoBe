[Home](../README.md) / [Web security](README.md) / Design, setup and data protection

# Cryptographic failures

| Reference | Details |
|---|---|
| **Summary** | Sensitive data is exposed because encryption is missing, weak or used incorrectly. |
| **Impact** | Disclosure of credentials, payment data and personal information. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-327](https://cwe.mitre.org/data/definitions/327.html), [CWE-319](https://cwe.mitre.org/data/definitions/319.html), [CWE-326](https://cwe.mitre.org/data/definitions/326.html) |
| **OWASP Top 10 (2025)** | A04 Cryptographic Failures |
| **Where to test** | TLS configuration, password storage, tokens, keys in source code |
| **Tools** | testssl.sh, hashcat |
| **Remediation** | Encrypt sensitive data in storage and in transit with current algorithms. |

**On this page:** [Description](#description) · [Examples](#examples) · [Impact](#impact) · [Mitigation](#mitigation)

## Description

Cryptography protects information with mathematics. It provides:

- **Confidentiality:** only the right people can read it.
- **Integrity:** changes can be detected.
- **Authentication:** you know who sent it.
- **Non-repudiation:** the sender cannot deny sending it.

A cryptographic failure happens when protection is missing, weak or used incorrectly. New to this? Read [How cryptography achieves security](40-how-cryptography-works.md) first.

## Examples

| Failure | What goes wrong | Example |
|---|---|---|
| No encryption | Data can be read on the way | A login form sent over HTTP |
| Weak or old algorithms | They can be broken with modern computers | MD5, DES |
| Wrong encryption mode | Patterns in the data stay visible | AES in ECB mode turns equal blocks into equal output |
| Poor key management | The key is exposed or easy to guess | Keys in source code, or a key such as `1234` |
| Insecure channels | Data can be read or changed | FTP instead of SFTP, HTTP instead of HTTPS |
| Predictable random numbers | Future keys or tokens can be guessed | Using `rand()` for a token |
| Poor password storage | Stolen passwords can be recovered | Plain text, or hashes without a salt |
| Exposed secrets | Encryption becomes useless | A private key in a public repository or a log file |
| No certificate check | An attacker can pretend to be the server | Accepting any certificate allows a man-in-the-middle attack |

A **rainbow table** is a prepared list used to turn unsalted hashes back into passwords. A unique salt for each password defeats it.

## Impact

- **Data breaches:** passwords, card numbers and personal data are exposed.
- **Loss of trust:** users stop relying on the service.
- **Compliance problems:** GDPR, PCI DSS and HIPAA expect strong protection.
- **Cost:** fines, repair work and lost reputation.

## Mitigation

1. **Encrypt sensitive data** in storage and in transit.
2. **Use strong, current algorithms.**
3. **Manage keys safely.** Store them in a hardware security module or cloud key service, rotate them, and limit who can use them.
4. **Hash passwords** with bcrypt, Argon2 or PBKDF2, and a unique salt for each one.
5. **Validate certificates** and use trusted certificate authorities.
6. **Use secure random numbers,** such as `SecureRandom` in Java or `secrets` in Python.
7. **Use trusted libraries,** such as OpenSSL or Bouncy Castle. Do not write your own cryptography.
8. **Test and audit regularly.**
9. **Train developers.**

---

Previous: [Web cache deception](38-web-cache-deception.md) | Next: [How cryptography achieves security](40-how-cryptography-works.md)
