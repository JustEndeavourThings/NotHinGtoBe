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

## What it is

When DNS cannot find a name, Windows asks the local network with LLMNR or NBT-NS. Any host can answer. The client then tries to log in to that host and sends an NTLM response.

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

## Mitigation

- Turn off LLMNR with the policy **Turn off multicast name resolution**.
- Turn off NBT-NS on each network adapter, for example with a startup script.
- Require SMB signing, and alert on answers to names that do not exist.

---

Previous: [Initial enumeration](03-initial-enumeration.md) | Next: [Password spraying](05-password-spraying.md)
