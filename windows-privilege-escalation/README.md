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

### Windows: User privileges

Privileges that lead to full control.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Token impersonation (SeImpersonate)](./04-seimpersonate.md) | A service account can act as a more privileged user that connects to it. | High | 1 |
| [SeDebugPrivilege](./05-sedebug.md) | The user can read and control processes that belong to other users. | High | 1 |
| [SeTakeOwnershipPrivilege](./06-setakeownership.md) | The user can become the owner of any file or object. | Medium to High | 1 |

### Windows: Privileged groups

Built-in groups with more rights than their names suggest.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Backup Operators](./07-backup-operators.md) | Group members can read every file, whatever its permissions. | High to Critical | 2 |
| [Event Log Readers](./08-event-log-readers.md) | Group members can read passwords that appear in logged command lines. | Medium | 1 |
| [DnsAdmins](./09-dnsadmins.md) | Group members can make the DNS service load a DLL. | High to Critical | 3 |
| [Hyper-V Administrators](./10-hyper-v-administrators.md) | Group members control all virtual machines on the host. | High to Critical | 1 |
| [Print Operators](./11-print-operators.md) | Group members can load drivers on a domain controller. | High to Critical | 1 |
| [Server Operators](./12-server-operators.md) | Group members can change and restart services on domain controllers. | High to Critical | 1 |

### Windows: System weaknesses

Settings, services and missing updates.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [User Account Control (UAC)](./13-user-account-control.md) | An administrator process can gain full rights without the approval prompt. | Low to Medium | 1 |
| [Weak service and file permissions](./14-weak-permissions.md) | Users can change programs, services or registry keys that run with high rights. | High | 4 |
| [Kernel exploits and old systems](./15-kernel-exploits.md) | Missing patches allow a normal user to gain full control. | High to Critical | 3 |
| [Vulnerable third-party services](./16-vulnerable-services.md) | Installed software with known flaws runs with high rights. | High | 1 |
| [DLL injection and hijacking](./17-dll-injection.md) | A privileged program loads a DLL from a place that a user controls. | High | 1 |

### Windows: Credentials

Passwords, keys and sessions stored on the host.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Credential hunting](./18-credential-hunting.md) | Passwords and keys stored in files, history and system settings. | Medium to High | 3 |
| [Saved credentials](./19-saved-credentials.md) | Passwords stored by Windows, browsers and administration tools. | Medium to High | 3 |
| [Pillaging](./20-pillaging.md) | Collection of useful information from a host after access. | Medium to High | 3 |

### Windows: Other techniques

Restricted desktops, user interaction and further checks.

| Topic | Summary | Typical severity | Tests |
|---|---|---|---|
| [Restricted desktop breakout](./21-restricted-desktop.md) | A user leaves a locked-down desktop, such as Citrix, and runs other programs. | Medium to High | 1 |
| [Attacks that need a user](./22-user-interaction.md) | Files on a writable share make other users send their login hash. | Medium to High | 2 |
| [Other techniques](./23-misc-techniques.md) | Installer policy, scheduled tasks, description fields and virtual disks. | Medium to High | 4 |

### Windows: Defense

Hardening and useful events.

| Topic | Summary |
|---|---|
| [Windows hardening](./24-hardening.md) | Baseline controls against local privilege escalation. |
