## Roadmap
In this lab, I installed Windows Server 2019, configured Hyper-V, and set up a networked environment using virtual machines. The goal was to create a functional Hyper-V environment with properly configured virtual switches, Windows Admin Center, and two VMs: a pfSense firewall and a Windows 11 host. This journal provides a step-by-step walkthrough of how each component was implemented.

---

## Tasks

### Task 1: Preparing the USB Installer
1. **Downloaded the ISO**: Accessed the class server at `http://192.168.3.185/files` and retrieved the Windows Server 2019 ISO. 
2. **Created the bootable USB**: 
   - Launched **Rufus** and selected the downloaded ISO file.
   - Chose the USB device and ensured the GPT partition scheme was selected for UEFI compatibility.

---

### Task 2: Installing Windows Server 2019
1. **Accessed the SuperMicro host**: 
   - Used the IPMI interface to connect to the server remotely.
   - Launched the iKVM console
2. **Booted from USB**:
   - Inserted the bootable USB and accessed the boot menu using **F11**.
   - Selected the USB device labeled "UDISK" to start the installation process.
3. **Configured disk partitions**:
   - In the Windows setup screen, deleted all existing partitions, ensuring no residual ESXi configurations were left.
   - Selected the largest unallocated space for the Windows installation.
4. **Completed installation**:
   - Followed the setup prompts to configure the administrator account, hostname, and timezone.

---

### Task 3: Configuring Hyper-V
1. **Installed Hyper-V**:
   - Opened **Server Manager** and selected **Add Roles and Features**.
   - Enabled the **Hyper-V role** along with any other necessary features.
   - Rebooted the server as prompted to complete the installation.
2. **Verified IPv4 settings**:
   - Opened **Network and Sharing Center** and located the active adapter (labeled `Ethernet 8`).
   - Set a static IP, subnet mask, and gateway based on the course IP assignment sheet.
   - Configured DNS settings to point to `192.168.4.4` and `192.168.4.5`.
3. **Created Virtual Switches**:
   - Opened **Virtual Switch Manager** in Hyper-V.
   - Created an **external switch** named `HyperV-WAN` bound to the active Ethernet adapter (verified via description hover text).
   - Added an **internal switch** named `LAN-INTERNAL` to facilitate communication between VMs on the internal network.

---

### Task 4: Installing Windows Admin Center (WAC)
1. **Downloaded WAC**:
   - Used the browser link "https://aka.ms/WACDownload" to download the file via Chrome
2. **Installed WAC**:
   - Ran the downloaded MSI file and followed the prompts to install WAC.
   - Launched WAC and accessed it via the URL `https://localhost:6516/` on the host server.
3. **Installed extensions**:
   - No install was needed, as when I logged in the needed extensions were already present

---

### Task 5: Creating and Configuring Virtual Machines
#### VM1: pfSense
1. **Downloaded pfSense ISO**:
   - Retrieved the ISO from the class server 
2. **Created the VM**:
   - Opened Hyper-V Manager and created a new VM with the following settings:
     - **Generation 2**
     - Assigned 1 GB of memory and two virtual NICs: one connected to `HyperV-WAN` and the other to `LAN-INTERNAL`.
   - Disabled **secure boot** in the VM settings to ensure the pfSense ISO could boot.
3. **Installed pfSense**:
   - Booted the VM from the pfSense ISO and followed the installation wizard.
   - Configured the WAN and LAN interfaces. I disabled DHCP for LAN opting to use a static IP for any internal systems.

#### VM2: Windows 11
1. **Configured prerequisites**:
   - Enabled TPM in the VM settings.
   - Disabled **secure boot** due to compatibility restrictions.
2. **Created the VM**:
   - Created a new Generation 2 VM with 4 GB of memory and a virtual NIC connected to `LAN-INTERNAL`.
   - Mounted the Windows 11 ISO and followed the installation wizard.
   - Once I was prompted with a Microsoft account, I launched into the system using audit mode.
3. **Configured networking**:
   - Set a static IP for the Windows 11 VM to communicate with pfSense, as well as set the DNS records accordingly.
   - Verified connectivity by pinging `10.0.5.2` (pfSense gateway) and `google.com`.

---

## Troubleshooting

1. **Super lost Internet Connectivity**:
   - Ran into one issue of once I configured the Virtual Switches, my Super's adapter lost internet connectivity. Strangely, to fix the problem I simply went into my Super's adapter settings, and removed the new Virtual Ethernet WAN adapter that I found in the Network Connections Control Panel. It had no effect on the VM's negatively and seemingly restored functionality, as the problem also took away internet from my VM's when attempting to reach the WAN.