# Active Directory Security Lab

This project documents the design, configuration, and hardening of a virtual Active Directory environment, with the goal of gaining hands-on experience in good security practices.

## 1. Introduction

The objective of this project was to construct a virtual environment consisting of a Windows server running the role of a domain controller and a Windows client machine used for testing purposes. This environment was used to configure and test common Active Directory security features.

For the purposes of this lab, security controls were configured manually using the GUI and PowerShell, rather than relying on pre-built templates or automated baselines. A manual-first approach provides a clean baseline for further hardening measures and provides a more precise overview of the implementation of each measure.

## 2. Configuration

All virtual machines in the environment were deployed and managed using **Oracle VirtualBox**. All Microsoft operating systems used in this lab were **evaluation versions** provided by Microsoft for testing and learning purposes. VirtualBox snapshots were utilized to preserve configured system states, allowing for rapid recovery from misconfiguration and enabling iteration during testing.

The first task of the project was to create the lab environment. This included deploying a Windows Server virtual machine, configuring networking with both external (NAT) and internal network adapters, installing Active Directory Domain Services, promoting the server to a domain controller for a new forest (`adlab.local`), and deploying a Windows client system that was successfully joined to the domain.

![Domain Joined](images/domain_joined.png)

### 2.1 Lab Diagram

![Lab Diagram](images/lab_diagram.png)

### 2.2 Addressing Table

| System     | Interface | Network Type | IP Address        | Subnet Mask       | Default Gateway | DNS Server        |
|-----------|-----------|--------------|-------------------|-------------------|-----------------|-------------------|
| DC-01     | LAN-LAB   | Internal     | 192.168.100.10    | 255.255.255.0     | —               | 192.168.100.10    |
| DC-01     | NAT       | External     | DHCP              | DHCP              | DHCP            | Host              |
| CLIENT-01 | LAN-LAB   | Internal     | 192.168.100.20    | 255.255.255.0     | —               | 192.168.100.10    |

## 3. Active Directory Hardening

After establishing a functional lab environment, the next step was to implement basic security and hardening measures focused on identity hygiene and privileged access management. 

Hardening measures in this lab were informed by best practices outlined by the Center for Internet Security’s (CIS) “Active Directory and Group Policy Management Best Practices” document, adapted to the scope and objectives of the environment.

### 3.1 Account Management

The first step in hardening the lab environment was to establish a clear separation between user and administrative accounts, and to reduce risks associated with the default built-in Administrator account.

Dedicated Organizational Units (OUs) were created to group accounts logically, named `UserAccounts` and `Admins`. User accounts were placed in the UserAccounts OU and were included only in the `Domain Users` group, allowing for normal workstation access and testing. Administrative accounts were placed in the `Admins` OU and added to the `Domain Admins` group, granting domain administration privileges.

![Admin account created](images/new_admin.png)

After a dedicated administrative account was created and verified to have appropriate privileges, the built-in Administrator account was renamed and disabled. This account is associated with a well-known security identifier and is commonly targeted in brute-force and credential-based attacks. Leaving it enabled presents unnecessary risk.

![Administrator account renamed and disabled](images/disabled_administrator.png)

Finally, a standard user account was created within the UserAccounts OU with no administrative privileges. This account is used for routine client access and testing, ensuring that security controls can be evaluated from a non-privileged context.

![User account created](images/new_user.png)

### 3.2 Account Lockout Policy & Auditing

The next hardening measure was the use of Group Policy Objects (GPOs) to enforce security controls across the domain. An Account Lockout Policy was implemented based on Microsoft Security Baselines to mitigate brute-force authentication attempts against accounts in the domain. The policy was linked at the domain level to ensure consistent enforcement across all domain users. In addition to enforcement, advanced audit policies related to authentication failures and account lockouts were enabled within the same GPO to log failed authentication activity through the Windows Event Viewer.

![Account Lockout Policy](images/account_lockout_gpo.png)

Once the GPO was configured, enforced and linked to the domain, policy updates were applied using `gpupdate /force` on the domain controller. The previously created user account (`u-tsalo`) was then intentionally locked out on the client machine by exceeding the lockout threshold.

![Account locked out](images/lockedout.png)

Authentication failures and the resulting account lockout could be viewed on the domain controller using Event Viewer. Multiple Kerberos pre-authentication failures (`ID 4771`) originating from the client system preceded the account lockout event (`ID 4740`). The logs show both the affected account and the originating machine, providing useful information for detecting and responding to potential brute-force attacks.

![Event Viewer logs](images/eventlog.png)

## Future Additions

Active Directory is a vast service and difficult to cover exhaustively within a single lab. The following list outlines planned future additions to the lab environment:

- **Admin tiering**
- **Disabling legacy protocols**
- **LDAP signing**
- **Patching intentionally misconfigured users**

## References

- Cisecurity. Active Directory and Group Policy Management Best Practices: https://www.cisecurity.org/insights/white-papers/active-directory-group-policy-management-best-practices

- Microsoft. Windows Server 2025 Security Baseline: https://www.microsoft.com/en-us/download/details.aspx?id=55319

