# Windows Server Network Infrastructure

### Windows Server 2022 | ITI MCSA Graduation Project

![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D4?style=for-the-badge&logo=windows)
![Active Directory](https://img.shields.io/badge/Active%20Directory-ADDS-blue?style=for-the-badge)
![Networking](https://img.shields.io/badge/Networking-Infrastructure-green?style=for-the-badge)

## Project Overview

This project focuses on designing and implementing a Windows Server 2022 network infrastructure connecting the ITI headquarters with the Alexandria branch.

The infrastructure is built around an Active Directory forest consisting of a root domain (`ITI.LOCAL`) and a child domain (`ALEX.ITI.LOCAL`).

The project demonstrates practical experience in enterprise network administration, centralized identity management, Group Policy configuration, DNS, IIS web hosting, remote administration, branch-office services, network deployment, and update management.

## Project Objectives

- Design and implement a Windows Server network infrastructure.
- Configure Active Directory Domain Services (AD DS).
- Create and manage a root domain and child domain.
- Apply user-specific Group Policy restrictions.
- Configure DNS zones and secondary DNS replication.
- Host multiple websites using IIS.
- Configure HTTPS using a self-signed SSL certificate.
- Configure FTP access to IIS log files.
- Implement delegated Remote Desktop administration.
- Configure a Read-Only Domain Controller (RODC).
- Deploy Windows using Windows Deployment Services (WDS).
- Configure centralized Windows update management using WSUS.

## Network Architecture

The network consists of the following components:

| Network Area | Components | Purpose |
|---|---|---|
| Headquarters | ITI.LOCAL Domain Controller, PC1 | Main Active Directory domain |
| Alexandria Branch | ALEX.ITI.LOCAL, PC2 | Child domain |
| Branch Office | RODC, PC3 | Read-only authentication and replication |
| Web / Workgroup | IIS Server, DNS Server, PC4 | Website hosting and external access |
| Infrastructure | WDS, WSUS | Operating system deployment and update management |

### Domain Structure

```text
                         ITI.LOCAL
                        Root Domain
                             |
                    +--------+--------+
                    |                 |
                Domain DC            PC1
                    |
                ALEX.ITI.LOCAL
                 Child Domain
                    |
                   PC2


                  Branch Office
                       |
                      RODC
                       |
                      PC3


              Web / Workgroup Network
                       |
                +------+------+
                |             |
            IIS Server    DNS Server
                |
               PC4
            (Workgroup)


             Infrastructure Services
                    |       |
                   WDS     WSUS
```

## IP Address Configuration

The following IP addresses are taken from the project documentation.

| Device / Server | IP Address |
|---|---|
| ITI.LOCAL Domain Controller | `10.158.250.223` |
| ALEX.ITI.LOCAL Domain Controller | `10.158.250.195` |
| RODC | `10.158.250.37` |
| PC1 | `10.158.250.239` |
| PC2 | `10.158.250.130` |
| PC3 | `10.158.250.114` |
| PC4 | `10.158.250.243` |
| PC5 | `10.158.250.1` |
| PC6 | `10.158.250.104` |
| IIS Web Server | `10.158.250.191` |
| DNS Server | `10.158.250.6` |
| WDS Server | `192.168.207.128` |

**Note:** Subnet masks, default gateways, and the WSUS server IP were not specified in the original documentation.

## Technologies and Services

| Technology | Description |
|---|---|
| Windows Server 2022 | Server operating system |
| Active Directory (AD DS) | Centralized identity and domain management |
| Group Policy (GPO) | Centralized user and computer configuration |
| DNS | Domain and website name resolution |
| IIS | Web server and FTP hosting |
| SSL / HTTPS | Secure website access |
| RODC | Read-Only Domain Controller |
| DHCP | Network configuration for PXE deployment |
| WDS | Network-based Windows deployment |
| WSUS | Centralized Windows update management |
| RDP | Remote server administration |

## 1. Active Directory and Domain Services

Configured an Active Directory environment containing:

- Root domain: `ITI.LOCAL`
- Child domain: `ALEX.ITI.LOCAL`
- Domain users and computers.
- Cross-domain resource access.
- Centralized authentication and account management.

### User Account Scenarios

| User | Domain / Location | Configuration |
|---|---|---|
| User1 | ITI.LOCAL | Restricted logon hours on Saturday |
| User2 | ITI.LOCAL | Delegated Remote Desktop access without Domain Admin membership |
| User3 | ITI.LOCAL | USB storage and Control Panel restrictions |
| User4 | ITI.LOCAL | USB storage and Control Panel restrictions with customized desktop |
| User5 | ITI.LOCAL | Roaming profile |
| User6 | ALEX.ITI.LOCAL | Access to ITI.LOCAL resources and Web2 |
| User7 | PC4 Workgroup | Remote administration and FTP access |
| User8 | ITI.LOCAL / RODC | Delegated logon and shutdown permissions |
| User9 | ITI.LOCAL | Branch logon with RODC password replication |

## 2. Group Policy Management (GPO)

Implemented user-specific Group Policy settings to control the Windows environment.

### Configurations

- **Logon Hours:** Restrict User1 from signing in on Saturday.
- **Remote Desktop Permissions:** Allow User2 to access remote administration without Domain Admin privileges.
- **USB Restrictions:** Block removable storage access for User3 and User4.
- **Control Panel Restrictions:** Prevent User3 and User4 from accessing Control Panel.
- **Desktop Customization:** Apply the ITI Alexandria wallpaper.
- **Roaming Profiles:** Configure User5 to use a roaming profile.
- **Software Deployment:** Deploy 7-Zip using Group Policy Software Installation and an MSI package.

## 3. DNS and IIS Web Hosting

Configured a dedicated DNS server and an IIS web server to host two websites.

### DNS Configuration

- Created Web1 and Web2 forward lookup zones.
- Configured DNS A records pointing to the IIS server.
- Configured primary-to-secondary DNS zone transfers.
- Integrated secondary DNS zones into the Active Directory DNS environment.

### IIS Configuration

Hosted two websites on the same IIS server:

| Website | URL |
|---|---|
| Web1 | `http://www.web1.com` |
| Web2 | `https://www.web2.com` |

### HTTPS Configuration

- Created a self-signed SSL certificate.
- Prepared the certificate for Web2.
- Configured the intended secure website access scenario.

**Note:** A valid HTTPS deployment also requires the correct IIS HTTPS binding and appropriate client trust configuration.

## 4. Child Domain and Cross-Domain Access

Configured the `ALEX.ITI.LOCAL` child domain.

The main objective was to allow users in the Alexandria branch to access resources in the root domain.

### Implementation

- Created the child domain.
- Joined PC2 to the child domain.
- Assigned User6 to `ALEX.ITI.LOCAL`.
- Tested access to ITI.LOCAL resources.
- Tested access to `https://www.web2.com` from the child-domain client.

## 5. Workgroup, FTP, and Remote Desktop

Configured PC4 as a workgroup computer outside the Active Directory domain.

### FTP Configuration

Created a dedicated local account:

`ftpuser`

Configured IIS FTP to provide access to the server's IIS log files.

Implementation included:

- FTP site configuration in IIS.
- FTP authentication and authorization rules.
- NTFS folder permissions.
- FTP client connection from PC4.
- Retrieving IIS log files from the web server.

### Remote Desktop

Configured remote access from PC4 to the IIS Web Server.

The scenario uses User7, a local workgroup account, to access the web server remotely with the required administrative permissions.

## 6. Branch Office and RODC

Implemented a Read-Only Domain Controller for the Alexandria branch.

**RODC IP:** `10.158.250.37`

### RODC Features

- Read-only Active Directory database.
- Password Replication Policy (PRP).
- Branch-office authentication.
- Controlled credential caching.
- Delegated administration.

### User Permissions

**User8**

- Can log in to the RODC.
- Can shut down the RODC.
- Cannot create domain users.

**User9**

- Can log in to PC3.
- Credentials are intended to be replicated and cached on the RODC.
- Supports branch authentication scenarios.

## 7. Windows Deployment Services (WDS)

Configured Windows Deployment Services outside the Active Directory domain.

### Implementation

- Installed and configured WDS.
- Configured the deployment server.
- Added boot and installation images.
- Configured PXE network boot.
- Tested the PXE boot process.
- Reached the Windows Setup environment through network deployment.

**WDS Server IP:** `192.168.207.128`

The documented tests demonstrate successful access to the Windows Setup stage; a completed operating system installation is not shown.

## 8. Windows Server Update Services (WSUS)

Integrated WSUS into the ITI.LOCAL domain to provide centralized Windows update management.

### WSUS Objectives

- Synchronize updates from Microsoft Update.
- Review available updates.
- Approve or decline updates.
- Configure domain clients to use the internal WSUS server.
- Monitor update deployment and client status.

### Group Policy Integration

The relevant policy settings are located under:

```text
Computer Configuration
    └── Policies
        └── Administrative Templates
            └── Windows Components
                └── Windows Update
```

Important settings:

- Configure Automatic Updates.
- Specify intranet Microsoft update service location.

The intended design uses Active Directory Group Policy to configure domain-joined computers to communicate with the internal WSUS server.

## Project Structure

The GitHub repository can be organized as follows:

```text
Windows-Server-Network/
│
├── README.md
│
├── Documentation/
│   └── ITI_LOCAL_Project_Documentation.pdf
│
├── Screenshots/
│   ├── Architecture/
│   ├── Active-Directory/
│   ├── Group-Policy/
│   ├── DNS-IIS/
│   ├── FTP-RDP/
│   ├── RODC/
│   ├── WDS/
│   └── WSUS/
│
└── LICENSE
```

*This is a suggested repository structure, not a list of files included in the original project.*

## Learning Outcomes

Through this project, we gained practical experience in:

- Windows Server administration.
- Active Directory architecture and management.
- Multi-domain environments.
- Group Policy implementation.
- DNS configuration and replication.
- IIS website hosting.
- SSL certificate configuration.
- FTP services and file permissions.
- Remote Desktop administration.
- Read-Only Domain Controllers.
- PXE-based operating system deployment.
- Centralized patch management.

## Project Team

- AbdelWahab Mohamed AbdelWahab
- Mohamed Adel El-Sabagh
- Youssef Mohammed Ahmed Fouad
- Ereny Romany Makram

### Supervisor

**Dr. Mohamed AboSehly**

### Institution

**Information Technology Institute (ITI)**

System Administration Track

## Conclusion

This project demonstrates the design and implementation of a Windows Server 2022 network infrastructure connecting headquarters and the Alexandria branch.

It combines Active Directory, Group Policy, DNS, IIS, FTP, RODC, WDS, and WSUS into an integrated enterprise-style lab environment.

The project provided practical experience in Windows Server infrastructure design, network administration, centralized management, and enterprise IT services.
