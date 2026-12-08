
# Enterprise IT Infrastructure & Active Directory Home Lab

![Windows Server](https://img.shields.io/badge/Windows_Server-2022-blue)
![Windows 11](https://img.shields.io/badge/Windows-11-blue)
![Active Directory](https://img.shields.io/badge/Active_Directory-AD_DS-green)
![PowerShell](https://img.shields.io/badge/PowerShell-Administration-blue)
![VirtualBox](https://img.shields.io/badge/Virtualization-VirtualBox-orange)

## Project Overview

This hands-on home lab demonstrates the implementation and administration of a simulated enterprise IT environment using Windows Server 2022 and Windows 11.

The project focuses on Active Directory administration, network infrastructure, identity and access management, security policies, and practical IT Help Desk troubleshooting.

**Author:** Anagha Vishnu  
**Project Type:** Personal Technical Home Lab  
**Completion Date:** December 2026

## Project Objectives

- Build and administer an enterprise domain environment.
- Configure DNS and DHCP network services.
- Manage employee accounts and security groups.
- Implement Group Policy and departmental access controls.
- Practise common IT Help Desk troubleshooting scenarios.
- Develop technical documentation and problem-solving skills.

## Technologies Used

| Technology | Purpose |
|---|---|
| Oracle VirtualBox | Virtualization |
| Windows Server 2022 | Server administration |
| Windows 11 Enterprise | Domain workstation |
| Active Directory | Identity and user management |
| DNS | Hostname resolution |
| DHCP | Automatic IP assignment |
| Group Policy | Security and configuration management |
| PowerShell | Administration and troubleshooting |
| SMB and NTFS | File sharing and access control |

## Network Architecture

```mermaid
graph TD
    A["VirtualBox Lab Environment"]
    A --> B["Windows Server 2022 - DC01"]
    A --> C["Windows 11 - CLIENT01"]
    B --> D["Active Directory / DNS / DHCP"]
    B --> E["Group Policy / File Sharing"]
    B <-->|192.168.50.0/24| C
```

## Network Configuration

| Component | Configuration |
|---|---|
| Domain | corp.techlab.test |
| Domain Controller | DC01 |
| Server IP | 192.168.50.10 |
| Client Computer | CLIENT01 |
| Client IP | 192.168.50.100 |
| Subnet | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |
| DHCP Scope | 192.168.50.100 - 192.168.50.200 |
| DNS Server | 192.168.50.10 |
| Default Gateway | Not configured - isolated lab |

## Infrastructure Implementation

### 1. Windows Server Administration

- Installed and configured Windows Server 2022.
- Configured server network settings.
- Installed Active Directory Domain Services.
- Configured the domain controller.
- Joined Windows 11 to the domain.

### 2. Active Directory Administration

- Created departmental organizational units.
- Created and managed domain user accounts.
- Configured security groups.
- Managed user authentication.
- Assigned department-based access permissions.

### 3. DNS and DHCP Administration

- Configured DNS services.
- Verified hostname and domain name resolution.
- Configured DHCP scopes and address pools.
- Verified automatic IP address assignment.
- Investigated DNS lookup failures.
- Reviewed DHCP configuration and service status.

### 4. Group Policy Management

- Configured user-based Group Policies.
- Implemented Control Panel restrictions.
- Configured departmental network drive mapping.
- Investigated standard user access restrictions.
- Verified applied Group Policies.

### 5. File Sharing and Access Management

- Configured departmental shared folders.
- Managed SMB share and NTFS permissions.
- Implemented group-based access control.
- Verified authorized and unauthorized access.
- Applied the principle of least privilege.

## IT Help Desk Troubleshooting Scenarios

| Ticket | Scenario | Technical Activities |
|---|---|---|
| 001 | Password Reset | Domain user password management |
| 002 | Account Lockout | Failed login investigation and account recovery |
| 003 | Shared Folder Access | Security group and permission verification |
| 004 | Network Connectivity | IP configuration and connectivity diagnostics |
| 005 | DNS Troubleshooting | Hostname resolution and failed lookup testing |
| 006 | DHCP Troubleshooting | Scope, address pool and service verification |
| 007 | Group Policy | Investigation of user access restrictions |
| 008 | Employee Offboarding | Account disabling and group access removal |
| 009 | Employee Transfer | Department, OU and access permission updates |

## Troubleshooting Commands

### Network Diagnostics

```cmd
ipconfig /all
ping 192.168.50.10
nslookup DC01.corp.techlab.test
nltest /dsgetdc:corp.techlab.test /force
ipconfig /displaydns
```

### Active Directory Administration

```powershell
Get-ADUser
Unlock-ADAccount
Get-ADPrincipalGroupMembership
```

### Group Policy Verification

```cmd
gpresult /r /scope:user
gpupdate /target:user /force
```

### DHCP Service Verification

```powershell
Get-Service DHCPServer
```

## Security Concepts Applied

- Role-Based Access Control (RBAC)
- Principle of Least Privilege
- Password Management
- Account Lockout Policies
- Identity and Access Management
- Group Policy Enforcement
- Employee Lifecycle Management
- Access Revocation

## Technical Skills Demonstrated

- Windows Server Administration
- Active Directory Administration
- Windows Desktop Support
- Network Troubleshooting
- DNS and DHCP Administration
- PowerShell Administration
- User Account Management
- IT Help Desk Troubleshooting
- Technical Documentation

## Lab Limitations

This project was conducted in an isolated virtual environment.

Network connectivity, DNS resolution and DHCP configuration were investigated and verified.

Intentional IP misconfiguration, DHCP restoration and APIPA failure simulations were deferred due to client administrator access limitations.

## Project Outcome

This project strengthened my practical understanding of enterprise IT infrastructure, Windows administration, identity management, network services and technical troubleshooting.

It provided hands-on experience with common responsibilities associated with IT Support Technician, Help Desk Analyst, Desktop Support and Junior IT Infrastructure roles.

## Disclaimer

This project was completed in a personal virtual lab for educational and professional development purposes. All employee accounts and organizational data are simulated.



## Screenshot Gallery and Technical Evidence

This gallery contains 28 selected screenshots demonstrating practical infrastructure configuration, security administration and IT Help Desk troubleshooting.

### Active Directory Infrastructure

![Active Directory Infrastructure](screenshots/03-organizational-units-and-groups.png)

### Account Lockout and Recovery

![Account Lockout and Recovery](screenshots/24-account-lockout-and-recovery.png)

### Employee Offboarding

![Employee Offboarding](screenshots/25-employee-offboarding.png)

### Department Access Management

![Finance Access Granted](screenshots/27-finance-access-granted.png)

![HR Access Revoked](screenshots/28-hr-access-revoked.png)

### Complete Technical Evidence

[View All 28 Lab Screenshots and Technical Explanations](screenshots/README.md)
