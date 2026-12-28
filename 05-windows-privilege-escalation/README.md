[Home](../README.md)

# Windows privilege escalation

Checks that show whether a normal user can gain full control of a Windows host.

> For learning and authorized testing only. Test systems you own or have written permission to test.

> [!NOTE]
> These pages are rewritten in short form from my course study. The commands have not been run again, so try them in a lab before you use them in a test.

**New here?** Read [Introduction to Windows privilege escalation](01-introduction.md) first.

### Windows: Start here

Authorization basics, tools and first checks.

| Topic | Summary | Tests |
|---|---|---|
| [Introduction to Windows privilege escalation](./01-introduction.md) | How Windows decides what a user or process may do. | – |
| [Useful tools](./02-useful-tools.md) | Tools for enumeration and credential review on Windows. | – |
| [Situational awareness](./03-situational-awareness.md) | Networks, neighbors and protections to understand before any other step. | 3 |
| [Initial enumeration](./04-initial-enumeration.md) | System, user, network and security checks for the first minutes on a host. | 3 |
| [Communication with processes](./05-communication-with-processes.md) | How programs communicate, and where weak permissions appear. | 2 |

### Windows: User privileges

Privileges that lead to full control.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Windows privileges overview](./06-privileges-overview.md) | Access tokens, user rights and how to read them. | – | 1 |
| [SeImpersonate and SeAssignPrimaryToken](./07-seimpersonate.md) | A service account can act as a more privileged user that connects to it. | High | 1 |
| [SeDebugPrivilege](./08-sedebug.md) | The user can read and control processes that belong to other users. | High | 1 |
| [SeTakeOwnershipPrivilege](./09-setakeownership.md) | The user can become the owner of any file or object. | Medium to High | 1 |

### Windows: Privileged groups

Built-in groups with more rights than their names suggest.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Windows built-in groups](./10-built-in-groups.md) | Groups with special rights and the risk of each one. | – | 1 |
| [Backup Operators](./11-backup-operators.md) | Group members can read every file, whatever its permissions. | High to Critical | 4 |
| [Event Log Readers](./12-event-log-readers.md) | Group members can read passwords that appear in logged command lines. | Medium | 1 |
| [DnsAdmins](./13-dnsadmins.md) | Group members can make the DNS service load a DLL. | High to Critical | 3 |
| [Hyper-V Administrators](./14-hyper-v-administrators.md) | Group members control all virtual machines on the host. | High to Critical | 1 |
| [Print Operators](./15-print-operators.md) | Group members can load drivers on a domain controller. | High to Critical | 1 |
| [Server Operators](./16-server-operators.md) | Group members can change and restart services on domain controllers. | High to Critical | 1 |

### Windows: System weaknesses

Settings, services and missing updates.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [User Account Control (UAC)](./17-user-account-control.md) | An administrator process can gain full rights without the approval prompt. | Low to Medium | 1 |
| [Weak permissions](./18-weak-permissions.md) | Users can change programs, services or registry keys that run with high rights. | High | 5 |
| [Kernel exploits](./19-kernel-exploits.md) | Missing patches allow a normal user to gain full control. | High to Critical | 4 |
| [Vulnerable services](./20-vulnerable-services.md) | Installed software with known flaws runs with high rights. | High | 2 |
| [DLL injection and hijacking](./21-dll-injection.md) | A privileged program loads a DLL from a place that a user controls. | High | 2 |

### Windows: Credentials

Passwords, keys and sessions stored on the host.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Credential hunting](./22-credential-hunting.md) | Passwords and keys stored in files, history and system settings. | Medium to High | 4 |
| [Other files](./23-other-files.md) | Manual and automatic search for sensitive files, Sticky Notes and system copies. | Medium to High | 3 |
| [Further credential theft](./24-further-credential-theft.md) | Passwords stored by Windows, browsers and administration tools. | Medium to High | 5 |
| [Pillaging](./25-pillaging.md) | Collection of useful information from a host after access. | Medium to High | 5 |

### Windows: Other techniques

Restricted desktops, user interaction and further checks.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Citrix breakout](./26-citrix-breakout.md) | A user leaves a locked-down desktop, such as Citrix, and runs other programs. | Medium to High | 2 |
| [Interacting with users](./27-interacting-with-users.md) | Files on a writable share make other users send their login hash. | Medium to High | 3 |
| [Miscellaneous techniques](./28-miscellaneous-techniques.md) | Installer policy, scheduled tasks, description fields and virtual disks. | Medium to High | 6 |

### Windows: Legacy systems

Unsupported servers and desktops.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Legacy operating systems](./29-legacy-systems.md) | Unsupported Windows versions, their risk and how to report them. | High to Critical | 1 |
| [Windows Server](./30-windows-server.md) | Missing protections and known local exploits on Windows Server 2008. | Critical | 2 |
| [Windows desktop versions](./31-windows-desktop.md) | Missing protections and known local exploits on Windows 7. | High to Critical | 2 |

### Windows: Defense

Hardening and useful events.

| Topic | Summary |
|---|---|
| [Windows hardening](./32-hardening.md) | Baseline controls against local privilege escalation. |
