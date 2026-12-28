[Home](../README.md) / [Cloud security](README.md) / Cloud: Defense

# AWS IAM hardening

> Baseline controls for identities and credentials.

## Checklist

| Control | Check |
|---|---|
| Root account | MFA is on, no access keys, not used daily |
| Users | MFA for every person |
| Access keys | Replaced by roles where possible, rotated and removed when unused |
| Policies | No `*` for both action and resource |
| Trust policies | Named principals only |
| Policy versions | Old versions deleted |
| Logging | CloudTrail is on in all regions and protected from deletion |
| Review | Regular check with IAM Access Analyzer and the credential report |

## Create a credential report

```bash
aws iam generate-credential-report --profile test
aws iam get-credential-report --query Content --output text --profile test | base64 -d
```

## Further reading

- [Hacking the Cloud](https://hackingthe.cloud/)
- [AWS IAM documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/)

---

Previous: [Policy version privilege escalation](04-iam-policy-versions.md)
