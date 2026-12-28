[Home](../README.md) / [Web security](README.md) / Reminders

# Tools and reminders

> Short commands and reading references.

## Gobuster

Finds hidden folders on a website. The wordlist path may differ on your computer:

```bash
gobuster dir -u http://TARGET-IP/ -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt
```

## Allow ping through Windows Firewall

Run this in PowerShell as an administrator. It lets other computers ping yours, so use it only in your own lab:

```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```

To remove the rule afterwards:

```powershell
Remove-NetFirewallRule -DisplayName "Allow ICMPv4"
```

## Further reading

- HackerOne reports
- Research by Orange Tsai

---

Previous: [Information disclosure](46-information-disclosure.md) | Next: [APIs: basics and testing](../2.%20API%20Security/01-apis.md)
