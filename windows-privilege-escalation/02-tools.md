[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Tools

> Tools for enumeration and credential review on Windows.

## Tool reference

| Tool | Use |
|---|---|
| winPEAS, Seatbelt | General enumeration |
| PowerUp, SharpUp | Weak services and settings |
| Watson, Windows Exploit Suggester | Missing patches |
| Sherlock | Missing patches on old systems |
| AccessChk, PipeList, Process Explorer, ProcDump | Microsoft Sysinternals tools for permissions, pipes and processes |
| Snaffler | Sensitive files on shares |
| LaZagne, SharpChrome, SessionGopher | Saved credentials |
| Metasploit `local_exploit_suggester` | Suggestions from a session |

## Use tools safely

1. Download from the official source and check the hash.
2. Ask before you run tools that security software reports.
3. Know the manual command for each check, so you can confirm results.
4. Remove the tools after the test.

---

Previous: [Windows authorization basics](01-windows-basics.md) | Next: [Enumeration checklist](03-enumeration-checklist.md)
