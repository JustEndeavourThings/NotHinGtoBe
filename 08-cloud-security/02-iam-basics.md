[Home](../README.md) / [Cloud security](README.md) / Cloud: Start here

# IAM basics

> Users, groups, roles and policies in AWS Identity and Access Management.

**On this page:** [Building blocks](#building-blocks) · [Ways to give permissions](#ways-to-give-permissions) · [Types of policy](#types-of-policy) · [Structure of a policy](#structure-of-a-policy)

## Building blocks

| Part | Meaning |
|---|---|
| User | One person or application, with long-term credentials |
| Group | A set of users that share permissions |
| Role | An identity that others take for a short time |
| Policy | A JSON document that allows or denies actions |

## Ways to give permissions

1. Directly to a user.
2. To a group that contains the user.
3. To a role that someone can assume.
4. On the resource itself, such as an S3 bucket policy.

## Types of policy

| Type | Managed by | Reuse |
|---|---|---|
| AWS managed | AWS | Yes |
| Customer managed | The account owner | Yes |
| Inline | Part of one user, group or role | No |
| Resource-based | Attached to a resource and names a principal | No |

## Structure of a policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

- `Version` is the policy language version, not a date you choose. `2012-10-17` is current. `2008-10-17` is older and does not support policy variables.
- An explicit `Deny` always wins over an `Allow`.
- Everything that is not allowed is denied.

---

Previous: [AWS access and credentials](01-aws-access.md) | Next: [IAM enumeration](03-iam-enumeration.md)
