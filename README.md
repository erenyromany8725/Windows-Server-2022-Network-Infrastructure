# Windows Server 2022 – Enterprise Network Infrastructure

**ITI | System Administration Track**

A multi-site enterprise network infrastructure project implemented using Windows Server 2022, simulating a Headquarter environment and an Alexandria Branch connected through a hierarchical Active Directory domain structure.

The project demonstrates the design, deployment, and administration of essential Windows Server services in a simulated enterprise environment.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Scenario](#business-scenario)
- [Network Architecture](#network-architecture)
- [Technologies Used](#technologies-used)
- [Infrastructure Implementation](#infrastructure-implementation)
- [Repository Structure](#repository-structure)
- [Learning Outcomes](#learning-outcomes)
- [Project Team](#project-team)

---

## Project Overview

This project was completed as part of the ITI System Administration Track.

The main objective was to design and implement a simulated enterprise network infrastructure using Windows Server 2022.

The environment consists of a Headquarter and an Alexandria Branch, connected through a hierarchical Active Directory domain infrastructure.

The implementation covers centralized identity management, access control, network services, web hosting, remote administration, and network-based operating system deployment.

### Infrastructure Highlights

- Root Domain: `ITI.LOCAL`
- Child Domain: `ALEX.ITI.LOCAL`
- Active Directory Domain Services (AD DS)
- Group Policy Management (GPO)
- DNS Infrastructure and Zone Transfers
- IIS Web Hosting and Self-Signed Certificates
- FTP Services and Remote Administration
- Read-Only Domain Controller (RODC)
- Windows Deployment Services (WDS)
- Windows Server Update Services (WSUS)

---

## Business Scenario

The project simulates an organization operating across two geographical locations.

**Headquarter**

The central environment responsible for domain administration, user management, infrastructure services, and centralized configurations.

**Alexandria Branch**

A branch environment represented by a child domain within the organization's Active Directory hierarchy.

The infrastructure demonstrates how Windows Server technologies can be integrated to provide centralized administration and essential network services across multiple organizational locations.

---

## Network Architecture

The infrastructure is designed around a multi-site Windows domain environment consisting of a Headquarter and an Alexandria Branch.

The root domain `ITI.LOCAL` provides the parent domain structure, while `ALEX.ITI.LOCAL` represents the Alexandria Branch.

### Network Topology

![Network Architecture](Screenshots/01-Network-Architecture/01-Network-Architecture.png)

### Domain Structure

| Component | Description |
|---|---|
| Root Domain | `ITI.LOCAL` |
| Child Domain | `ALEX.ITI.LOCAL` |
| Main Location | Headquarter |
| Branch Location | Alexandria |
| Directory Service | Active Directory |
| DNS Service | Windows DNS Server |

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Windows Server 2022 | Infrastructure platform |
| Active Directory Domain Services | Identity and domain management |
| DNS | Network name resolution |
| Group Policy | Centralized configuration and access control |
| IIS | Internal website hosting |
| FTP | File transfer services |
| Remote Desktop Services | Remote administration |
| RODC | Read-only domain controller functionality |
| WDS | Network-based Windows deployment |
| WSUS | Centralized update management |

---

## Infrastructure Implementation

The project implementation covers multiple Windows Server roles and services, integrated to simulate a centralized enterprise infrastructure.

### 1. Active Directory and Group Policy

Active Directory Domain Services was implemented to provide centralized user and computer management.

Group Policy Objects were configured to demonstrate organizational access restrictions and user environment management.

**Implemented Scenarios**

- User logon hours restrictions.
- Remote Desktop access policies.
- USB storage restrictions.
- Control Panel restrictions.
- Desktop configuration policies.
- Roaming user profiles.
- Software deployment through Group Policy.
- Client-side software installation verification.

**Group Policy Configuration**

![Group Policy Software Deployment](Screenshots/02-Active-Directory-GPO/09-Group-Policy-Software-Deployment.png)

---

### 2. DNS Infrastructure

DNS was configured to provide internal name resolution for hosted websites and demonstrate DNS zone replication.

**Implemented Configurations**

- Forward Lookup Zones for Web1 and Web2.
- DNS Zone Transfer configuration.
- Secondary DNS Zone implementation.
- Browser validation of Web2 through the secondary DNS configuration.

**Browser of Web2 through the secondary DNS**

![Secondary DNS Zone](Screenshots/03-DNS-Configuration/16-Web2-Secondary-DNS-Browser-Test.png)

---

### 3. IIS Web Hosting

Internet Information Services (IIS) was configured to host two internal websites:

- `www.web1.com`
- `www.web2.com`

**Implemented Configurations**

- Created and configured two IIS websites.
- Configured website content and hosting directories.
- Created a self-signed certificate for Web2.
- Integrated website hosting with DNS name resolution.
- Validated website accessibility through a browser.

**Web Hosting Validation**

![Web1 Browser Validation](Screenshots/04-IIS-Web-Server/21-Web1-Browser-Validation.png)

---

### 4. Child Domain – Alexandria Branch

A child domain named `ALEX.ITI.LOCAL` was established under the root domain `ITI.LOCAL`.

This configuration demonstrates a hierarchical Active Directory structure representing an organization with multiple locations.

**Implemented Scenarios**

- Configured the Alexandria child domain.
- Verified the child domain environment.
- Tested access to the internal Web2 website from the branch environment.

**Child Domain Environment**

![Child Domain System Information](Screenshots/05-Child-Domain/22-Child-Domain-User6-System-Info.png)

---

### 5. FTP and Remote Administration

FTP services were configured through IIS to provide controlled file transfer between network clients and the web server.

Remote administration was also demonstrated using Remote Desktop and Server Manager.

**Implemented Configurations**

- Created local and FTP user accounts.
- Configured an IIS FTP site.
- Defined FTP authorization rules.
- Configured NTFS folder permissions.
- Tested FTP file transfer.
- Established Remote Desktop connectivity.
- Performed remote administration using Server Manager.

**FTP File Transfer**

![FTP Client File Transfer](Screenshots/06-FTP-RDP/29-FTP-Client-File-Transfer-Test.png)

---

### 6. Read-Only Domain Controller (RODC)

A Read-Only Domain Controller was configured to demonstrate read-only domain controller functionality and password replication management.

**Implemented Configurations**

- Configured the RODC environment.
- Tested user login behavior.
- Configured Password Replication Policy (PRP).
- Reviewed advanced Password Replication Policy settings.
- Demonstrated login restrictions.

**Password Replication Policy**

![RODC Password Replication Policy](Screenshots/07-RODC/34-RODC-Password-Replication-Policy.png)

---

### 7. Windows Deployment Services (WDS)

Windows Deployment Services was configured to demonstrate network-based Windows operating system deployment.

**Implemented Configurations**

- Configured the WDS server.
- Added boot and installation images.
- Tested the PXE boot process.
- Verified that the client reached the Windows Setup screen.

**WDS Configuration**

![WDS Boot and Install Images](Screenshots/08-WDS/37-WDS-Boot-and-Install-Images.png)


---

### 8. Windows Server Update Services (WSUS)

Windows Server Update Services (WSUS) was included in the infrastructure as part of the centralized update management solution.

WSUS enables administrators to manage the distribution of Microsoft product updates across domain-connected computers from a centralized server.

**Key Objectives**

- Centralized Windows update management.
- Administrative control over update distribution.
- Reduced dependency on individual client-side update management.
- Improved consistency of update management across the domain environment.

---

## Repository Structure

```text
Windows-Server-2022-Network-Infrastructure/
│
├── Documentation/
│   └── Windows-Server-2022-Project-Report.pdf
│
├── Screenshots/
│   │
│   ├── 01-Network-Architecture/
│   │   └── 01-Network-Architecture.png
│   │
│   ├── 02-Active-Directory-GPO/
│   │   ├── 02-User1-Logon-Hours-Test.png
│   │   ├── 03-User2-Remote-Desktop-Policy.png
│   │   └── ...
│   │
│   ├── 03-DNS-Configuration/
│   ├── 04-IIS-Web-Server/
│   ├── 05-Child-Domain/
│   ├── 06-FTP-RDP/
│   ├── 07-RODC/
│   └── 08-WDS/
│
└── README.md
```

---

## Learning Outcomes

Through this project, we gained practical experience in:

- Designing a multi-site Windows Server infrastructure.
- Managing Active Directory domains, users, and computers.
- Implementing Group Policy restrictions and software deployment.
- Configuring DNS zones, transfers, and secondary zones.
- Hosting internal websites using IIS.
- Configuring FTP services and NTFS permissions.
- Performing remote server administration.
- Understanding RODC functionality and password replication policies.
- Configuring network-based deployment using WDS.
- Understanding centralized Windows update management through WSUS.

---

## Project Team

This project was completed collaboratively as part of the ITI System Administration Track.

| Team Member |
|---|
| AbdelWahab Mohamed AbdelWahab |
| Mohamed Adel El-Sabagh |
| Youssef Mohammed Ahmed Fouad |
| Ereny Romany Makram |

**Supervisor:** Dr. Mohamed AboSehly

**Institution:** Information Technology Institute (ITI)

**Track:** System Administration

---

## Conclusion

This project provided hands-on experience in designing and implementing a Windows Server 2022 enterprise network infrastructure across multiple locations.

By integrating Active Directory, DNS, Group Policy, IIS, FTP, RODC, WDS, and WSUS, the project demonstrates essential concepts of Windows Server administration, centralized infrastructure management, and enterprise network services.

The repository serves as a technical showcase of the infrastructure design, implementation scenarios, and available validation evidence.
