
# Lab Screenshots and Technical Evidence

This section contains 28 selected screenshots demonstrating the implementation, administration and troubleshooting of a simulated enterprise IT environment.

[Return to Main Project](../README.md)

## 1. Infrastructure and Active Directory

| Screenshot | Technical Evidence |
|---|---|
| [01 - Server Roles](01-server-roles.png) | Windows Server with AD DS, DNS and DHCP roles |
| [02 - Server Network Configuration](02-server-network-configuration.png) | Static IPv4 configuration for DC01 |
| [03 - Organizational Units and Groups](03-organizational-units-and-groups.png) | Departmental OUs and security groups |
| [04 - Windows 11 Domain Join](04-windows-11-domain-join.png) | Successful domain integration of CLIENT01 |
| [05 - Domain User Login](05-domain-user-login.png) | Domain user identity and logon server verification |

### Windows Server Infrastructure

![Windows Server Roles](01-server-roles.png)

### Active Directory Organizational Structure

![Organizational Units and Groups](03-organizational-units-and-groups.png)

## 2. DNS, DHCP and Network Diagnostics

| Screenshot | Technical Evidence |
|---|---|
| [06 - DNS Forward Lookup](06-dns-forward-lookup.png) | DNS forward lookup zone and host records |
| [07 - DNS Reverse Lookup](07-dns-reverse-lookup.png) | Reverse lookup zone and PTR record |
| [08 - DHCP Address Pool](08-dhcp-address-pool.png) | DHCP address range configuration |
| [09 - DHCP Client Lease](09-dhcp-client-lease.png) | Automatic IP address assignment to CLIENT01 |
| [10 - Client Network Configuration](10-client-network-configuration.png) | Client IPv4, subnet, DNS and DHCP settings |
| [11 - DHCP Service Status](11-dhcp-service-status.png) | Running DHCP service verified using PowerShell |
| [12 - Network and DNS Diagnostics](12-network-and-dns-diagnostics.png) | Successful network connectivity and eventual DNS resolution |
| [13 - DNS Invalid Hostname](13-dns-invalid-hostname.png) | Investigation of an unsuccessful hostname lookup |

### DHCP Address Pool

![DHCP Address Pool](08-dhcp-address-pool.png)

### Network Troubleshooting

![Network and DNS Diagnostics](12-network-and-dns-diagnostics.png)

## 3. Group Policy and Access Management

| Screenshot | Technical Evidence |
|---|---|
| [14 - Control Panel Policy Configuration](14-gpo-control-panel-configuration.png) | Enabled Control Panel access restriction |
| [15 - Applied Group Policies](15-gpo-applied-policies.png) | Verification of applied user policies |
| [16 - Group Policy Restriction](16-gpo-restriction-enforced.png) | Successful enforcement of user restrictions |
| [17 - Automatic Network Drive Mapping](17-gpo-mapped-hr-drive.png) | HR departmental network drive |
| [18 - HR Share Permissions](18-hr-share-permissions.png) | Group-based SMB share permissions |
| [19 - HR NTFS Permissions](19-hr-ntfs-permissions.png) | NTFS permission configuration |
| [20 - HR Authorized Access](20-hr-authorized-access.png) | Successful departmental folder access |
| [21 - Finance Access Denied](21-finance-access-denied-before-transfer.png) | Unauthorized departmental access prevented |

### Group Policy Enforcement

![Group Policy Restriction](16-gpo-restriction-enforced.png)

### Automatic Network Drive Mapping

![Mapped HR Network Drive](17-gpo-mapped-hr-drive.png)

## 4. IT Help Desk and Employee Lifecycle Management

| Screenshot | Technical Evidence |
|---|---|
| [22 - Password Reset](22-password-reset.png) | Active Directory user password reset |
| [23 - Account Lockout](23-account-lockout-client.png) | Account lockout enforcement on Windows 11 |
| [24 - Account Lockout and Recovery](24-account-lockout-and-recovery.png) | PowerShell verification before and after account recovery |
| [25 - Employee Offboarding](25-employee-offboarding.png) | Disabled employee account and removed departmental access |
| [26 - Department Transfer](26-department-transfer-group-change.png) | Security group membership changed from HR to Finance |
| [27 - Finance Access Granted](27-finance-access-granted.png) | Successful access to the new department |
| [28 - HR Access Revoked](28-hr-access-revoked.png) | Previous departmental access successfully restricted |

### Account Lockout and Recovery

The account lockout state was verified using PowerShell. The account was subsequently recovered and the failed password count returned to zero.

![Account Lockout and Recovery](24-account-lockout-and-recovery.png)

### Employee Offboarding

A simulated employee account was disabled and removed from the departmental security group.

![Employee Offboarding](25-employee-offboarding.png)

### Employee Department Transfer

Security group membership was updated to reflect the employee's new departmental responsibilities.

![Department Transfer](26-department-transfer-group-change.png)

### Finance Access Granted

![Finance Access Granted](27-finance-access-granted.png)

### Previous HR Access Revoked

![HR Access Revoked](28-hr-access-revoked.png)

## 5. Security and Privacy

- All systems and employee accounts are part of a personal virtual lab.
- Private lab IP addresses are retained for technical documentation.
- Selected device identifiers have been masked for privacy.
- No passwords or product keys are intentionally included.
- Screenshots have been selected to avoid unnecessary duplication.

## 6. Technical Findings and Limitations

- DNS queries returned the expected records after occasional timeouts. The underlying cause of these delays was not fully established.
- Intentional IP misconfiguration, DHCP restoration and APIPA failure simulations were deferred due to client administrator access limitations.
- The NTFS configuration contains broader Users permissions. Tested network access restrictions also rely on SMB share permissions.
- Department transfer evidence verifies security group changes and departmental access tests. The separate OU verification screenshot was excluded due to a PowerShell property spelling error.
- All exercises were performed in a simulated environment rather than production systems.

## Conclusion

These screenshots demonstrate practical experience in Windows Server administration, Active Directory, DNS, DHCP, Group Policy, network troubleshooting, identity management and IT Help Desk support.

---

[Return to Main Project](../README.md)
