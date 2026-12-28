[Home](../README.md) / [Active Directory](README.md) / Active Directory: Start here

# Initial enumeration

> Discovery of hosts, the domain and user names without an account.

**On this page:** [Where a test starts](#where-a-test-starts) · [Commands explained](#commands-explained) · [Tests](#tests) · [Reading the results](#reading-the-results)

## Where a test starts

| Start position | What it shows |
|---|---|
| Network connection only | Risk from an unknown device |
| Computer without a domain account | Risk from a guest |
| Normal domain account | Risk from a staff member or stolen password |

Start **passively**, because listening disturbs nothing. ARP, mDNS and LLMNR traffic already shows host names. Then scan only the agreed networks. Ask before you use aggressive scans, because old devices can stop working.

Write down host names, domain controllers, server roles, operating systems, open services and user names.

## Commands explained

| Option | Meaning |
|---|---|
| `responder -A` | Analyze only. No request is answered |
| `fping -asgq` | `a` show live hosts, `s` statistics, `g` build the range, `q` quiet |
| `nmap -A` | Version, system and script checks. It is noisy |
| `nmap -iL FILE` | Read targets from a file |
| `nmap -oA NAME` | Save in all formats |
| `kerbrute userenum` | Test names without a password |
| `ldapsearch -x -b BASE -s sub` | Simple login, start point, all levels |

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Identify the domain and its hosts</b></summary>

**Goal:** Find domain controllers, hosts and the domain name.

**Method:** Listen first, then scan actively.

**Steps**

1. Listen to the network. Analysis mode does not answer requests:

```bash
sudo responder -I eth0 -A
```

2. Find live hosts:

```bash
fping -asgq 192.0.2.0/24
```

3. Scan them and look for ports 53, 88, 389 and 445 together, which show a DC:

```bash
sudo nmap -A -iL hosts.txt -oA ad-hosts
```

</details>

<details>
<summary><b>Test 2: Find valid user names</b></summary>

**Goal:** Build a list of users without an account.

**Method:** Ask Kerberos about each name. This does not count as a failed login.

**Steps**

1. Create a list from public names in the company's format, such as `first.last`.
2. Test the list:

```bash
kerbrute userenum -d example.local --dc DC_IP users.txt -o valid-users.txt
```

3. Event 4768 records these requests on the DC when Kerberos logging is on.

</details>

<details>
<summary><b>Test 3: Check anonymous access to the domain</b></summary>

**Goal:** Read users and the password policy without an account.

**Method:** Try null sessions and anonymous LDAP.

**Steps**

1. Try RPC and SMB:

```bash
rpcclient -U "" -N DC_IP -c "querydominfo;enumdomusers"
enum4linux-ng -P DC_IP
nxc smb DC_IP -u '' -p '' --users
```

2. Try LDAP:

```bash
ldapsearch -x -H ldap://DC_IP -b "DC=example,DC=local" -s sub "(objectClass=user)" sAMAccountName
```

3. Report any answer. Modern domains should refuse these requests.

</details>

## Reading the results

| Result | Meaning |
|---|---|
| Ports 53, 88, 389 and 445 on one host | Domain controller |
| Kerbrute `VALID USERNAME` | The account exists |
| `NT_STATUS_ACCESS_DENIED` | Null session is not allowed. This is correct |
| LDAP `successful bind must be completed` | Anonymous search is off. This is correct |

`SYSTEM` on a domain-joined host also works as a domain account. The computer account can query the directory like a normal user.

---

Previous: [External reconnaissance](04-external-reconnaissance.md) | Next: [LLMNR and NBT-NS poisoning](06-llmnr-poisoning.md)
