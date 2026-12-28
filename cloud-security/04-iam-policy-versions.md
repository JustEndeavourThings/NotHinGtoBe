[Home](../README.md) / [Cloud security](README.md) / Cloud: Testing

# Policy version privilege escalation

| Reference | Details |
|---|---|
| **Summary** | An older, more permissive version of a managed policy can be made active again. |
| **Impact** | A limited identity gains the rights of the older version, up to full administrator access. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-269](https://cwe.mitre.org/data/definitions/269.html) |
| **Tools** | AWS CLI |
| **Remediation** | Limit `iam:SetDefaultPolicyVersion` and delete old policy versions. |
| **Practice** | 1 step-by-step test |

## What it is

A customer managed policy keeps up to five versions. Only the default version is active. If an identity has `iam:SetDefaultPolicyVersion`, it can activate an older version that allows more.

`iam:CreatePolicyVersion` has the same effect, because the identity can write a new version and make it the default.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Activate an older policy version</b></summary>

**Goal:** Prove that a limited identity can raise its own rights.

**Method:** Compare all versions, then activate the permissive one with approval.

**Steps**

1. List the versions and note the default:

```bash
aws iam list-policy-versions --policy-arn POLICY_ARN --profile test
```

2. Read each version:

```bash
aws iam get-policy-version --policy-arn POLICY_ARN --version-id v2 --profile test
```

3. Stop here if reading is enough evidence. The next step changes the account and affects everyone who uses the policy.
4. With approval, activate the version:

```bash
aws iam set-default-policy-version --policy-arn POLICY_ARN --version-id v2 --profile test
```

5. Confirm one new permission with a read-only command.
6. Set the original version as the default again, and check it.

</details>

## Mitigation

- Give `iam:SetDefaultPolicyVersion` and `iam:CreatePolicyVersion` to administrators only.
- Delete old versions that allow too much.
- Use permissions boundaries, and send an alert when CloudTrail records these actions.

---

Previous: [IAM enumeration](03-iam-enumeration.md) | Next: [AWS IAM hardening](05-aws-hardening.md)
