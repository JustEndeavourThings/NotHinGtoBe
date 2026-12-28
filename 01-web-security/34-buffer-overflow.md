[Home](../README.md) / [Web security](README.md) / Files and server

# Buffer overflow

| Reference | Details |
|---|---|
| **Summary** | A program writes more data to a buffer than it can hold and overwrites adjacent memory. |
| **Impact** | Application crash or execution of attacker-supplied code. |
| **Typical severity** | High to Critical |
| **CWE** | [CWE-120](https://cwe.mitre.org/data/definitions/120.html), [CWE-121](https://cwe.mitre.org/data/definitions/121.html), [CWE-122](https://cwe.mitre.org/data/definitions/122.html) |
| **OWASP Top 10 (2025)** | Outside the Top 10 (memory safety) |
| **Where to test** | Native services, file parsers and libraries written in C or C++ |
| **Tools** | Debugger, fuzzer |
| **Remediation** | Use memory-safe languages, bounds checking and compiler protections. |

**On this page:** [Description](#description) · [Exploitation](#exploitation) · [Types](#types) · [Impact](#impact) · [Which languages are affected?](#which-languages-are-affected) · [Mitigation](#mitigation)

## Description

A buffer is a fixed area of memory that holds data for a short time. If a program writes more than fits, the extra data spills into nearby memory. This can crash the program, corrupt data or let an attacker run code.

## Exploitation

1. The attacker learns how the program uses memory.
2. They send input that is too long for the buffer.
3. The extra data overwrites something important, such as a pointer or return address.
4. The program continues at a place the attacker chose.

It is more likely when code:

- Depends on outside data to control its behaviour.
- Relies on data rules that are checked somewhere else.
- Is too complex to predict.

Web servers, application servers, libraries (such as graphics libraries) and custom code can all be affected.

## Types

| Type | What happens |
|---|---|
| Stack-based | Overwrites data on the stack, including the return address. The most common type |
| Heap-based | Overflows memory reserved while the program runs. Harder to exploit |
| Format string | Input is treated as a format command. A related memory flaw that can read data, crash the program or run code |

## Impact

1. **Crashes** and loss of service
2. **Loss of access control** when the attacker runs their own code
3. **Further attacks** on other systems and security tools

## Which languages are affected?

- **More at risk:** C and C++, which do not check memory limits automatically. Windows, macOS and Linux all contain such code.
- **Less at risk:** Java, JavaScript, C# and Perl, which have built-in protection.

## Mitigation

- Use languages with built-in protection where possible.
- Avoid unsafe functions such as `gets`, `scanf` without limits and `strcpy`.
- Check the size of all input.
- Test code regularly.
- Install security updates quickly.

Operating systems add these protections:

| Protection | What it does |
|---|---|
| ASLR | Moves memory areas to random places, so addresses are hard to guess |
| DEP | Stops code from running in memory meant for data |
| SEHOP | Protects the Windows error-handling chain from being overwritten |

---

Previous: [Insecure deserialization](33-insecure-deserialization.md) | Next: [Host header injection](35-host-header.md)
