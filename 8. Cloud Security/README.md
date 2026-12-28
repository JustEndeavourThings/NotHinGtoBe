[Home](../README.md)

# Cloud security

AWS identity and access management (IAM): access, enumeration, privilege escalation and hardening.

> For learning and authorized testing only. Test systems you own or have written permission to test.

> [!NOTE]
> These pages are rewritten in short form from my course study. The commands have not been run again, so try them in a lab before you use them in a test.

**New here?** Read [AWS access and credentials](01-aws-access.md) first.

### Cloud: Start here

AWS credentials and IAM basics.

| Topic | Summary | Tests |
|---|---|---|
| [AWS access and credentials](./01-aws-access.md) | Ways to access AWS and the types of access key. | 1 |
| [IAM basics](./02-iam-basics.md) | Users, groups, roles and policies in AWS Identity and Access Management. | – |

### Cloud: Testing

Review of permissions and policy versions.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [IAM enumeration](./03-iam-enumeration.md) | Review of the permissions held by users, groups and roles. | Medium to High | 3 |
| [Policy version privilege escalation](./04-iam-policy-versions.md) | An older, more permissive version of a managed policy can be made active again. | High to Critical | 1 |

### Cloud: Defense

Hardening checklist.

| Topic | Summary |
|---|---|
| [AWS IAM hardening](./05-aws-hardening.md) | Baseline controls for identities and credentials. |
