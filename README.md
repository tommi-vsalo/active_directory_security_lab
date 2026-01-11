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

Hardening measures in this lab were informed by best practices from the Center for Internet Security’s “Active Directory and Group Policy Management Best Practices” document.

### 3.1 Administrative Account Management

The first step in hardening the lab environment was to establish a clear separation between user and administrative accounts, and to reduce risks associated with the default built-in Administrator account.

Dedicated Organizational Units (OUs) were created to group accounts logically, named `UserAccounts` and `Admins`. User accounts were placed in the UserAccounts OU and were included only in the `Domain Users` group, allowing for normal workstation access and testing. Administrative accounts were placed in the `Admins` OU and added to the `Domain Admins` group, granting domain administration priviledges.

![Admin account created](images/new_admin.png)

After a dedicated administrative account was created and verified to have appropriate privileges, the built-in Administrator account was renamed and disabled. This account is associated with a well-known security identifier and is commonly targeted in brute-force and credential-based attacks. Leaving it enabled presents unnecessary risk.

![Administrator account renamed and disabled](images/disabled_administrator.png)

Finally, a standard user account was created within the UserAccounts OU with no administrative privileges. This account is used for routine client access and testing, ensuring that security controls can be evaluated from a non-privileged context.

![User account created](images/new_user.png)

### 3.2 Account Lockout Policy

The next hardening measure was to use GPOs, or Group Policy Objects, to enforce a policy on the user accounts. Account Lockout Policy was chosen as an example and enforced according to Microsoft Security Baselines. These measures aid in preventing brute-force attacks directed toward targeted accounts.



