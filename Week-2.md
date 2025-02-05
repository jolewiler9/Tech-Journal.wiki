# **SYS480 Milestone 2 - AD Setup Journal**

## **Lab Overview**
This journal documents the steps and commands used to complete the AD setup portion of the SYS480 Milestone 2 lab. The tasks include configuring a Windows Server 2019 domain controller with Active Directory Domain Services (ADDS), DNS, DHCP, static IP settings, and other key configurations using PowerShell commands.

---

## **Table of Contents**
1. [Step 1: Setting Up the VM](#step-1-setting-up-the-vm)
2. [Step 2: Initial Configuration of the Server](#step-2-initial-configuration-of-the-server)
3. [Step 3: Configuring Static IP and Hostname](#step-3-configuring-static-ip-and-hostname)
4. [Step 4: Installing ADDS and Promoting the Server](#step-4-installing-adds-and-promoting-the-server)
5. [Step 5: Configuring DNS](#step-5-configuring-dns)
6. [Step 6: Enabling Remote Desktop](#step-6-enabling-remote-desktop)
7. [Step 7: Installing and Configuring DHCP](#step-7-installing-and-configuring-dhcp)
8. [Step 8: Creating a Domain Admin User](#step-8-creating-a-domain-admin-user)
9. [Step 9: PowerShell Commands Summary](#step-9-powershell-commands-summary)

---

## **Step 1: Setting Up the VM**
- Pulled the Windows Server 2019 ISO to the ESXi datastore.
- Created a new VM with 4GB RAM, 90GB HDD, and thin provisioning.
- Installed the server using the **Standard - Desktop Experience** option.
- Entered audit mode using `CTRL+SHIFT+F3` and configured Windows updates and VMware tools.

---

## **Step 2: Initial Configuration of the Server**
- Downloaded and executed the provided Sysprep script.
- Captured a base snapshot named **Base** for future use.

---

## **Step 3: Configuring Static IP and Hostname**
1. **Set the server hostname to `DC1`:**
   ```powershell
   Rename-Computer -NewName "DC1" -Restart

2. **Configure the static IP address (10.0.17.4/24), gateway, and DNS:**
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 
   10.0.17.2
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("10.0.17.2", "10.0.17.4")```

## Step 4: Installing ADDS and Promoting the Server
1. Install the ADDS role:
   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

2. Promote the server and create the forest (yourname.local):
   ```powershell
   Install-ADDSForest -DomainName "yourname.local" -DomainNetBIOSName "YOURNAME" - 
   SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "YourSecurePassword123" -Force) - 
   InstallDNS

## Step 5: Configuring DNS
1. Install the DNS role (if not installed during the ADDS setup):
   ```powershell
   Install-WindowsFeature DNS -IncludeManagementTools

2. Create forward lookup records:
   ```powershell
   Add-DnsServerResourceRecordA -ZoneName "yourname.local" -Name "vcenter" -IPv4Address "10.0.17.3"
   Add-DnsServerResourceRecordA -ZoneName "yourname.local" -Name "480-fw" -IPv4Address "10.0.17.2"
   Add-DnsServerResourceRecordA -ZoneName "yourname.local" -Name "xubuntu-wan" -IPv4Address "10.0.17.100"

3. Create the reverse zone and PTR records:
   ```powershell
   Add-DnsServerPrimaryZone -NetworkId "10.0.17.0/24" -ZoneFile "10.0.17.in-addr.arpa.dns"

   Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName 
   "vcenter.yourname.local"

   Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480- 
   fw.yourname.local"

   Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu- 
   wan.yourname.local"

   Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName 
   "dc1.yourname.local"

## Step 6: Enabling Remote Desktop
1. **Run the following commands:**
   ```powershell
   Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name
   "fDenyTSConnections" -Value 0

   Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

## Step 7: Installing and Configuring DHCP
1. Install the DHCP role:

   ```powershell
   Install-WindowsFeature DHCP -IncludeManagementTools
   
2. Authorize the DHCP server in the domain:

   ```powershell
   Add-DhcpServerInDC -DnsName "dc1.yourname.local" -IpAddress 10.0.17.4

3. Create the DHCP scope:

   ```powershell
   Add-DhcpServerv4Scope -Name "MainScope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 
   255.255.255.0 -State Active -LeaseDuration 0.08:00:00

   Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2 -DnsServer 10.0.17.4

## Step 8: Creating a Domain Admin User
1. **Create the user in Active Directory:**
   ```powershell
   New-ADUser -Name "YourName ADM" -SamAccountName "yourname-adm" -UserPrincipalName "yourname- 
   adm@yourname.local" -Path "CN=Users,DC=yourname,DC=local" -AccountPassword (ConvertTo-SecureString 
   "YourSecurePassword123!" -AsPlainText -Force) -Enabled $true

2. **Add the user to the Domain Admins group:**
   ```powershell
   Add-ADGroupMember -Identity "Domain Admins" -Members "yourname-adm"

## Step 9: PowerShell Commands Summary
**Below is the complete list of PowerShell commands used throughout the setup:**

   ```powershell
   Rename-Computer -NewName "DC1" -Restart
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 
   10.0.17.2
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("10.0.17.2", "10.0.17.4")

   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   Install-ADDSForest -DomainName "yourname.local" -DomainNetBIOSName "YOURNAME" - 
   SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "YourSecurePassword123" -Force) - 
   InstallDNS

   Install-WindowsFeature DNS -IncludeManagementTools
   Add-DnsServerResourceRecordA -ZoneName "yourname.local" -Name "vcenter" -IPv4Address "10.0.17.3"
   Add-DnsServerResourceRecordA -ZoneName "yourname.local" -Name "480-fw" -IPv4Address "10.0.17.2"
   Add-DnsServerResourceRecordA -ZoneName "yourname.local" -Name "xubuntu-wan" -IPv4Address "10.0.17.100"

   Add-DnsServerPrimaryZone -NetworkId "10.0.17.0/24" -ZoneFile "10.0.17.in-addr.arpa.dns"
   Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName 
   "vcenter.yourname.local"
   Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480- 
   fw.yourname.local"
   Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu- 
   wan.yourname.local"
   Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName 
   "dc1.yourname.local"

   Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name 
   "fDenyTSConnections" -Value 0
   Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

   Install-WindowsFeature DHCP -IncludeManagementTools
   Add-DhcpServerInDC -DnsName "dc1.yourname.local" -IpAddress 10.0.17.4
   Add-DhcpServerv4Scope -Name "MainScope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 
   255.255.255.0 -State Active -LeaseDuration 0.08:00:00
   Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2 -DnsServer 10.0.17.4

   New-ADUser -Name "YourName ADM" -SamAccountName "yourname-adm" -UserPrincipalName "yourname- 
   adm@yourname.local" -Path "CN=Users,DC=yourname,DC=local" -AccountPassword (ConvertTo-SecureString 
   "YourSecurePassword123!" -AsPlainText -Force) -Enabled $true
   Add-ADGroupMember -Identity "Domain Admins" -Members "yourname-adm"