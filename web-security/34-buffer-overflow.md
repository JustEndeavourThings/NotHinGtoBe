[Home](../README.md) / [All topics](README.md) / Files and server

# Buffer overflow

> **In plain words:** A program receives more data than it has room for.

Pour a litre of water into a small cup and the table gets wet. In a computer, the "table" is memory, and what gets wet might be the instruction for what to do next.

**On this page:** [So, what is it?](#so-what-is-it) · [How attackers use it](#how-attackers-use-it) · [Types](#types) · [Impact: why should you care?](#impact-why-should-you-care) · [Which languages are affected?](#which-languages-are-affected) · [Mitigation: how do we fix it?](#mitigation-how-do-we-fix-it)

## So, what is it?

A buffer is a fixed area of memory that holds data for a short time. If a program writes more than fits, the extra data spills into nearby memory. This can crash the program, corrupt data or let an attacker run code.

## How attackers use it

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

## Impact: why should you care?

A spill can do more than make a mess:

1. **Crashes** and loss of service
2. **Loss of access control** when the attacker runs their own code
3. **Further attacks** on other systems and security tools

## Which languages are affected?

- **More at risk:** C and C++, which do not check memory limits automatically. Windows, macOS and Linux all contain such code.
- **Less at risk:** Java, JavaScript, C# and Perl, which have built-in protection.

## Mitigation: how do we fix it?

Bigger cups help. Checking before you pour helps more:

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

### Before you go

Now you know what's behind so many security updates. Back to the web: what's your name again?

Previous: [Insecure deserialization](33-insecure-deserialization.md) | Next: [Host header injection](35-host-header.md)
