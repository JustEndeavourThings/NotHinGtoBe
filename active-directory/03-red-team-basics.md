[Home](../README.md) / [Active Directory](README.md) / Active Directory: Start here

# Red team basics

> Terms, stages and infrastructure of a red team exercise.

**On this page:** [Penetration test and red team](#penetration-test-and-red-team) · [Stages](#stages) · [Terms](#terms) · [Shells and payloads](#shells-and-payloads) · [Common server roles](#common-server-roles) · [Rules for an exercise](#rules-for-an-exercise)

## Penetration test and red team

| Point | Penetration test | Red team exercise |
|---|---|---|
| Question | Which weaknesses exist? | Can the company detect and stop an attacker? |
| Scope | Agreed systems | An agreed goal, with wider limits |
| Time | Days or weeks | Weeks or months |
| Knowledge | The IT team normally knows | Only a small group knows |
| Result | List of findings | Story of the attack, with detection gaps |

## Stages

| Stage | What happens |
|---|---|
| 1. Reconnaissance | Collect public information |
| 2. Weaponization | Prepare the agreed payload |
| 3. Delivery | Send it, for example by email |
| 4. Exploitation | The payload or weakness is used |
| 5. Installation | Access is kept |
| 6. Command and control | The host connects to the team's server |
| 7. Actions on objectives | The agreed goal is reached |

This model is the **cyber kill chain**. A defender who breaks one stage stops the attack. MITRE ATT&CK describes the same activity in more detail.

## Terms

| Term | Meaning |
|---|---|
| TTP | Tactics, techniques and procedures: the behavior of an attacker |
| APT | Advanced persistent threat: a skilled group with a long-term goal |
| Adversary emulation | Copies the behavior of one known group |
| Adversary simulation | Uses realistic behavior without copying one group |
| C2 server | Command and control server that manages access to hosts |
| Payload server | Server that stores the files for delivery |
| Redirector | Server between the target and the C2 server |
| DMZ | Network zone between the internet and the internal network |
| Listener | Program that waits for a connection |

## Shells and payloads

| Term | Meaning |
|---|---|
| Bind shell | The target opens a port and the tester connects to it |
| Reverse shell | The target connects to the tester. Firewalls allow this more often |
| Single | One complete payload |
| Stager | A small first part that loads the rest |
| Stage | The larger second part |

## Common server roles

| Server | Why it is interesting |
|---|---|
| Web and mail server | Reachable from the internet |
| Database server | Holds business data |
| Bastion or jump host | Administrators connect through it |
| Automation server, such as Jenkins or TeamCity | Stores credentials and can run commands on other hosts |

## Rules for an exercise

1. Agree on the goal, limits and emergency contact in writing.
2. Record each action with time, host and account.
3. Remove all files, accounts and settings afterwards.
4. Review the timeline together with the defenders. This is the most useful part for the client.

---

Previous: [Tools](02-tools.md) | Next: [External reconnaissance](04-external-reconnaissance.md)
