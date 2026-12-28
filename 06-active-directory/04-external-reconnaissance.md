[Home](../README.md) / [Active Directory](README.md) / Active Directory: Start here

# External reconnaissance

> Public information that helps before the internal test.

## Why it matters

Public sources show the user name format, technology and even passwords. They also confirm that the addresses in the scope really belong to the client.

| Data | Why it helps |
|---|---|
| IP ranges and AS number | Confirms ownership |
| Domains and subdomains | Shows VPN, mail and remote access portals |
| Email addresses | Show the user name format |
| Public documents | Metadata can contain internal names |
| Data leaks | Old passwords show habits and reuse |

| Source | Use |
|---|---|
| ARIN, RIPE, IANA, BGP toolkits | Address ranges |
| DNS records, certificate logs | Domains and hosts |
| Job offers | Products and versions in use |
| GitHub | Code and secrets, for example with TruffleHog |
| Search engines | Documents, for example `filetype:pdf site:example.com` |
| Have I Been Pwned | Known leaks |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Collect names and formats</b></summary>

**Goal:** Create a list of likely user names.

**Method:** Find the format in public data, then apply it to names of staff.

**Steps**

1. Read the registration and DNS data:

```bash
whois example.com
dig example.com ANY
nslookup -type=MX example.com
```

2. Search for published addresses, such as `intext:"@example.com"`.
3. Read the metadata of public documents. The `Author` field may hold a user name:

```bash
exiftool document.pdf | grep -i author
```

4. Create names in the same format, for example `first.last`.
5. Test them as shown in [Initial enumeration](05-initial-enumeration.md).

</details>

<details>
<summary><b>Test 2: Confirm the scope</b></summary>

**Goal:** Avoid testing systems of another company.

**Method:** Compare each address with the written scope.

**Steps**

1. Check who owns each address with `whois`.
2. Mark hosts at cloud or hosting providers. They may need separate permission.
3. Ask the client about each unclear host before you scan it.
4. Save the source and date of each result.

</details>

## Mitigation

- Remove metadata before you publish documents.
- Use an email name that differs from the login name.
- Search public code for secrets and change them when found.

---

Previous: [Red team basics](03-red-team-basics.md) | Next: [Initial enumeration](05-initial-enumeration.md)
