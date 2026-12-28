[Home](../README.md) / [Nothing Much](README.md)

# Tools and reminders

> **In plain words:** Small commands and things to look up later.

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

## To read

- HackerOne reports
- Research by Orange Tsai

---

Previous: [API testing](23-api-testing.md) | Next: [1. Information gathering](../black-box-testing/01-information-gathering.md)
