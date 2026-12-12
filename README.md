# Windows Server 2022 – Network Infrastructure Project

**ITI MCSA Track | Windows Server 2022**

A practical Windows Server 2022 infrastructure project demonstrating the design and implementation of a multi-site Windows domain environment for a Headquarter and Alexandria Branch.

---

## Project Overview

This project was completed as part of the ITI MCSA track. It focuses on implementing and configuring Windows Server services in a simulated enterprise network environment.

The infrastructure includes a root domain, a child domain for the Alexandria branch, Active Directory users and computers, Group Policy management, DNS, IIS, FTP, Remote Desktop administration, Read-Only Domain Controller (RODC), Windows Deployment Services (WDS), and Windows Server Update Services (WSUS).

## Network Architecture

The network consists of a Headquarter environment and an Alexandria Branch connected through a Windows Server domain infrastructure.

![Network Architecture](Screenshots/01-Network-Architecture/01-Network-Architecture.png)

## Technologies Used

- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Group Policy Objects (GPO)
- Internet Information Services (IIS)
- File Transfer Protocol (FTP)
- Remote Desktop Services
- Read-Only Domain Controller (RODC)
- Windows Deployment Services (WDS)
- Windows Server Update Services (WSUS)

---

## Implementation and Screenshots

The following sections document the project implementation. Screenshots are organized into folders according to the corresponding technology and configuration area.

### 1. Active Directory and Group Policy

This section demonstrates user account management and the application of different Group Policy settings.

Implemented scenarios include:

- User logon hours restrictions.
- Remote Desktop access policy.
- USB storage restrictions.
- Control Panel restrictions.
- Desktop configuration policy.
- Roaming user profiles.
- Software deployment through Group Policy.
- Client-side software installation verification.

**Screenshots**

![User 1 Logon Hours](Screenshots/02-Active-Directory-GPO/02-User1-Logon-Hours-Test.png)

![User 2 Remote Desktop Policy](Screenshots/02-Active-Directory-GPO/03-User2-Remote-Desktop-Policy.png)

![User 2 Remote Access Test](Screenshots/02-Active-Directory-GPO/04-User2-Remote-Access-Test.png)

![User 3 USB Storage Restriction](Screenshots/02-Active-Directory-GPO/05-User3-USB-Storage-Restriction.png)

![User 3 Control Panel Restriction](Screenshots/02-Active-Directory-GPO/06-User3-Control-Panel-Restriction.png)

![User 4 Desktop Policy](Screenshots/02-Active-Directory-GPO/07-User4-Desktop-Policy.png)

![User 5 Roaming Profile](Screenshots/02-Active-Directory-GPO/08-User5-Roaming-Profile.png)

![Group Policy Software Deployment](Screenshots/02-Active-Directory-GPO/09-Group-Policy-Software-Deployment.png)

![Client Installed Software](Screenshots/02-Active-Directory-GPO/10-Client-Installed-Software.png)

### 2. DNS Configuration

DNS was configured to support name resolution for the hosted websites.

This section includes:

- Forward Lookup Zone configuration for Web1 and Web2.
- DNS Zone Transfer configuration.
- Secondary DNS Zone configuration.
- Browser validation of Web2 through the secondary DNS configuration.

**Screenshots**

![Web1 Forward Lookup Zone](Screenshots/03-DNS-Configuration/11-DNS-Web1-Forward-Lookup-Zone.png)

![Web2 Forward Lookup Zone](Screenshots/03-DNS-Configuration/12-DNS-Web2-Forward-Lookup-Zone.png)

![Web1 Zone Transfer](Screenshots/03-DNS-Configuration/13-DNS-Web1-Zone-Transfer.png)

![Web2 Zone Transfer](Screenshots/03-DNS-Configuration/14-DNS-Web2-Zone-Transfer.png)

![Secondary DNS Zone Configuration](Screenshots/03-DNS-Configuration/15-DNS-Secondary-Zone-Configuration.png)

![Web2 Secondary DNS Browser Test](Screenshots/03-DNS-Configuration/16-Web2-Secondary-DNS-Browser-Test.png)

### 3. IIS Web Server

Internet Information Services (IIS) was configured to host two websites:

- `www.web1.com`
- `www.web2.com`

The implementation includes website configuration, website content files, and creation of a self-signed certificate for Web2.

**Screenshots**

![IIS Web1 Site Settings](Screenshots/04-IIS-Web-Server/17-IIS-Web1-Site-Settings.png)

![IIS Web2 Site Settings](Screenshots/04-IIS-Web-Server/18-IIS-Web2-Site-Settings.png)

![IIS Self Signed Certificate](Screenshots/04-IIS-Web-Server/19-IIS-Self-Signed-Certificate.png)

![IIS Website Content Files](Screenshots/04-IIS-Web-Server/20-IIS-Website-Content-Files.png)

![Web1 Browser Validation](Screenshots/04-IIS-Web-Server/21-Web1-Browser-Validation.png)

### 4. Child Domain – Alexandria Branch

A child domain named `ALEX.ITI.LOCAL` was configured under the root domain `ITI.LOCAL`.

This section demonstrates the child domain environment and a Web2 access test from the branch.

**Screenshots**

![Child Domain User 6 System Info](Screenshots/05-Child-Domain/22-Child-Domain-User6-System-Info.png)

![Child Domain Web2 Access Test](Screenshots/05-Child-Domain/23-Child-Domain-Web2-Access-Test.png)

### 5. FTP and Remote Desktop Administration

This section demonstrates FTP configuration and remote administration.

Implemented tasks include:

- Creating a local user account on PC4.
- Creating an FTP user account on the web server.
- Configuring an IIS FTP site.
- Setting FTP authorization rules.
- Configuring NTFS folder permissions.
- Testing FTP file transfer.
- Establishing a Remote Desktop connection.
- Using Server Manager for remote server administration.

**Screenshots**

![PC4 Local User 7 Account](Screenshots/06-FTP-RDP/24-PC4-Local-User7-Account.png)

![Web Server FTP User Account](Screenshots/06-FTP-RDP/25-Web-Server-FTP-User-Account.png)

![IIS FTP Site Configuration](Screenshots/06-FTP-RDP/26-IIS-FTP-Site-Configuration.png)

![FTP Authorization Rules](Screenshots/06-FTP-RDP/27-FTP-Authorization-Rules.png)

![FTP NTFS Folder Permissions](Screenshots/06-FTP-RDP/28-FTP-NTFS-Folder-Permissions.png)

![FTP Client File Transfer Test](Screenshots/06-FTP-RDP/29-FTP-Client-File-Transfer-Test.png)

![PC4 Remote Desktop Connection](Screenshots/06-FTP-RDP/30-PC4-Remote-Desktop-Connection.png)

![Remote Server Manager Session](Screenshots/06-FTP-RDP/31-Remote-Server-Manager-Session.png)

### 6. Read-Only Domain Controller (RODC)

The RODC configuration demonstrates read-only domain controller functionality and password replication policy management.

This section includes:

- User 8 session on the RODC environment.
- Login restriction testing.
- Password Replication Policy configuration.
- Advanced Password Replication Policy view.

**Screenshots**

![RODC User 8 Session](Screenshots/07-RODC/32-RODC-User8-Session.png)

![RODC Login Restriction Test](Screenshots/07-RODC/33-RODC-Login-Restriction-Test.png)

![RODC Password Replication Policy](Screenshots/07-RODC/34-RODC-Password-Replication-Policy.png)

![RODC Password Replication Advanced View](Screenshots/07-RODC/35-RODC-Password-Replication-Advanced-View.png)

### 7. Windows Deployment Services (WDS)

Windows Deployment Services was configured to support network-based Windows deployment.

The documented steps include:

- WDS server configuration.
- Adding boot and install images.
- Testing the PXE boot process.
- Reaching the Windows Setup screen.

**Screenshots**

![WDS Server Configuration](Screenshots/08-WDS/36-WDS-Server-Configuration.png)

![WDS Boot and Install Images](Screenshots/08-WDS/37-WDS-Boot-and-Install-Images.png)

![WDS PXE Boot Process](Screenshots/08-WDS/38-WDS-PXE-Boot-Process.png)

![WDS Windows Setup Screen](Screenshots/08-WDS/39-WDS-Windows-Setup-Screen.png)

*Note: The screenshots document the PXE boot process up to the Windows Setup screen. They do not demonstrate a completed Windows installation.*

### 8. Windows Server Update Services (WSUS)

WSUS was covered as part of the project to demonstrate centralized Windows update management within the domain environment.

*Note: This section is documented in the project report; no WSUS screenshot is included in the Screenshots folder.*

---

## Project Structure

```text
Windows-Server-2022-Network-Infrastructure/
│
├── Documentation/
│   └── Windows-Server-2022-Project-Report.pdf
│
├── Screenshots/
│   ├── 01-Network-Architecture/
│   ├── 02-Active-Directory-GPO/
│   ├── 03-DNS-Configuration/
│   ├── 04-IIS-Web-Server/
│   ├── 05-Child-Domain/
│   ├── 06-FTP-RDP/
│   ├── 07-RODC/
│   └── 08-WDS/
│
└── README.md
```

## Learning Outcomes

Through this project, we gained practical experience in:

- Designing a Windows Server network infrastructure.
- Managing Active Directory domains, users, and computers.
- Applying Group Policy restrictions and software deployment.
- Configuring DNS zones and zone transfers.
- Hosting websites using IIS.
- Configuring FTP access and permissions.
- Performing remote server administration.
- Understanding RODC configuration and password replication policies.
- Configuring network-based deployment using WDS.
- Understanding centralized update management using WSUS.

## Project Team

- AbdelWahab Mohamed AbdelWahab
- Mohamed Adel El-Sabagh
- Youssef Mohammed Ahmed Fouad
- Ereny Romany Makram

**Supervisor:** Dr. Mohamed AboSehly

**Institution:** Information Technology Institute (ITI)

System Administration Track

---

## Conclusion

This project provided hands-on experience in designing and implementing a Windows Server 2022 network infrastructure for a multi-site environment. It brought together several core Windows Server administration services and demonstrated their configuration through practical scenarios and documented screenshots.
