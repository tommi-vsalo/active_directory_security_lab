# Active Directory Security Lab

This project documents the design, configuration, and hardening of a virtual Active Directory environment, with the goal of gaining hands-on experience in good security practices.

## 1. Introduction

The objective of this project was to construct a virtual environment consisting of a Windows server running the role of a domain controller and a Windows client machine used for testing purposes. This environment was used to configure and test common Active Directory security features.

## 2. Configuration

All virtual machines in the environment were deployed and managed using **Oracle VirtualBox**. All Microsoft operating systems used in this lab were **evaluation versions** provided by Microsoft for testing and learning purposes.

The first task of the project was to create the lab environment. This included deploying a Windows Server virtual machine, configuring networking with both external (NAT) and internal network adapters, installing Active Directory Domain Services, promoting the server to a domain controller for a new forest (`adlab.local`), and deploying a Windows client system that was successfully joined to the domain.

![Domain Joined](screenshots/domain_joined.png)

### 2.1 Lab Diagram

![Lab Diagram](screenshots/lab_diagram.png)

### 2.2 Addressing Table

| System     | Interface | Network Type | IP Address        | Subnet Mask       | Default Gateway | DNS Server        |
|-----------|-----------|--------------|-------------------|-------------------|-----------------|-------------------|
| DC-01     | LAN-LAB   | Internal     | 192.168.100.10    | 255.255.255.0     | —               | 192.168.100.10    |
| DC-01     | NAT       | External     | DHCP              | DHCP              | DHCP            | Host              |
| CLIENT-01 | LAN-LAB   | Internal     | 192.168.100.20    | 255.255.255.0     | —               | 192.168.100.10    |



