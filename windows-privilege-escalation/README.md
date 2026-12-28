[Home](../README.md)

# Windows privilege escalation

Checks that show whether a normal user can gain full control of a Windows host.

> For learning and authorized testing only. Test systems you own or have written permission to test.

> [!NOTE]
> These pages are rewritten in short form from my course study. The commands have not been run again, so try them in a lab before you use them in a test.

**New here?** Read [Windows authorization basics](01-windows-basics.md) first.

### Windows: Start here

Authorization basics, tools and first checks.

| Topic | Summary | Tests |
|---|---|---|
| [Windows authorization basics](./01-windows-basics.md) | How Windows decides what a user or process may do. | – |
| [Tools](./02-tools.md) | Tools for enumeration and credential review on Windows. | – |
| [Enumeration checklist](./03-enumeration-checklist.md) | System, user, network and security checks for the first minutes on a host. | 3 |
| [Processes, tokens and named pipes](./04-processes-pipes.md) | How programs communicate, and where weak permissions appear. | 2 |

### Windows: User privileges

Privileges that lead to full control.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Token impersonation (SeImpersonate)](./05-seimpersonate.md) | A service account can act as a more privileged user that connects to it. | High | 1 |
| [SeDebugPrivilege](./06-sedebug.md) | The user can read and control processes that belong to other users. | High | 1 |
| [SeTakeOwnershipPrivilege](./07-setakeownership.md) | The user can become the owner of any file or object. | Medium to High | 1 |

### Windows: Privileged groups

Built-in groups with more rights than their names suggest.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Backup Operators](./08-backup-operators.md) | Group members can read every file, whatever its permissions. | High to Critical | 3 |
| [Event Log Readers](./09-event-log-readers.md) | Group members can read passwords that appear in logged command lines. | Medium | 1 |
| [DnsAdmins](./10-dnsadmins.md) | Group members can make the DNS service load a DLL. | High to Critical | 3 |
| [Hyper-V Administrators](./11-hyper-v-administrators.md) | Group members control all virtual machines on the host. | High to Critical | 1 |
| [Print Operators](./12-print-operators.md) | Group members can load drivers on a domain controller. | High to Critical | 1 |
| [Server Operators](./13-server-operators.md) | Group members can change and restart services on domain controllers. | High to Critical | 1 |

### Windows: System weaknesses

Settings, services and missing updates.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [User Account Control (UAC)](./14-user-account-control.md) | An administrator process can gain full rights without the approval prompt. | Low to Medium | 1 |
| [Weak service and file permissions](./15-weak-permissions.md) | Users can change programs, services or registry keys that run with high rights. | High | 5 |
| [Kernel exploits and old systems](./16-kernel-exploits.md) | Missing patches allow a normal user to gain full control. | High to Critical | 4 |
| [Legacy Windows systems](./17-legacy-systems.md) | Unsupported Windows versions and how to test and report them. | High to Critical | 1 |
| [Vulnerable third-party services](./18-vulnerable-services.md) | Installed software with known flaws runs with high rights. | High | 1 |
| [DLL injection and hijacking](./19-dll-injection.md) | A privileged program loads a DLL from a place that a user controls. | High | 2 |

### Windows: Credentials

Passwords, keys and sessions stored on the host.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Credential hunting](./20-credential-hunting.md) | Passwords and keys stored in files, history and system settings. | Medium to High | 5 |
| [Saved credentials](./21-saved-credentials.md) | Passwords stored by Windows, browsers and administration tools. | Medium to High | 5 |
| [Pillaging](./22-pillaging.md) | Collection of useful information from a host after access. | Medium to High | 5 |

### Windows: Other techniques

Restricted desktops, user interaction and further checks.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Restricted desktop breakout](./23-restricted-desktop.md) | A user leaves a locked-down desktop, such as Citrix, and runs other programs. | Medium to High | 2 |
| [Attacks that need a user](./24-user-interaction.md) | Files on a writable share make other users send their login hash. | Medium to High | 3 |
| [Other techniques](./25-misc-techniques.md) | Installer policy, scheduled tasks, description fields and virtual disks. | Medium to High | 6 |

### Windows: Defense

Hardening and useful events.

| Topic | Summary |
|---|---|
| [Windows hardening](./26-hardening.md) | Baseline controls against local privilege escalation. |
