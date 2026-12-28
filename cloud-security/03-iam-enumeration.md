[Home](../README.md) / [Cloud security](README.md) / Cloud: Testing

# IAM enumeration

| Reference | Details |
|---|---|
| **Summary** | Review of the permissions held by users, groups and roles. |
| **Impact** | Excessive permissions let one compromised identity reach more of the account. |
| **Typical severity** | Medium to High |
| **CWE** | [CWE-250](https://cwe.mitre.org/data/definitions/250.html), [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | AWS CLI |
| **Remediation** | Grant only the actions and resources that each identity needs. |
| **Practice** | 3 step-by-step tests |

## What it is

IAM enumeration finds out what an identity can do, both directly and through its groups and roles. All commands below only read information. Each call is recorded in CloudTrail.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Review a user</b></summary>

**Goal:** List every permission source of a user.

**Method:** Read attached and inline policies of the user and its groups.

**Steps**

1. List users and the groups of one user:

```bash
aws iam list-users --profile test
aws iam list-groups-for-user --user-name USER --profile test
```

2. List the user's managed and inline policies:

```bash
aws iam list-attached-user-policies --user-name USER --profile test
aws iam list-user-policies --user-name USER --profile test
```

3. Do the same for each group:

```bash
aws iam list-attached-group-policies --group-name GROUP --profile test
aws iam list-group-policies --group-name GROUP --profile test
```

</details>

<details>
<summary><b>Test 2: Review roles</b></summary>

**Goal:** Find roles that you can assume and what they allow.

**Method:** Read the trust policy, then the permissions.

**Steps**

1. List the roles:

```bash
aws iam list-roles --profile test
```

2. In `AssumeRolePolicyDocument`, check who may assume the role. A `Principal` of `*` or a whole account needs attention.
3. Read the permissions:

```bash
aws iam list-attached-role-policies --role-name ROLE --profile test
aws iam list-role-policies --role-name ROLE --profile test
aws iam get-role-policy --role-name ROLE --policy-name POLICY --profile test
```

</details>

<details>
<summary><b>Test 3: Read a policy</b></summary>

**Goal:** Find wide permissions.

**Method:** Read the active version of the policy.

**Steps**

1. Find the active version in `DefaultVersionId`:

```bash
aws iam get-policy --policy-arn POLICY_ARN --profile test
```

2. Read it:

```bash
aws iam get-policy-version --policy-arn POLICY_ARN --version-id v1 --profile test
```

3. Report `"Action": "*"`, `"Resource": "*"` and rights that change IAM, such as `iam:PassRole` and `iam:AttachUserPolicy`.

</details>

## Mitigation

- Use roles and short-term credentials instead of access keys.
- Give permissions through groups, with specific actions and resources.
- Review unused permissions with IAM Access Analyzer.

---

Previous: [IAM basics](02-iam-basics.md) | Next: [Policy version privilege escalation](04-iam-policy-versions.md)
