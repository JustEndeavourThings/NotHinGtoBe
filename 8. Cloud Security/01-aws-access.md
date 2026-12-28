[Home](../README.md) / [Cloud security](README.md) / Cloud: Start here

# AWS access and credentials

> Ways to access AWS and the types of access key.

## Ways to access AWS

| Method | Use | Needs |
|---|---|---|
| Management Console | Browser | User name, password and ideally MFA |
| Command line (CLI) | Terminal and scripts | Access keys |
| SDK | Application code | Access keys or a role |

## Types of access key

| Type | Prefix | Parts | Lifetime |
|---|---|---|---|
| Long-term | `AKIA` | Key ID and secret | Until someone disables it |
| Short-term | `ASIA` | Key ID, secret and session token | Expires automatically |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Identify a set of credentials</b></summary>

**Goal:** Find out which account and identity a key belongs to.

**Method:** Save the key in a separate profile and ask AWS for the identity.

**Steps**

1. Save the key. The command asks for each value:

```bash
aws configure --profile test
```

2. For short-term keys, add the session token:

```bash
aws configure set aws_session_token "<SESSION_TOKEN>" --profile test
```

3. Or set the values for one terminal only:

```bash
export AWS_ACCESS_KEY_ID="<KEY_ID>"
export AWS_SECRET_ACCESS_KEY="<SECRET>"
export AWS_SESSION_TOKEN="<SESSION_TOKEN>"
```

4. Show the identity:

```bash
aws sts get-caller-identity --profile test
```

5. Read the ARN. It shows the account number and whether the identity is a user or a role.

</details>



---

Previous: [Linux host review](../7.%20Network%20Pentesting/23-linux-host-review.md) | Next: [IAM basics](02-iam-basics.md)
