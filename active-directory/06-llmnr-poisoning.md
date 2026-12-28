[Home](../README.md) / [Active Directory](README.md) / Active Directory: First access

# LLMNR and NBT-NS poisoning

| Reference | Details |
|---|---|
| **Summary** | Hosts ask the local network for unknown names and trust any answer. |
| **Impact** | Disclosure of NTLM responses that can be cracked offline or relayed. |
| **Typical severity** | High |
| **CWE** | [CWE-290](https://cwe.mitre.org/data/definitions/290.html), [CWE-522](https://cwe.mitre.org/data/definitions/522.html) |
| **Tools** | Responder, Inveigh, Hashcat |
| **Remediation** | Turn off LLMNR and NBT-NS, and require SMB signing. |
| **Practice** | 2 step-by-step tests |

**On this page:** [What it is](#what-it-is) · [How the attack works](#how-the-attack-works) · [Responder options](#responder-options) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Detection](#detection) · [Mitigation](#mitigation)

## What it is

When DNS cannot find a name, Windows asks the local network with LLMNR or NBT-NS. Any host can answer. The client then tries to log in to that host and sends an NTLM response.

## How the attack works

1. A user types a wrong name, such as `\\pritner01`.
2. DNS does not know the name.
3. The computer asks the whole local network.
4. The tester's machine answers: "That is me."
5. The computer connects and starts an NTLM login.
6. The tester receives the user name and a NetNTLMv2 response.

The response is calculated from the password hash and a random challenge. A password can be guessed offline by repeating the calculation. If SMB signing is not required, the login can also be relayed to another host while it happens.

## Responder options

| Option | Meaning |
|---|---|
| `-I` | Network interface |
| `-A` | Analyze only |
| `-w` | Start the WPAD proxy server |
| `-v` | Show repeated responses |
| `-F`, `-P` | Force a login for WPAD or proxy. It can show a prompt to users, so avoid it |

Responses are saved in `logs` with a name such as `SMB-NTLMv2-SSP-IP.txt`.

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Capture responses from Linux</b></summary>

**Goal:** Prove that hosts answer to a false server.

**Method:** Run Responder for a limited time.

**Steps**

1. Agree on the time. Poisoning can disturb normal connections.
2. Start the tool:

```bash
sudo responder -I eth0
```

3. Read captured responses in the `logs` folder of Responder.
4. Test the password strength offline:

```bash
hashcat -m 5600 responses.txt wordlist.txt
```

5. Stop the tool and note the start and stop times in the report.

NetNTLMv2 responses cannot be used for pass-the-hash.

</details>

<details>
<summary><b>Test 2: Capture responses from Windows</b></summary>

**Goal:** Run the same test from a Windows host.

**Method:** Use Inveigh in an elevated terminal.

**Steps**

1. Start the current C# version:

```cmd
Inveigh.exe
```

2. Press `Esc` for the console, then list unique responses:

```
GET NTLMV2UNIQUE
GET NTLMV2USERNAMES
STOP
```

</details>

## Reading the results

- Names that end with `$` are computer accounts. Their passwords are random, so do not try to crack them.
- One response per user is enough.
- No results after some hours can mean that the protocols are turned off. Report this as positive.

## Detection

- Ask for a host name that does not exist. An answer proves that someone is poisoning the network.
- Watch UDP port 5355 and 137.
- Watch for changes of `EnableMulticast` under `HKLM\Software\Policies\Microsoft\Windows NT\DNSClient`. The value `0` means off.
- MITRE ATT&CK lists the technique as T1557.001.

## Mitigation

- Turn off LLMNR with the policy **Turn off multicast name resolution**.
- Turn off NBT-NS on each network adapter, for example with a startup script.
- Require SMB signing, and alert on answers to names that do not exist.

---

Previous: [Initial enumeration](05-initial-enumeration.md) | Next: [Password spraying](07-password-spraying.md)
