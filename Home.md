🛠️ Deploying On-Premises Active Directory in Microsoft Azure
This project outlines the deployment of a simulated on-premises Active Directory Domain Services (AD DS) environment using Azure Virtual Machines.

☁️ Technologies Used
Microsoft Azure (Virtual Machines, Networking)

Windows Server 2022 (Domain Controller)

Windows 10 Pro (Client)

PowerShell

Remote Desktop (RDP)

🖥️ VM Roles
DC-1: Domain Controller (Windows Server 2022)

Client-1: Domain-joined workstation (Windows 10 Pro)

🛠️ Setup Overview
✅ Step 1: Provision Azure VMs
Create resource group and virtual network

Deploy 2 VMs: one Windows Server, one Windows 10

Assign static private IPs to both

✅ Step 2: Enable Connectivity
Allow ICMPv4 (ping) on DC firewall

Test network connection from Client to DC

✅ Step 3: Install Active Directory
On DC-1, install AD DS role via Server Manager

Promote server to Domain Controller

Create a new forest and domain (e.g., corp.local)

✅ Step 4: Configure Active Directory
Use "Active Directory Users and Computers"

Create Organizational Units (OUs): _ADMINS, _EMPLOYEES

Add users and assign domain admin permissions as needed

✅ Step 5: Join Client to Domain
Set Client-1 DNS to DC-1's private IP

Rename PC and join it to the domain

Restart and login with domain credentials

✅ Step 6: Optional Enhancements
Enable RDP access for domain users

Use PowerShell to bulk-create AD users

🔒 Notes
This setup is for lab/demo purposes. Secure Azure resources using NSGs and Bastion for production.

Enable backups and use Azure AD Sync if integrating with Azure AD.