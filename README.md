
# Linux Samba File Server

**Author:** Derrick Garr  
**Project Type:** Linux Systems Administration Home Lab  
**Platform:** CentOS Stream 9  
**Status:** Operational and Validated  
**Last Validated:** December 12, 2026

---

## Project Overview

This project demonstrates the deployment, configuration, administration, and troubleshooting of a standalone Linux Samba file server providing authenticated network file sharing between Linux and Windows systems.

The objective was to build a functional file-sharing environment while maintaining Linux filesystem permissions, SELinux enforcement, firewall protection, and user-based authentication.

The project also includes a real troubleshooting incident involving Windows network drive connectivity and authentication.

## Technologies Used

- CentOS Stream 9
- Oracle VirtualBox
- Samba 4.24.5
- Windows File Explorer
- Windows PowerShell
- Linux Bash Shell
- SSH
- systemd
- SELinux
- firewalld
- SMB/CIFS
- TCP/IP Networking

## System Environment

| Component | Configuration |
|---|---|
| Hostname | linux-lab01 |
| Operating System | CentOS Stream 9 |
| Kernel | 5.14.0-689.el9.x86_64 |
| Architecture | x86-64 |
| Hypervisor | Oracle VirtualBox |
| Samba Version | 4.24.5 |
| Server Role | Standalone |
| Authentication | User-based |
| Service | smb.service |
| Service Status | Active and Enabled |
| Network Ports | TCP 139 and 445 |
| Share Name | GarrFiles |
| Storage Path | /srv/samba/garrfiles |
| Windows Drive | G: |

## Network Architecture

```mermaid
flowchart TD
    A["Windows Client - G Drive"] <-->|SMB TCP 445| B["CentOS Stream 9 VM"]
    B --> C["Firewalld"]
    C --> D["Samba Service"]
    D --> E["User Authentication"]
    E --> F["Linux Permissions and SELinux"]
    F --> G["GarrFiles Shared Directory"]
    G --> H["/srv/samba/garrfiles"]
```

## Project Objectives

- Deploy a standalone Samba file server.
- Enable network file sharing between Linux and Windows.
- Configure authenticated user access.
- Implement appropriate filesystem permissions.
- Maintain SELinux enforcing mode.
- Permit Samba traffic through firewalld.
- Enable automatic service startup.
- Validate network connectivity and service availability.
- Troubleshoot client-side connectivity issues.
- Verify cross-platform file creation.

## Samba Configuration

Configuration file:

```bash
/etc/samba/smb.conf
```

Relevant share configuration:

```ini
[GarrFiles]
    comment = Garr Personal File Server
    path = /srv/samba/garrfiles
    valid users = dgarr
    read only = No
    create mask = 0660
    directory mask = 0770
```

### Configuration Breakdown

| Parameter | Purpose |
|---|---|
| path | Defines the Linux storage directory |
| valid users | Restricts access to an authorized user |
| read only | Allows writing when permissions permit |
| create mask | Limits permissions on newly created files |
| directory mask | Limits permissions on newly created directories |

## Security Implementation

The server implements multiple layers of access control.

### User Authentication

A registered Samba account is used to authenticate access to the shared resource.

### Linux Filesystem Permissions

```text
drwxrwx---
```

- Directory permissions: 770
- Owner: dgarr
- Group: dgarr
- Other users: No access

### SELinux

SELinux remains in enforcing mode.

The shared directory uses the following SELinux type:

```text
samba_share_t
```

This allows appropriate Samba access without disabling SELinux.

### Firewall

Firewalld is active, with the Samba service permitted through the active public zone.

### Service Persistence

The Samba service is enabled to start automatically when the Linux server boots.

## Administrative Commands

| Command | Purpose |
|---|---|
| `hostnamectl` | Identify server and system information |
| `cat /etc/os-release` | Verify Linux distribution |
| `rpm -qa \| grep samba` | Verify installed Samba packages |
| `systemctl status smb --no-pager` | Verify service health |
| `sudo testparm -s` | Validate Samba configuration |
| `sudo ss -tulpn` | Inspect listening network ports |
| `ls -ld /srv/samba/garrfiles` | Verify directory permissions |
| `sudo pdbedit -L` | Verify registered Samba accounts |
| `getenforce` | Verify SELinux enforcement |
| `ls -Zd /srv/samba/garrfiles` | Inspect SELinux context |
| `sudo firewall-cmd --list-all` | Review firewall configuration |
| `smbclient` | Test SMB authentication and share access |
| `hostname -I` | Identify server IP addresses |
| `net use` | Inspect Windows network drive mappings |
| `Test-NetConnection` | Validate TCP connectivity |
| `cd` | Navigate the Linux filesystem |
| `ls` | Verify directory contents |

## Service and Configuration Validation

### Samba Service

```bash
systemctl status smb --no-pager
```

Verified results:

- Service active and running.
- Service enabled at boot.
- Samba daemon ready to serve connections.

### Configuration Validation

```bash
sudo testparm -s
```

Result:

```text
Loaded services file OK.
Server role: ROLE_STANDALONE
```

### Network Port Validation

```bash
sudo ss -tulpn | grep -E ':445|:139'
```

Verified that Samba was listening on TCP ports 139 and 445 over IPv4 and IPv6.

### Local Authentication Test

```bash
smbclient //localhost/GarrFiles -U dgarr -c 'ls'
```

Result: Successful authentication and directory listing.

### Windows Network Connectivity

```powershell
Test-NetConnection -ComputerName SERVER_IP -Port 445
```

Result:

```text
TcpTestSucceeded : True
```

The actual private IP address has been omitted from the public documentation.

## Troubleshooting Incident

### INC-LAB-001: Windows Samba Share Connectivity Failure

**Status:** Resolved

### Problem Description

The Windows client was unable to access the Samba network share despite successful TCP connectivity and an operational Samba service.

### Diagnostic Process

1. Verified Samba service availability.
2. Validated the Samba configuration.
3. Verified listening network ports.
4. Confirmed filesystem permissions.
5. Confirmed SELinux enforcement and directory context.
6. Reviewed firewall configuration.
7. Successfully tested local SMB authentication.
8. Confirmed Windows-to-Linux TCP connectivity.
9. Used the Windows `net use` command to inspect network drive mappings.

### Findings

The existing G: network drive was disconnected and displayed a credential-related error in Windows File Explorer.

### Probable Root Cause

An invalid or stale authentication state associated with the existing Windows network drive mapping.

The precise underlying reason for the original authentication failure was not conclusively established.

### Resolution

1. Disconnected the existing G: network drive.
2. Opened This PC in Windows File Explorer.
3. Selected Map Network Drive.
4. Reassigned drive letter G:.
5. Entered the correct Samba network share path.
6. Authenticated using the existing Samba credentials.
7. Successfully accessed the shared directory.

No changes to the Linux firewall, SELinux enforcement, or Samba configuration were required to restore access.

### Post-Resolution Validation

Created a new text file from Windows File Explorer:

```text
Ah HA! I Know a little something about TS Samba!.txt
```

Navigated to the Samba storage directory from the Linux terminal and verified that the same file existed on the Linux filesystem.

```bash
ls /srv/samba/garrfiles
```

This confirmed successful Windows-to-Linux file creation over SMB.

## Final Validation Results

| Validation Test | Result |
|---|---|
| Samba installation | PASS |
| Service availability | PASS |
| Automatic service startup configuration | PASS |
| Configuration validation | PASS |
| Listening network ports | PASS |
| Registered Samba account | PASS |
| Filesystem permissions | PASS |
| SELinux enforcement | PASS |
| SELinux directory context | PASS |
| Firewall configuration | PASS |
| Local SMB authentication | PASS |
| Windows TCP connectivity | PASS |
| Windows network drive access | PASS |
| Cross-platform file creation | PASS |
| Troubleshooting incident resolution | PASS |

## Screenshots and Evidence

Technical evidence was collected for:

- Linux system information
- Installed Samba packages
- Samba service status
- Configuration validation
- Network listening ports
- Filesystem permissions
- SELinux enforcement
- Firewall configuration
- Local SMB authentication
- Windows network connectivity
- Windows network drive access
- Cross-platform file creation

Sanitized screenshots will be added to this repository.

## Lessons Learned

- A running service does not guarantee successful client access.
- Network connectivity and application authentication are separate troubleshooting layers.
- Existing Windows network drive mappings can contribute to authentication failures.
- SELinux should be configured correctly rather than disabled.
- Troubleshooting should follow a systematic, evidence-based process.
- Successful remediation must be followed by functional validation.
- Absolute Linux filesystem paths improve administrative efficiency.

## Future Improvements

- Review the weak-cryptography compatibility warning reported by testparm.
- Evaluate SMB protocol and authentication hardening.
- Restrict network access to trusted clients.
- Review persistent SELinux file-context configuration.
- Implement automated backups.
- Configure service monitoring.
- Implement group-based access control.
- Test unauthorized access attempts.
- Validate file content integrity across operating systems.

## Skills Demonstrated

- Linux Systems Administration
- Samba Server Administration
- Linux Service Management
- RPM Package Verification
- Linux Filesystem Navigation
- User Authentication
- Filesystem Permissions
- SELinux Administration
- Firewall Configuration
- TCP/IP Networking
- Windows and Linux Interoperability
- Technical Troubleshooting
- Incident Resolution
- Infrastructure Documentation

## Author

**Derrick Garr**

Linux Systems Administration | Enterprise IT Operations | Infrastructure | Troubleshooting


---

## Technical Evidence and Validation

The following screenshots document the deployment, configuration, security controls, and operational validation of the Samba file server.

### 1. System Environment

![System Environment](screenshots/01-system-environment.png)

### 2. Operating System Verification

![OS Verification](screenshots/02-os-verification.png)

### 3. Samba Package Verification

![Package Verification](screenshots/03-samba-package-verification.png)

### 4. Samba Service Status

![Service Status](screenshots/04-samba-service-status.png)

### 5. Configuration Validation

![Configuration Validation](screenshots/05a-samba-configuration-validation.png)

![Share Configuration](screenshots/05b-samba-share-configuration.png)

### 6. Network Port Validation

![Network Ports](screenshots/06-network-port-validation.png)

### 7. Permissions and User Authentication

![Permissions and Authentication](screenshots/07-permissions-and-authentication.png)

### 8. SELinux Security Validation

![SELinux Validation](screenshots/08-selinux-validation.png)

### 9. Firewall Configuration

![Firewall Validation](screenshots/09-firewall-validation.png)

### 10. Samba Authentication Test

![Authentication Test](screenshots/10-samba-authentication-test.png)

### 11. Windows Network Connectivity

![Windows Connectivity](screenshots/11-windows-connectivity-validation.png)

### 12. Cross-Platform File Validation

![Cross-Platform Validation](screenshots/12-cross-platform-file-validation.png)

![File Permissions](screenshots/12a-file-permissions-validation.png)

---

*Network addresses and unique system identifiers have been redacted from selected screenshots for privacy.*

This project is part of an ongoing hands-on Linux administration portfolio focused on developing and demonstrating practical enterprise infrastructure skills.
