# **SYS480 Milestone 2 - AD Setup Journal**

## **Lab Overview**
This journal documents the steps and commands used to complete the AD setup portion of the SYS480 Milestone 2 lab. The tasks include configuring a Windows Server 2019 domain controller with Active Directory Domain Services (ADDS), DNS, DHCP, static IP settings, and other key configurations using PowerShell commands.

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

## **Step 2: Initial Configuration of the Server**
- Downloaded and executed the provided Sysprep script.
- Captured a base snapshot named **Base** for future use.

## **Step 3: Configuring Static IP and Hostname**
1. **Set the server hostname to `DC1`:**
   ```powershell
   Rename-Computer -NewName "DC1" -Restart

2. **Configure the static IP address (10.0.17.4/24), gateway, and DNS:** (Done through gui, but commands for reference)
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2
   Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses ("10.0.17.2", "10.0.17.4")

## Step 4: Installing ADDS and Promoting the Server
1. **Install the ADDS role:**
   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools

2. **Promote the server and create the forest (jared.local):**
   ```powershell
   Install-ADDSForest -DomainName "jared.local" -DomainNetBIOSName "JARED" - 
   SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "YourSecurePassword123" -Force)

## Step 5: Configuring DNS
1. **Install the DNS role:**
   ```powershell
   Install-WindowsFeature DNS -IncludeManagementTools

2. **Create forward lookup records:**
   ```powershell
   Add-DnsServerResourceRecordA -ZoneName "jared.local" -Name "vcenter" -IPv4Address "10.0.17.3"
   Add-DnsServerResourceRecordA -ZoneName "jared.local" -Name "480-fw" -IPv4Address "10.0.17.2"
   Add-DnsServerResourceRecordA -ZoneName "jared.local" -Name "xubuntu-wan" -IPv4Address "10.0.17.100"

3. **Create the reverse zone and PTR records:**
   ```powershell
   Add-DnsServerPrimaryZone -NetworkId "10.0.17.0/24" -ZoneFile "10.0.17.in-addr.arpa.dns"
   Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.jared.local"
   Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.jared.local"
   Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.jared.local"
   Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.jared.local"

## Step 6: Enabling Remote Desktop
1. **Run the following commands:**
   ```powershell
   Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0

   Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

## Step 7: Installing and Configuring DHCP
1. **Install the DHCP role:**

   ```powershell
   Install-WindowsFeature DHCP -IncludeManagementTools
   
2. **Authorize the DHCP server in the domain:**

   ```powershell
   Add-DhcpServerInDC -DnsName "dc1.jared.local" -IpAddress 10.0.17.4

3. **Create the DHCP scope:**

   ```powershell
   Add-DhcpServerv4Scope -Name "MainScope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 0.08:00:00

   Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2 -DnsServer 10.0.17.4

## Step 8: Creating a Domain Admin User
1. **Create the user in Active Directory:**
   ```powershell
   New-ADUser -Name "jared-adm" -SamAccountName "jared-adm" -UserPrincipalName "jared- adm@jared.local" -Path "CN=Users,DC=jared,DC=local" -AccountPassword (ConvertTo-SecureString "YourSecurePassword123!" -AsPlainText -Force) -Enabled $true

2. **Add the user to the Domain Admins group:**
   ```powershell
   Add-ADGroupMember -Identity "Domain Admins" -Members "jared-adm"

## Step 9: PowerShell Commands Summary
**Below is the complete list of PowerShell commands used throughout the setup:**
   
   ```powershell
   Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
   Install-ADDSForest -DomainName "jared.local" -DomainNetBIOSName "JARED" -SafeModeAdministratorPassword (ConvertTo-SecureString -AsPlainText "YourSecurePassword123" -Force)

   Install-WindowsFeature DNS -IncludeManagementTools
   Add-DnsServerResourceRecordA -ZoneName "jared.local" -Name "vcenter" -IPv4Address "10.0.17.3"
   Add-DnsServerResourceRecordA -ZoneName "jared.local" -Name "480-fw" -IPv4Address "10.0.17.2"
   Add-DnsServerResourceRecordA -ZoneName "jared.local" -Name "xubuntu-wan" -IPv4Address "10.0.17.100"

   Add-DnsServerPrimaryZone -NetworkId "10.0.17.0/24" -ZoneFile "10.0.17.in-addr.arpa.dns"
   Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.jared.local"
   Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.jared.local"
   Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.jared.local"
   Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.jared.local"

   Set-ItemProperty -Path "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name "fDenyTSConnections" -Value 0
   Enable-NetFirewallRule -DisplayGroup "Remote Desktop"

   Install-WindowsFeature DHCP -IncludeManagementTools
   Add-DhcpServerInDC -DnsName "dc1.jared.local" -IpAddress 10.0.17.4
   Add-DhcpServerv4Scope -Name "MainScope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active -LeaseDuration 0.08:00:00
   Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -Router 10.0.17.2 -DnsServer 10.0.17.4

   New-ADUser -Name "jared-adm" -SamAccountName "jared-adm" -UserPrincipalName "jared-adm@jared.local" -Path "CN=Users,DC=jared,DC=local" -AccountPassword (ConvertTo-SecureString "YourSecurePassword123!" -AsPlainText -Force) -Enabled $true 
   Add-ADGroupMember -Identity "Domain Admins" -Members "jared-adm"
   ```
---

# **SYS480 Milestone 3 - vCenter**

## **Lab Overview**
This milestone focuses on deploying vCenter on the ESXi host, configuring the vCenter web interface, and adding the ESXi system to vCenter within a new datacenter. The tasks include DNS setup, time synchronization, and successful installation of vCenter.

## **Table of Contents**
1. [Step 1: DNS and NTP Configuration](#step-1-dns-and-ntp-configuration)
2. [Step 2: Mount the VCSA ISO on MGMT1](#step-2-mount-the-vcsa-iso-on-mgmt1)
3. [Step 3: Installing vCenter](#step-3-installing-vcenter)
4. [Step 4: Creating a Datacenter and Adding the Host](#step-4-creating-a-datacenter-and-adding-the-host)

## **Step 1: DNS and NTP Configuration**
1. **Set MGMT1 to use the domain controller (DC1) as its DNS server:**

- Add or edit the DNS entry to point to your domain controller (e.g., 10.0.17.4).

2. **Ensure DNS resolution works for `vcenter.yourname.local` and `superX`:**

```
nslookup vcenter
```

3. **Verify and synchronize time on the ESXi host:**
- Navigate to **Host > Manage > Time & Date** in the ESXi web interface and set the NTP server to `pool.ntp.org`.
- Start the NTP service 

## **Step 2: Mount the VCSA ISO on MGMT1**
1. **Mount the VCSA ISO downloaded to your ESXi datastore:**

2. **Navigate to the installer directory:**

## **Step 3: Installing vCenter**
1. **Start the vCenter installer:**

2. **Proceed through the 2-stage installation:**
- Choose **Thin Disk provisioning**.
- Select the datastore.
- Set and record the VCSA root and default SSO admin passwords.
- Set up the vCenter default domain as `vsphere.local` or another name of your choice.

3. **Verify that the installation completes without errors.**

## **Step 4: Creating a Datacenter and Adding the Host**
1. **Access the vCenter web interface:**

```
https://vcenter.yourname.local/
```

2. **Log in with the default SSO admin account:**

```
administrator@vsphere.local
```
3. **Create a new datacenter named `480-yourname`:**
- Navigate to **Menu > Hosts and Clusters**.
- Right-click on the vCenter instance and select **New Datacenter**.
- Name it `480-yourname`.

4. **Add the ESXi host (super31 in my case) to the datacenter:**
- Right-click on the new datacenter and select **Add Host**.
- Enter the IP address of the ESXi host and follow the prompts to complete the addition.


# **Milestone 3.5 - vCenter Cont. (Updates & SSO)**

## **Lab Overview**
In this milestone, you will update your vCenter server, ensure its version aligns with or is newer than the ESXi version, configure SSO integration, and join vCenter to the Active Directory domain. This setup enhances identity management and streamlines vCenter access using your AD credentials.

---

## **Table of Contents**
1. [Step 1: Updating vCenter](#step-1-updating-vcenter)
2. [Step 2: Licensing vCenter and ESXi](#step-2-licensing-vcenter-and-esxi)
3. [Step 3: SSO Integration](#step-3-sso-integration)
4. [Deliverables](#deliverables)

---

## **Step 1: Updating vCenter**
1. **Sign into the vCenter management interface using the root account:**
   - Navigate to the interface using port 5480:
     ```
     https://vcenter.yourname.local:5480
     ```

2. **Stage and update vCenter:**
   - Go to the **Update** tab and check for available updates.
   - Stage and apply the latest update (vSphere 8.x).

3. **Wait 10-20 minutes for the update to complete.**
   - If you see a “no healthy upstream” message while reconnecting to the vSphere client, wait a few minutes before retrying.

---

## **Step 2: Licensing vCenter and ESXi**
1. **License vCenter and ESXi via the vSphere interface:**
   - Navigate to **Menu > Administration > Licensing > Licenses**.
   - Add the following keys:
     - **vSphere:** `6N0AJ-NE00P-K8DN9-0J820-90A2H`
     - **vCenter:** `1N42J-ZCHDN-681NE-09CKP-A422H`

2. **Assign the licenses:**
   - Under **Assets**, assign the respective licenses to vCenter and ESXi.

---

## **Step 3: SSO Integration**
1. **Join vCenter to the domain:**
   - Navigate to **Administration > Single Sign On > Configuration**.
   - Enter the domain name (e.g., `yourname.local`) and the domain admin credentials to join.

2. **Verify NTP synchronization:**  
   Ensure both vCenter and the AD environment synchronize to the same NTP server:
w32tm /query /status

pgsql
Copy
Edit

3. **Reboot vCenter for the identity source to be applied.**

4. **Add your AD domain as an identity provider:**
- Select the appropriate domain from the dropdown menu in **SSO Configuration**.

5. **Add your domain admin account to the vCenter Administrators group:**
- Navigate to **Administration > Roles > Administrators** and add your AD domain’s **Domain Admins** group.

6. **Logout and login using the domain admin account:**
- Example: `yourname-adm@yourname.local`

---

# **Milestone 3.5 - vCenter Cont. (Updates & SSO)**

## **Lab Overview**
In this milestone, you will update your vCenter server, ensure its version aligns with or is newer than the ESXi version, configure SSO integration, and join vCenter to the Active Directory domain. This setup enhances identity management and streamlines vCenter access using your AD credentials.

---

## **Table of Contents**
1. [Step 1: Updating vCenter](#step-1-updating-vcenter)
2. [Step 2: Licensing vCenter and ESXi](#step-2-licensing-vcenter-and-esxi)
3. [Step 3: SSO Integration](#step-3-sso-integration)
4. [Deliverables](#deliverables)

---

## **Step 1: Updating vCenter**
1. **Sign into the vCenter management interface using the root account:**
   - Navigate to the interface using port 5480:
     ```
     https://vcenter.yourname.local:5480
     ```

2. **Stage and update vCenter:**
   - Go to the **Update** tab and check for available updates.
   - Stage and apply the latest update (vSphere 8.x).

3. **Wait 10-20 minutes for the update to complete.**
   - If you see a “no healthy upstream” message while reconnecting to the vSphere client, wait a few minutes before retrying.

---

## **Step 2: Licensing vCenter and ESXi**
1. **License vCenter and ESXi via the vSphere interface:**
   - Navigate to **Menu > Administration > Licensing > Licenses**.
   - Add the following keys:
     - **vSphere:** `6N0AJ-NE00P-K8DN9-0J820-90A2H`
     - **vCenter:** `1N42J-ZCHDN-681NE-09CKP-A422H`

2. **Assign the licenses:**
   - Under **Assets**, assign the respective licenses to vCenter and ESXi.

---

## **Step 3: SSO Integration**
1. **Join vCenter to the domain:**
   - Navigate to **Administration > Single Sign On > Configuration**.
   - Enter the domain name (e.g., `yourname.local`) and the domain admin credentials to join.

2. **Verify NTP synchronization:**  
   Ensure both vCenter and the AD environment synchronize to the same NTP server:
w32tm /query /status

pgsql
Copy
Edit

3. **Reboot vCenter for the identity source to be applied.**

4. **Add your AD domain as an identity provider:**
- Select the appropriate domain from the dropdown menu in **SSO Configuration**.

5. **Add your domain admin account to the vCenter Administrators group:**
- Navigate to **Administration > Roles > Administrators** and add your AD domain’s **Domain Admins** group.

6. **Logout and login using the domain admin account:**
- Example: `yourname-adm@yourname.local`

---