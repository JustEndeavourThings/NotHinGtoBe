[Home](../README.md) / [All topics](README.md) / APIs and tools

# Tools and reminders

> **In plain words:** Small commands and things to look up later.

The kitchen drawer of these notes. Bits and pieces that are too small for their own page and too useful to throw away.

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

### Before you go

That's it. You've reached the end! Thank you for reading. Pick a lab you skipped and try it today.

Previous: [APIs: basics and testing](47-apis.md)
