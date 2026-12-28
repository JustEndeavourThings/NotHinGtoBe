[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Useful tools

> Tools for enumeration and credential review on Windows.

## How to choose a tool

Automatic tools save time, but they do not replace manual checks. They print a lot of text, miss unusual weaknesses and sometimes report a problem that does not exist. Start with one general tool, then confirm each result by hand.

| Situation | Good first choice |
|---|---|
| You can run programs | Seatbelt or winPEAS |
| Only PowerShell is available | PowerUp or JAWS |
| You may only copy text out | `systeminfo`, then WES-NG on your own machine |
| Suspected weak service | AccessChk, `icacls` and `sc.exe qc` |
| Suspected saved passwords | LaZagne and SessionGopher |

- `C:\Windows\Temp` is writable for normal users on most systems, so it is a common place to put a tool. Agree on the folder with the client.
- For client work, compile tools from reviewed source code instead of using programs built by unknown people.
- Security software often blocks these tools. That is a useful positive result for the report.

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

Previous: [Introduction to Windows privilege escalation](01-introduction.md) | Next: [Situational awareness](03-situational-awareness.md)
