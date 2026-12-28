[Home](../README.md) / [Windows privilege escalation](README.md) / Windows: Start here

# Processes, tokens and named pipes

> How programs communicate, and where weak permissions appear.

**On this page:** [What it is](#what-it-is) · [Services that listen only on the local host](#services-that-listen-only-on-the-local-host) · [Named pipes](#named-pipes) · [Tests](#tests) · [Reading the results](#reading-the-results) · [Mitigation](#mitigation)

## What it is

A Windows host runs many programs with different rights. They must exchange data, and each exchange is a possible path from a limited user to a privileged process. Two paths are easy to miss, because a scan from outside does not show them: local network services and named pipes.

## Services that listen only on the local host

A program may listen on `127.0.0.1` because the developer trusted every local user. Such services often have no password or a default one.

| Example | Why it is interesting |
|---|---|
| FileZilla Server administration, port 14147 | Can show FTP passwords and create a share as the service user |
| Splunk Universal Forwarder | Old default settings allowed programs to be deployed without a login |
| Erlang port 25672 | A weak or readable cookie allows a connection to the node |

In `netstat -ano`, compare the local address:

| Local address | Reachable from |
|---|---|
| `127.0.0.1` or `[::1]` | This host only |
| `0.0.0.0` or `[::]` | All networks of the host |
| One IP address | That network only |

## Named pipes

A named pipe is a shared memory area with a name. One program creates the pipe as the **server** and another connects as the **client**. Communication is one-way or two-way. Pipes have a DACL like files, so a wrong entry lets any user talk to a privileged service.

A server can also act as the client that connects to it. This is the idea behind [Token impersonation](05-seimpersonate.md).

## Tests

Select a test to open its steps.

<details>
<summary><b>Test 1: Match a local port with its program</b></summary>

**Goal:** Identify a service that only local users can reach.

**Method:** Use the process ID in the last column of `netstat`.

**Steps**

1. List the listening ports:

```cmd
netstat -ano | findstr LISTENING
```

2. Find the program for one process ID:

```cmd
tasklist /svc /FI "PID eq 1234"
```

3. Look up the product and version, then check it as described in [Vulnerable services](18-vulnerable-services.md).

</details>

<details>
<summary><b>Test 2: Review pipe permissions</b></summary>

**Goal:** Find a privileged pipe that normal users can control.

**Method:** List the pipes, then read their DACL.

**Steps**

1. List the pipes with one of these:

```powershell
pipelist.exe /accepteula
Get-ChildItem \\.\pipe\
```

2. Read the permissions of one pipe:

```cmd
accesschk.exe /accepteula \\.\Pipe\PIPE_NAME -v
```

3. Search all pipes for write access:

```cmd
accesschk.exe /accepteula -w \pipe\* -v
```

4. Find the process that owns the pipe and the account it runs with.

</details>

## Reading the results

| Result | Meaning |
|---|---|
| `RW Everyone` with `FILE_ALL_ACCESS` | Any user has full control. Report it if the owner is privileged |
| `R Everyone` | Any user can read. Often normal |
| `RW BUILTIN\Administrators` | Expected |

A weak pipe alone does not prove escalation. The impact depends on what the service does with the messages it receives.

## Mitigation

- Let local services ask for a password, even on `127.0.0.1`.
- Give pipes the smallest possible permissions.
- Update or remove software that opens weak pipes.

---

Previous: [Enumeration checklist](03-enumeration-checklist.md) | Next: [Token impersonation (SeImpersonate)](05-seimpersonate.md)
